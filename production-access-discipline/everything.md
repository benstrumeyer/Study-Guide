Production Access Discipline. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/high-level-lesson.md)
5. [Deployment Makes It Real](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L01-deployment-makes-it-real.md)
6. [Red Flags Catalogued](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L02-red-flags-catalogued.md)
7. [Identity Before Access](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L03-identity-before-access.md)
8. [The Access Layer](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L04-the-access-layer.md)
9. [Short Lived Everything](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L05-short-lived-everything.md)
10. [Jit And Break Glass](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L06-jit-and-break-glass.md)
11. [Network Level Defence](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L07-network-level-defence.md)
12. [Audit Attribution Proof](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L08-audit-attribution-proof.md)
13. [Operating Without Standing Access](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L09-operating-without-standing-access.md)
14. [Designing The Regime](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/lessons/L10-designing-the-regime.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/production-access-discipline/dictionary.md)


Part 1. Index.

Production Access Discipline.

This guide is for anyone who can currently reach a production system from their own laptop, by SSH, by a shared credential, by a VPN that only decides in or out, and wants that path to be an intentional, bounded, revocable thing instead of an ambient fact of life. It applies whether "production" is a single droplet running a side project or a fleet behind an enterprise SSO.

The load bearing idea: the access layer is a security boundary you harden once, and that hardening pays for years. Application level security has to be re earned on every feature, every dependency bump, every new endpoint, it decays continuously. The path a human takes to reach the running system is different: fix it, identity, short lived credentials, a brokered session, an audit trail, and it stays fixed while everything built on top of it changes underneath it. This guide is about that one seam.

It deliberately leaves out how secrets themselves are stored, rotated, and injected once an identity is authorized to use them, that's./secrets management/ index.md. It leaves out how environments (dev/staging/prod) are separated and promoted, that's./environments/ index.md. And it leaves out the human operational rituals, on call, incident runbooks, change review, that surround an access event rather than gate it, that's./processes/ index.md.

Start here./rubric.md, how mastery of this ladder is assessed at each tier./concepts.md, the core mental models before touching any lesson./high level lesson.md, the whole guide compressed to one pass./dictionary.md, terms defined once, referenced everywhere./tools.md, the actual products and services named across the ladder./debug.md, when an access path breaks, how to find out why

The ladder.

Companion guides./secrets management/ index.md, once an identity is authorized, this is how the actual credentials it uses are stored, rotated, and injected./environments/ index.md, the dev/staging/prod boundary this guide assumes already exists and is protecting the "prod" side of./networking/ index.md, the general networking foundation that L07's segmentation and private networking practices build on./tailscale/ index.md, the specific mesh VPN tool used as a worked example for closing inbound SSH in L04./threat modeling/ index.md, the discipline for deciding which of this guide's controls actually matter for your blast radius./incident response/ index.md, what happens after an access event goes wrong, using the audit trail this guide builds in L08./aws/ index.md, home of IAM Identity Center, SSM Session Manager, and PIM adjacent tooling referenced in L04 and L06./azure/ index.md, home of Entra PIM and Azure Bastion, the identity aware proxy and JIT tooling referenced in L04 and L06./cicd pipelines/ index.md, where deploys through pipelines not hands, the core move of L09, actually lives./occupational hazards/ index.md, the wider catalogue of habits that feel reasonable but aren't that L02's red flags belong to


Part 2. Rubric.

Rubric, Production Access Discipline.

Ten levels, matched to the ten rungs. Each level states what you can do unaided, what you cannot yet do, and the sharp behavioural observable, the thing someone watching you work would actually see. Levels 1 5 are about following a regime competently. Levels 6 10 are about designing one that other people follow.

Companion files: concepts, dictionary, tools, debug, high level lesson.

Level 1, Knows production is a boundary.

Can, unaided: Distinguish source, build artifact, and running system, and say why only the last one holds real risk. List the paths that currently exist from a personal machine to a live system.

Cannot yet: Judge which of those paths are dangerous, or reduce them.

Observable: When asked "how do you get to prod?", answers with a concrete list of mechanisms rather than "I just have access."

Level 2, Names the red flags out loud.

Can, unaided: Identify SSH into prod, laptop resident prod DB credentials, shared admin accounts, long lived tokens, prod values in a local, and all or nothing VPN access as red flags, and explain the cost of each without moralizing.

Cannot yet: Replace them, knows the pattern is wrong but reaches for "be more careful" rather than a structural fix.

Observable: Reviewing a setup, points at a shared deploy account and says plainly "that's a red flag, nothing here is attributable", and can say why it got that way.

Level 3, Insists on attribution.

Can, unaided: Set up per person named accounts, enforce MFA, disable root/password login, and route access through a single identity source. Explains why a strong shared credential is still broken.

Cannot yet: Design the path itself, still assumes the answer is "named accounts with SSH keys," which is Level 3's ceiling.

Observable: Refuses to create or use a shared login even when it would be faster, and offboards by disabling an identity rather than hunting for keys.

Level 4, Builds the access layer.

Can, unaided: Remove direct internet exposure from a production host and put a gated path in front of it (tunnel, mesh VPN with ACLs, managed session service, or a proxy). Explain the difference between a bastion that gives a hop and a proxy that gives an identity, and name real tools accurately.

Cannot yet: Handle credential lifecycle inside that layer, the path is gated but the keys behind it are still static and permanent.

Observable: A port scan of their production host from the open internet returns nothing interesting, and they can demonstrate that without preparation.

Level 5, Makes credentials expire.

Can, unaided: Replace static keys with short lived, centrally issued credentials where the platform supports it; set and defend TTLs; eliminate or document and rotate every remaining long lived secret. Answer "who still has access?" with "nobody standing."

Cannot yet: Design the elevation workflow around those credentials, can issue short lived access but grants it too broadly and permanently eligibly.

Observable: Cannot personally connect to production right now without first going through an issuance step, and treats that as normal rather than as friction.

Level 6, Runs elevation and emergency paths deliberately.

Can, unaided: Separate eligible from active privilege; require a reason and a bounded window for elevation; build a break glass path that is deliberately uncomfortable, independently credentialed, alerting, and reviewed after use.

Cannot yet: Reason about what happens when the credential does leak, treats identity as the only layer.

Observable: Elevated access they granted during last month's incident is already gone, because it expired on its own rather than because someone remembered.

Level 7, Layers the network behind the identity.

Can, unaided: Design segmentation so the database is not routable from the internet, reason about egress as well as ingress, and articulate defence in depth as "one stolen credential is not fatal." Answers incident questions about network position without guessing.

Cannot yet: Prove what happened, has good preventive layers but thin evidence.

Observable: During an incident, can state within minutes whether the affected host could reach the database and what it could call out to, from knowledge rather than investigation.

Level 8, Can prove who did what.

Can, unaided: Stand up attributable, off box, retained audit trails with session or command level detail; run periodic access reviews that actually remove things; produce evidence for an auditor or an enterprise security questionnaire without a scramble.

Cannot yet: Reduce the need for access in the first place, records human prod work well, but there is still a lot of it.

Observable: Answers "who touched production at 03:00 and what did they run?" with a name and a replay, not a theory.

Level 9, Designs the work so prod access is rarely needed.

Can, unaided: Convert recurring privileged operations into pipeline jobs, runbooks, scripted operations, and internal support tooling. Provide safe read paths (replica, read only role, short statement timeout) so investigation does not require the primary. Measurably shrink the set of humans who need production.

Cannot yet: Sequence the whole organizational migration, or make the tradeoff calls about where to stop.

Observable: When a teammate asks for prod access, the reflex is "what are you trying to do?" followed by building the tool, and the access request quietly goes away.

Level 10, Designs a regime others follow willingly.

Can, unaided: Choose an access model proportional to the org's size, stack, and regulatory exposure, and defend the choice in writing against both over and under engineering. Sequence a migration from "everyone has the password" to a real access layer without halting delivery. Wrap legacy systems that cannot support modern auth instead of pretending they can. Recognize where "zero trust" language is covering incremental hardening, and be honest about it.

Cannot yet: Nothing within this guide's scope, remaining growth is domain specific (regulatory regimes, scale, specific platform depth).

Observable: Engineers use the sanctioned path because it is the fastest one available, and no undocumented shared jump box has appeared behind their back, which is the only real test of an access regime.


Part 3. Concepts.

Concepts, Production Access Discipline.

Code in GitHub is a proposal. Deployment is what makes it real. The moment a system is running with real users' data in it, a new surface exists that has nothing to do with your application code: the path a human being takes to reach that running system. Most engineers spend their security attention on the app, input validation, authn, dependency CVEs, and almost none on the access layer. That is backwards in terms of return on effort. The load bearing idea of this guide is simple and worth repeating until it is instinct: harden the access layer once and you benefit for years. Application code churns weekly; the answer to "how does a human reach production, and how is that proven?" changes maybe twice a decade. Put the lock and key around that seam and an enormous class of catastrophe stops being reachable, a stolen laptop, a phished session, a departing contractor, a compromised npm package running in your shell. None of those become production incidents if there was never a standing path from a human's machine to production in the first place.

The rule of thumb the whole guide unpacks: do not allow yourself to access production from your local machine. Not "be careful when you do." Do not have the ability. If you need a shell, go through something short lived and recorded. If your prod DB credentials are sitting on your laptop right now, that is a red flag, and this guide is about removing it rather than being more careful with it. This discipline is also, bluntly, expected knowledge that nobody asks about until an incident, at 03:00 someone will ask "who touched production and what did they run?" and the only acceptable answer is a specific human name and a session recording.

Companion guides, cross link, don't re read them here: secrets management covers where secrets live; environments covers what prod even is; safe change covers changing things without breaking them; threat modeling, defense in depth, networking, and tailscale supply the surrounding machinery. This guide is only about the human path to production: who can reach it, through what, proven how, and what it costs to get that wrong.

Rung 1, Beginner Deployment is what makes it real.

Cluster: Source, artifact, running system. A repository, a built artifact, and a live process serving traffic are three different things with three different risk profiles, and only the third one holds customer data, live credentials, and the ability to cause harm at 2am. The access boundary is the line around that third thing. Blast radius, standing access, and the distinction between "I have permission" and "I have a path" all live here.

Handle: Inventory every path from your laptop to your droplet and to any live system you own, SSH keys in, saved DB connection strings in a GUI client, files with production values, a cloud CLI with long lived keys, a browser session logged into your registrar. Write the list down. That list is your production attack surface, and every rung after this one is about shortening it.

Engineers who own their own boxes develop the instinct that access is a convenience problem: get me a shell so I can fix it. In an org with real customer data, access is a liability problem: every standing path is a thing that can be stolen, and every human who holds one is a person whose laptop is now in scope for your compliance regime. The shift being asked for is from "my laptop can reach everything" to "my laptop can reach nothing, and I request a bounded path when I need one."

Without this rung, everything downstream sounds like bureaucracy. With it, the rest reads as obvious risk reduction: you are not being trusted less, you are being made less dangerous to steal.

Rung 2, Novice The red flags, catalogued.

Cluster: The specific habits that mark an unmanaged access regime: SSH ing straight into prod, prod DB credentials on a laptop, a shared admin account, a long lived personal access token, a holding production values, a VPN whose only decision is "in or out." Each is named as a red flag, with the reason it feels reasonable and the safe default that replaces it.

Handle: Take your list from Rung 1 and mark each entry with the red flag it maps to and the replacement pattern. Then kill the easiest one this week, most likely, delete the production connection string from your local DB client and prove you can still do your job.

Every red flag on this list exists because it was once the fastest way to solve a real problem. Shared admin accounts exist because provisioning per person accounts was tedious. Long lived tokens exist because rotating them broke a cron job. The pathology is not stupidity, it is the safe path being slower than the unsafe one, a theme that returns at Rung 10.

What breaks without this rung is diagnosis. You cannot fix a regime you cannot see is broken, and these habits are invisible from inside because everyone around you has them too. Being able to walk into a system and name the red flags out loud, calmly, without moralizing, is the first professional skill in this domain.

Rung 3, Novice Identity before access.

Cluster: Authentication versus authorization at the infrastructure layer. Human identities versus service accounts versus machine/workload identity. Attribution as a hard requirement: every privileged action must be traceable to a named human being. SSO as the single front door, and why a shared credential destroys attribution even when it is strong.

Handle: Make sure every system you own has exactly one identity source. On the droplet, disable password auth and root login, give yourself a named account, and confirm sudo actions land in the auth log under that name. For your cloud accounts, turn on MFA and stop using the root/owner account for day to day work.

The single most common error is treating a strong shared credential as safe. A 40 character shared password protects against guessing and protects against nothing else: it cannot be revoked for one person, it cannot answer "who," and it silently outlives every offboarding. Attribution is not paperwork, it is what makes revocation, incident scoping, and access review possible at all.

Without this rung, every control above it is decorative. Session recording of a shared account records "someone." Just in time elevation of a shared role elevates "whoever has the password." Identity is the substrate; the rest is plumbing on top of it.

Rung 4, Intermediate The access layer, one seam to harden.

Cluster: Bastions and jump hosts, short lived VMs, and modern identity aware proxies. The paradigm shift from "a hop through a trusted host" to "a per identity, brokered, recorded session." Real tools named accurately: Teleport, HashiCorp Boundary, AWS Systems Manager Session Manager, Azure Bastion (Premium adds native session recording), Cloudflare Access/WARP, Tailscale SSH.

Handle: Close inbound SSH on the droplet entirely, no port 22 open to the internet, and reach it only via Tailscale (or a Cloudflare tunnel). Verify from a machine not on the tailnet that the box is unreachable. That single change converts your box from internet exposed to identity gated, and it is the small scale version of exactly the seam a platform team hardens.

The classic bastion gives you a hop, not an identity: everyone routes through the same host, often the same account, so the audit trail says "traffic passed through here," not "who did what." It also carries a permanent tax, patching, key rotation, bolted on session logging via shell wrappers, HA that nobody has tested. The current consensus model brokers access per identity at connection time: no standing network path, short lived certificates instead of static keys, session recording built in rather than scripted on.

This is the rung the source teaching is really about. Applications get rewritten; the access layer, once built, is stable infrastructure that quietly prevents incidents for years. It is the highest leverage security work most engineers never do.

Rung 5, Intermediate Short lived everything.

Cluster: Ephemeral credentials as the default. SSH certificate authorities instead of authorized keys. Token TTLs, session bound cloud role assumption, dynamic database credentials. The target answer to "who still has access?" is "nobody, by default."

Handle: Audit every long lived credential you hold, cloud access keys, personal access tokens, API keys in your shell profile, and replace or expire the ones you can. Where a static key is unavoidable, write down its owner, its purpose, and a rotation date. Then set up one thing with a real TTL and feel the difference: a scoped, expiring token instead of a permanent one.

Static keys are the most widely used and least managed credential in infrastructure. They never expire, they cannot be centrally revoked, and they survive offboarding on personal machines and in old shell histories. The SSH CA model inverts this: servers trust certificates signed by a central CA, a human authenticates via SSO/MFA to get a short lived cert (commonly on the order of minutes to a working day), connects, and the cert expires on its own. Distribution and revocation both disappear as problems. The same logic applies to cloud API credentials, long lived IAM users and access keys are now treated as a compliance liability, not merely a risk.

What breaks without this rung is the entire lifecycle. Every long lived credential is a permanent open question you will have to answer during an audit or an incident, usually with a spreadsheet and a guess.

Rung 6, Intermediate Just in time and break glass.

Cluster: Eligible but not active privilege. Requesting elevation for a bounded window with a written reason, optionally an approver, and automatic expiry. Break glass as the deliberate emergency bypass, loud, logged, alerting, and reviewed afterward, never quietly convenient.

Handle: Build a two tier setup on your own infrastructure: a normal identity that can deploy and read logs but cannot touch the database or rotate secrets, and a separately credentialed elevated path stored offline that fires an alert when used (a ntfy/webhook push on sudo or on login is enough). You now have JIT and break glass in miniature, and you have felt why standing admin is lazy.

At company scale this is AWS IAM Identity Center with temporary elevated access, or Entra Privileged Identity Management making roles eligible rather than assigned: activate, MFA, type a justification, optionally get approved, receive a time boxed role that evaporates. Break glass accounts are the deliberate exception and must be built to be uncomfortable, no SSO dependency (so they still work when SSO is down), no workloads attached, and alerting on any use at all.

The failure mode this rung prevents is the slow drift where "temporary" prod admin granted during an incident is still assigned eighteen months later. Expiry has to be mechanical, because humans never clean up access voluntarily.

Rung 7, Advanced Network level security you should be conscious of.

Cluster: Segmentation, private networking, and egress control. Databases with no route from the internet. Defence in depth as the property that keeps one leaked credential from being fatal. The honest framing: this is often skipped as "beyond what they're asking for," and then becomes expected knowledge the night of an incident.

Handle: On your own stack, bind Postgres/SQL Server to the private interface or localhost only, put the app in front of it, and confirm from outside that the port is closed. Then look at egress: what can your droplet call out to? Restricting outbound is the control most solo operators skip and the one that most limits what a compromised process can do.

The point is not that the network is your security boundary, the whole modern model says identity is. The point is that layers compose. Identity gated access plus a database that is not routable from the internet means an attacker who steals a credential still has to be inside a specific network position to use it. That is the difference between an embarrassing scare and a breach notification.

The reason to know this even if you never build it: during an incident, someone senior will ask whether the database was internet reachable, whether the compromised host could egress, and what else sat in that subnet. "I never looked at that" is an expensive answer at 3am. See networking and defense in depth for the mechanics; here you need the risk framing.

Rung 8, Advanced Audit, attribution, and proving it.

Cluster: Session recording and terminal replay, command level logging, immutable audit trails, periodic access reviews, and evidence production. The test question: who touched production at 03:00, and what did they run? What auditors, enterprise customers, and security questionnaires actually ask for.

Handle: Turn on and then actually read your own audit trail. Ship the droplet's auth log and sudo log somewhere off box (so a compromised host cannot rewrite its own history), and set an alert on any successful interactive login. Once a quarter, review who and what has access to each of your systems and remove one thing.

Recording is only half of it. An audit trail nobody reads is theatre, and a trail stored on the host it audits is not a trail. The properties that matter are: attributable to a named human, off box or append only, retained long enough to matter, and reviewed on a cadence rather than only after an incident. Tooling here is genuinely varied, Teleport centralizes recording across SSH, Kubernetes, database and web sessions; Azure Bastion Premium records natively to storage; Boundary emits audit events and is often paired with Vault so there is little long lived credential to leak in the first place; open source options like Guacamole, JumpServer, Pomerium and Warpgate exist with different tradeoffs. There is no single winner; evaluate for your stack.

Without this rung, incidents have no scope. You cannot say what was accessed, so you must assume everything was, which is how a contained compromise turns into a full customer notification.

Rung 9, Expert Operating without standing access.

Cluster: Doing real work when you cannot just log in. Deploys through pipelines rather than hands. Runbooks and scripted operations that encode a privileged action once and let it be invoked safely. Read replicas and read only query consoles with statement timeouts. Internal support tooling that removes the reason to touch prod at all.

Handle: Pick the one production task you currently do by SSH ing in and turn it into a script or a pipeline job. Then, for queries, give yourself a read only path, a replica or a read only role with a short statement timeout (something like 15 seconds), and use that instead of the primary. You will find, as most teams do, that 90% of your "I need prod" moments were reads.

This is the rung that makes everything above it survivable rather than resented. Access controls that block work get routed around; access controls that arrive alongside a better way to do the work get adopted. Every operational need that gets encoded as a pipeline job or a support tool button is a permanent reduction in the number of humans who need prod at all, and it is reviewable, testable, and attributable in a way a human at a shell never is. See cicd pipelines and release management for the delivery side.

The failure without it is predictable: an org declares "no more prod SSH," gives engineers no alternative, and six weeks later there is an undocumented shared jump box that everyone uses and nobody logs.

Rung 10, Master Designing the regime.

Cluster: Choosing a model proportional to the org's size and risk. Migrating from "everyone has the password" to a real access layer without stopping delivery. Handling the legacy system that cannot support any of this. Making the safe path the easy path. Being honest that "zero trust" is often incremental hardening wearing a marketing label, and that real rollouts still contain network trust zones.

Handle: Write a one page access policy for your own systems: who may reach what, by what path, with what proof, and what the emergency path is. Then implement the gap between what you wrote and what exists. If you can write that page for a droplet and a tunnel, you can write it for a company, the shape is identical, only the tooling scales.

Design judgment here is mostly about proportionality and sequencing. A ten person startup that deploys Teleport plus PIM plus full session replay before it has product market fit has bought maintenance, not safety; a regulated healthcare shop with standing prod admin has bought a future incident. The correct sequence is almost always: identity and MFA first, then remove standing access and close the network path, then short lived credentials, then JIT, then recording, because each step is worthless without the one before it. Legacy systems that cannot support certificates or SSO get wrapped rather than fixed: put the access layer in front of the thing, and let the thing stay dumb.

The cultural half matters as much as the technical half. Every control that is slower than the workaround will be worked around, and the workaround will be undocumented and unlogged, which is strictly worse than what you started with. The mark of mastery is a regime people follow because it is the path of least resistance, not because they were told to. See risk management and design docs and ADRs for how to write the decision down and defend it.


Part 4. High Level Lesson.

Production Access Discipline, High Level Lesson.

Orientation: what this guide is and isn't.

This is a standalone mini course, built to be read aloud and talked through, one Part per rung. It teaches a single
discipline: the human path to production. Not what a production environment is, not how secrets get stored, not
how you roll out a change safely, not how you model threats against your architecture. Those are real subjects and
they live in their own guides. This guide sits next to all of them and answers
one narrower question: who can reach production, through what route, proven how, and what does it cost you when
that gets loose?

The whole guide expands one line from a staff engineer's private notes, kept verbatim because it's the thesis:
"code is code in github, deployment is what makes it real. basically rule of thumb should be: dont allow yourself
to access production from local machine. go through short lived VMs if you have to. lock and key around the access
layer, you're safe for years."

Read that twice. He's not talking about firewalls or encryption at rest. He's talking about the seam, the point
where a human being, sitting at a keyboard, reaches through to a system that holds real customers' real data and can
do real, immediate, irreversible damage. He's telling you that seam is worth hardening once, correctly, because if
you do, you get years of safety out of it. If you don't, every other control you build is resting on a foundation
that was never poured.

You, Ben, are exactly the engineer this guide needs to reach. You run your own DigitalOcean droplet, you've built
Cloudflare tunnels, you know Tailscale. You have the instincts of someone who owns his own boxes, which means
your instinct, quite reasonably, is "it's my server, I SSH into it, I have the keys, what's the problem?" That
instinct is correct for a hobby project with one operator (you) and no regulatory exposure. It is the exact instinct
a regulated or serious engineering org spends real money training out of new hires, because at any scale past "just
me," that instinct produces the invisible failure mode this whole discipline exists to prevent: standing,
unaudited, unrevocable, un attributable access to the system that matters most.

Ten parts follow, each a rung on a ladder from beginner to master. Each rung teaches something concrete you can go do
on your own droplet this week, and closes by widening the frame to "how would this work at a company with fifty
engineers and an auditor." At the end there's a weekend audit checklist for your own setup. Full companion lessons
with more depth live at through, this file stands alone, but if one Part grabs you, the matching lesson goes deeper.

Part 1, Deployment is what makes it real.

Start with why this is a security boundary at all, not just an operational nuisance.

Your code, sitting in a GitHub repo, cannot hurt anyone. It can be wrong, it can be ugly, it can leak a secret if
someone's careless, but sitting in version control, unexecuted, it has no blast radius. The moment that code is
built into an artifact and that artifact is running somewhere, against real data, reachable by real traffic, it
becomes a different kind of object entirely. That's the staff engineer's phrase: deployment is what makes it
real. Everything before deployment is a plan. Everything after is a live system with consequences.

This means the access boundary that actually matters is not "who can push to the repo", that matters too, but it's
a different guide's problem (supply chain and source control hygiene live elsewhere). The boundary this guide cares
about is: who can reach the running system, and by what path. A person with no GitHub access at all but a
standing SSH session into your production database can do more damage in ten seconds than a person with full commit
access and zero deploy or server access could do in a year. Deployment access is a strictly more dangerous
capability than code access, and most engineers' mental model has this backwards, because code access is the thing
they interact with daily and production access is the thing they only think about during an incident.

The two concepts you need before anything else in this guide will make sense:

Blast radius is the answer to "if this credential, this session, or this account were compromised right now,
what is the worst thing that could happen with it, immediately, with no further effort?" A read only replica
connection has a small blast radius. A root shell on the primary database host has an enormous one. Every access
decision in this guide is really a blast radius shrinking decision.

Standing access is access that exists whether or not anyone is using it right now. Your SSH key sitting in
that lets you into the droplet at any hour of any day, whether you're working or asleep, is standing access.
It is the single most common thing this whole discipline exists to eliminate or shrink, because standing access
means the blast radius of "your laptop gets compromised" now includes production, permanently, with no additional
step required by the attacker.

The mental shift this whole guide is walking you toward is simple to say and genuinely uncomfortable to live inside
at first: your laptop should be able to reach nothing in production by default. Not "your laptop is locked down
with a good password." Not "your laptop has a firewall." Literally: no standing network path, no standing
credential, from your laptop to anything that holds real production data or real production control. When you need
to do something in production, you request a bounded, logged, time limited path, and when the window closes, the
path is gone again. That's the target state. Nearly nothing you own today looks like that, and that's fine, that's
why this guide exists.

Before you read another word, do the inventory exercise, because it's the thing every later rung refers back to.
Open a note and list every single path that currently exists from your laptop to something that matters:
SSH keys that let you into the droplet, and whether they're passphrase protected, and how long they've existed.
Any database connection strings sitting in a file, a shell history, a saved connection in a GUI client,
or a password manager entry that points at a production database rather than local/dev.
Cloudflare tunnel configs and the credentials that authorize them.
Tailscale node membership, is your laptop a permanent node on the tailnet with access to everything, or scoped?
Cloud provider console sessions and API tokens, DigitalOcean, Cloudflare, any others, and whether those tokens
are long lived personal access tokens sitting in a config file somewhere.
Any admin panel, dashboard, or internal tool you can reach directly, unauthenticated past a bookmark.

That list is uncomfortable to make honestly. It's also the entire surface this guide teaches you to shrink. Every
later rung, identity, short lived credentials, JIT, network segmentation, audit, is a specific technique for
taking one item off that list, or making it smaller, or making it recoverable when it goes wrong. Nothing in this
guide works if you skip making the list, because you can't harden a seam you haven't located.

Today's shape versus the target shape: a standing open path collapses into a requested, bounded, logged one.

Part 2, The red flags, catalogued.

Now name the habits, bluntly, the way the source teaching does. Each of these is something you very likely have
right now, because it's the default state of "I own my own box and nobody told me otherwise." None of them are moral
failings. All of them are structural problems with a structural fix, not a "be more careful" fix.

SSH ing straight into production. You open a terminal, you type, you're in. It feels
efficient because it is efficient, for you, alone, on a hobby project. The problem is what this pattern becomes
at scale: there is no distinction between "the person who's supposed to be here right now" and "anyone who ever got
a key," there is no record of who did what beyond what you personally remember, and the moment two people need this
same access, you either share a key (catastrophic) or hand manage per person keys on every box (doesn't scale past a
handful of machines). The structural replacement isn't "SSH more carefully", it's routing that connection through a
broker that knows who you are, so "straight into production" becomes "through an identity aware seam into
production," covered starting in Part 4.

Production database credentials sitting on a laptop. A connection string, a password, a file, a saved
session in a GUI client, anywhere the actual credential that unlocks the actual production data lives on a machine
that also opens email attachments, installs random npm packages, and gets left unlocked in a coffee shop. When that
laptop is compromised, and laptops get compromised, that's not paranoia, it's the single most common initial
foothold in real incidents, the blast radius instantly includes every row in your production database. The
structural replacement is dynamic, short lived database credentials issued at connection time and expired shortly
after, covered in Part 5, plus routing DB access through a read only console or replica in Part 7.

A shared admin account. One login, multiple humans, used because setting up individual accounts felt like
overhead. This one is almost pure downside: when something goes wrong, "who did that" has no answer, because the
account doesn't identify a person, it identifies a role that everyone shares. Offboarding someone means changing a
password everyone else also has to learn. The structural replacement is named identity for every human, covered in
Part 3.

A long lived personal access token. A GitHub PAT, a cloud API key, a CI token, generated once and pasted into a
config file, with no expiry, because rotating it is annoying and nothing forces you to. These are exactly what the
grounding material calls a compliance liability now, not just a risk, they're static, they don't announce
themselves when leaked, and they very often outlive the reason they were created, including outliving the person who
created them. The structural replacement is short lived, automatically expiring credentials by default, covered in
Part 5.

A file holding production values. This one deserves its own guide (
covers how secrets should be stored) but it belongs on this list too because of where it usually sits: a
developer's local checkout, next to test fixtures and scratch scripts, one away from a public repo, one
laptop compromise away from full exposure. If a production value is reachable from a file a human edits by hand on a
day to day machine, that's this guide's problem as much as it's the secrets management guide's problem.

A VPN whose only decision is in or out. You connect, you're "in the network," and from that point every system
on that network trusts you the same amount whether you're the person who's supposed to touch the billing database
today or a compromised laptop that happened to have a valid VPN client. This is the perimeter model, and it is
explicitly called out across current guidance as an obsolete default, not because VPNs are bad technology, but
because "inside the network" stopped being a meaningful trust boundary once a single stolen credential can walk
straight through it. Part 4 and Part 7 both come back to this.

The pattern across every one of these: the fix is never "everyone be more careful." Carefulness doesn't scale and
doesn't survive a bad day. The fix is always structural, change what's possible, not what people are asked to
do.

Do this on your own stack before you go further. Pick exactly one red flag from this list that's true of your
droplet right now, and kill it this week. The obvious first target for most solo setups: if you're SSH ing in as
root, or with password auth still enabled, stop, create a named non root account, disable password auth, require a
key. That single change is small, fast, and it's the first rung of the identity ladder in Part 3.

Part 3, Identity before access.

Before you can decide what someone should be allowed to touch, you need a working answer to who they are, provably, every time, in a way a log can point back to later. This is the authentication versus authorization split,
and it matters more at the infrastructure layer than almost anywhere else, because infrastructure access is where
the "who" question gets asked under the worst possible conditions: during an incident, at 3 a.m., by someone who
needs the answer now.

Authentication answers "are you who you claim to be." Authorization answers "given that you are who you
claim to be, what are you allowed to do." A shared admin password can technically authenticate someone as "an admin", but it can't authenticate them as a specific human, which means authorization can never be scoped per person
either. This is the deep reason a shared credential is broken, and it's worth sitting with, because it's not an
efficiency complaint, it's a structural one: a shared credential cannot be revoked per person, cannot answer
"who," and outlives offboarding by design, because there's no "off" switch that targets one person's use of it
without breaking it for everyone else.

There's a third identity category worth naming here too, because it comes up constantly once you're past solo owner
scale: service accounts and workload identity. A backend service that needs to read from a database, a CI
pipeline that needs to push a container image, a cron job that needs to call an API, these need identities too, but
they are not human identities, and they shouldn't be dressed up as one (don't give a cron job "Ben's" credentials;
give it its own, scoped to exactly what it does). The rule that ties all three categories together: every
privileged action against production should be attributable to exactly one named identity, a human, or a specific
named service, never to a role, a shared login, or "whoever had the key that day."

The practical anchor for human identity at any real org is single sign on (SSO) as the one front door. Instead
of each system having its own username/password pair that somebody has to remember to revoke on someone's last day,
every system trusts one identity provider, and turning off one person's access everywhere is a single action at that
one provider. This is also why a strong, unique, well managed shared credential is still broken even though it
sounds more secure than a weak one, the strength of the secret was never the problem. The problem is that it
identifies a role, not a person, and no amount of entropy fixes that.

On your own droplet, this whole rung has a small, doable, concrete form, even without an identity provider or SSO
system, because you're one person, but the habits transfer directly to a team:

Then confirm the thing this rung is actually for: that a privileged action lands in the log under a name, not
just "someone did something."

If that log shows rather than an anonymous root action with no
trail back to a person, you've built the smallest possible version of "every privileged action is attributable to a
named human", and that property, once it exists, is the foundation everything from Part 6 onward depends on. At
company scale this becomes: SSO as the front door for every system, MFA enforced everywhere, no shared logins ever,
and a leaver process where turning off access is one action, not a scavenger hunt through a dozen systems' user
lists.

Part 4, The access layer: one seam to harden.

This is the center of the whole guide, and it's the direct expansion of "lock and key around the access layer,
you're safe for years." Once identity is solid (Part 3), the next question is: through what mechanism does an
identified human actually reach production? Two shapes exist, and the difference between them is the whole point of
this rung.

Shape one: the classic bastion or jump host. A single hardened server sits between the outside world and your
private systems. Everyone who needs in, SSHs to the bastion first, then hops from there to whatever they actually
need. This was a genuinely good idea when it became standard practice, and it's still better than nothing, but it
has a permanent, honest cost that doesn't go away no matter how well you run it: it's one more machine that needs
patching forever, its SSH keys need rotating on their own schedule, session logging has to be bolted on with scripts
or wrappers because the bastion itself wasn't built to do that natively, and its high availability story is usually
untested until the day the bastion itself falls over and takes everyone's access down with it. And structurally, the
bastion gives you a hop, not an identity, the audit trail says "traffic passed through this box," not
necessarily "this specific person did this specific thing," unless you've layered real per user attribution on top,
which is exactly the bolted on tax just described.

Shape two: the identity aware access plane. Instead of a shared hop, access is brokered per identity, at
connection time. You authenticate as yourself, the broker checks what you're allowed to reach, it issues you a
short lived credential scoped to exactly that session, and it can record what you did, natively, not bolted on.
There's no standing network path from your laptop to the target at all; the path exists only for the duration of the
brokered session. This is the shift the whole guide has been building toward: from "a hop through a trusted host,
shared trust for everyone who reaches it" to "a per identity, brokered, recorded, revocable session that exists only
while it's needed."

Real tools doing this today, described accurately and without picking a winner:
Teleport is a unified identity based access proxy covering SSH, Kubernetes, databases, and web apps in one
platform, built on the same "route everything through an authenticating proxy" idea popularized by Google's
internal BeyondCorp model. It issues short lived certificates instead of relying on static keys, and gives you
session recording and command level logging across every protocol in one place.
HashiCorp Boundary is an open source identity based session broker, commonly paired with HashiCorp Vault so
that Vault issues the ephemeral credential and Boundary brokers the session itself, meaning there's often nothing
long lived to even leak.
AWS Systems Manager Session Manager gives you passwordless access into EC2 instances with no inbound ports
open at all, using IAM for authorization and CloudTrail for the log trail, strong if you're all in on AWS, a poor
fit the moment you're multi cloud or hybrid.
Azure Bastion is a managed jump host as a service for RDP/SSH into Azure VMs without giving those VMs public
IPs; its Premium tier adds native session recording to a storage account, which is a notable design choice, Microsoft's answer to "bolted on logging is a tax" was to build recording into the bastion itself rather than
replace the bastion concept outright.
Cloudflare Access and WARP give you a clientless, zero trust reverse proxy for web apps (Access), plus a
client (WARP) that extends the same identity aware model to SSH, RDP, and databases, the pieces you, Ben, already
have some hands on familiarity with through Cloudflare tunnels.
Tailscale SSH extends your tailnet's identity and access control model directly to SSH itself, no
authorized keys files to manage, access governed by ACLs tied to tailnet identity instead.

Here's the worked example on your own droplet, moving from shape one toward shape two using tools you already touch:

Either path gets you the load bearing property: there is no longer a standing, internet facing SSH port that
anyone anywhere can attempt to reach. The path to your droplet now depends on being a recognized identity on your
tailnet, or authenticating through Cloudflare's proxy, not on knowing an IP address and having a key.

Be honest with yourself about scope here, the way the source teaching is: full network level segmentation and a
company grade access broker is genuinely more than a solo operator needs today. What's not optional even at solo
scale is the one time decision to close the standing open path and replace it with an identity checked one. That
decision is the "lock and key" the source teaching is pointing at, you do it once, and it keeps paying you back.

Same destination, different seam: a shared hop versus a per identity brokered session.

At company scale, this rung is where a platform team lives permanently, evaluating Teleport versus Boundary versus
a cloud native option, running the bastion's patch cycle if a bastion is still in the mix, and treating the access
plane itself as a piece of production infrastructure with its own on call rotation. The size of the investment scales
with the org; the principle, one seam, hardened once, identity checked, brokered, recorded, does not change.

Part 5, Short lived everything.

Once you've decided how people reach production (Part 4), the next question is what credential they're holding
when they get there, and the answer this discipline gives, across every category of credential, is: make it
expire, by default, automatically, without anyone having to remember to revoke it.

Static SSH keys sitting in an authorized keys file on a server are, by a wide margin, the most common credential
type in production infrastructure, and also the least actively managed. Nobody rotates them on a schedule. Nobody
has a clean way to answer "which of these keys are still someone's, and which belong to a person who left two years
ago?" The file just grows. The fix that's now standard practice past roughly fifteen to twenty engineers is an SSH
certificate authority: instead of servers trusting a static list of long lived public keys, they trust any
certificate signed by a central authority, a Vault SSH secrets engine, Teleport, or a tool like Smallstep's
step ca. A person authenticates through SSO, requests a certificate, gets one valid for a short window, commonly
somewhere between fifteen minutes and eight hours, connects, and the certificate simply stops being valid shortly
after, with nothing to clean up and nothing sitting on a server forever. Offboarding someone under this model is a
non event: their next certificate request is simply denied, because the CA won't issue one, and every certificate
they already hold expires on its own regardless.

The same logic applies to every other kind of credential production access touches:
Cloud role assumption should be session bound, you assume a role for the duration of a task, and the
temporary credentials that grants you expire on their own, rather than holding a permanent access key that never
changes.
Database credentials can be issued dynamically at connection time and expired shortly after, rather than a
fixed password shared across every developer and every service that ever needed to talk to the database.
Tokens of every kind, API tokens, CI tokens, personal access tokens, should carry a short TTL by default
rather than "no expiry, rotate whenever someone remembers."

The reframe worth internalizing: long lived cloud access keys used to be treated as a manageable risk, rotate them
occasionally, keep them somewhere reasonably safe. Current guidance treats them as something stronger than a risk:
a compliance liability, something an auditor or a security questionnaire will flag on its own regardless of
whether it's ever been misused, precisely because "long lived and static" is now recognized as a structural weakness
independent of how carefully any one person happens to be using it.

The target answer to the question every access review eventually asks, "who still has access to production?", should be, under this model: nobody, by default. Not "a list of forty people we should double check," but a
genuinely empty standing list, because access isn't something anyone holds continuously; it's something requested,
granted for a window, and gone again.

On your own stack this week, the exercise is a direct audit, not a tool install: go through every long lived
credential you personally hold that reaches production, droplet SSH keys, DigitalOcean API tokens, Cloudflare API
tokens, any database password saved in a client, and for each one, ask whether it needs to exist permanently, or
whether it could be regenerated only when you're actually about to use it and left to expire otherwise. Rotate or
revoke anything you can't justify as needed right now. You won't get to true short lived by default machinery
alone with the tools you have today, that's genuinely a Part 4/Part 6 investment requiring a broker or a CA, but
you can absolutely get from "these keys have existed unrotated since I created this droplet" to "I know exactly what
I hold, and I trimmed it this week," which is most of the value on a one person operation anyway.

At company scale, this rung is where the SSH CA, the dynamic database credential engine, and session bound cloud
role assumption become mandatory infrastructure rather than best effort hygiene, because the number of credentials
in play scales with headcount and services, and manual tracking simply stops working past a small team.

Part 6, Just in time and break glass.

Short lived credentials (Part 5) solve "how long does a credential last once granted." This rung solves a different
problem: should the privilege even be standing at all, waiting to be used, or should it not exist until the
moment someone actually needs it?

The model is called just in time (JIT) access, and the shape is consistent across every implementation of it:
a person holds a privileged role as eligible, not active, meaning the permission exists on paper but grants
nothing by default. To actually use it, they go through an activation step: authenticate again (usually with MFA),
write down why they need it right now, and, depending on how sensitive the privilege is, wait for an approver to
sign off. Access is then granted for a bounded window, commonly minutes to a few hours, and it expires automatically
when the window closes, with no cleanup step required from anyone. Every activation leaves a full record: who, why,
when, for how long, approved by whom.

Two real implementations worth naming accurately:
AWS IAM Identity Center, paired with temporary elevated access workflows, is the modern replacement for
long lived IAM users, federated SSO grants temporary role assumption, and partner tooling on top of it can add
the request/approve/auto revoke flow for genuinely elevated production permissions.
Microsoft Entra Privileged Identity Management (PIM) is the activate MFA justify approve flow in its most
fully built out commercial form: a user clicks Activate, completes MFA, types a justification, optionally waits
for approval, and is live with the elevated role typically within under a minute, with the role itself
auto expiring on schedule. Worth flagging honestly: this capability sits behind Entra ID P2 licensing, which is a
real adoption blocker for smaller organizations, not a hypothetical one.

Break glass access is the deliberate exception built into this model, and it deserves to be built correctly
rather than as an afterthought, because it's specifically the path used when the normal path is unavailable, say,
the identity provider itself is down. Done right, a break glass credential is independently credentialed with no
dependency on SSO (if SSO is what's broken, a break glass account that requires SSO is worthless), has no
workloads or services attached to it so it can't quietly become someone's default convenience path, and alerts
loudly, immediately, to more than one person the moment it's used, followed by a mandatory review afterward of
exactly what happened and why. A break glass account nobody watches is just a second shared admin login with extra
steps.

The small scale version of this whole rung, doable by one engineer without any of the named platforms, is worth
building this week: keep your normal, everyday identity with only the access it needs day to day, and build a
separate, more privileged path, a different key, a different account, whatever your stack supports, that exists
specifically for the rare moment you need full control, and wire it so that using it fires a push notification to
your phone the instant it's touched. You don't need Entra PIM to get the core property: elevated access that
announces itself the moment it's used, rather than sitting silently available at all times.

Eligible, not active: privilege exists on paper, gets activated for a bounded window, and expires on its own.

At company scale, this rung is where the licensing conversation gets real, PIM's P2 requirement, or the cost of
enterprise JIT tooling, becomes a genuine line item, and the tradeoff between "cheaper, manual approval process" and
"expensive, fully automated one" is a legitimate design decision rather than a foregone conclusion either way.

Part 7, Network level security you should be conscious of.

This is the rung the source teaching flags as honestly optional to go deep on, and equally honestly says you'll
regret skipping entirely: "proper network level security is probably beyond what they're asking for, but good to be
conscious of. it's sometimes forgotten about, and becomes expected knowledge during incident."

The core idea is defence in depth applied at the network layer: no single leaked credential, on its own, should
be enough to reach or damage production, because there's a network boundary in the way too, independent of whatever
identity or credential controls exist above it. The concrete instance of this that matters most for you: your
production database should not be reachable from the public internet at all, full stop, regardless of how good
its password is. If the only thing standing between "the internet" and "your production data" is a password, you
have exactly one layer, and passwords leak, through phishing, through a compromised laptop, through a careless
paste into the wrong chat window. A second, independent layer, the database simply isn't routable from outside your
private network in the first place, means that single leak isn't automatically fatal.

Segmentation is the general version of this: dividing your infrastructure so that a compromise of one piece
doesn't hand over everything else for free. A web server that's been compromised shouldn't be able to freely call
out to your database's admin port if there was never a reason for that path to exist. Egress control, limiting
what a compromised host can call out to, not just what can call in to it, matters for the same reason and is
frequently the thing nobody thought about until an incident, when someone senior asks exactly the question this rung
exists to make you able to answer ahead of time: was the database routable from outside, and what could the
compromised host reach or call out to?

Be honest about the other side of this too, because the guide's grounding is honest about it: VPN as perimeter is
widely treated as an obsolete default for the same reason called out in Part 2, "connected to the VPN" was never a
meaningful proxy for "trustworthy," and VPN credentials themselves are a favorite phishing target precisely because
compromising one buys broad network trust in one step. But hold the nuance too: plenty of real world "zero trust"
rollouts still quietly reintroduce network trust zones and VPN like re authentication under a new name. "Zero trust"
is sometimes marketing dressed over incremental hardening rather than a clean architectural break, worth staying
skeptical of the label and judging the actual access path instead.

The worked, doable version of this rung on your own droplet is small and concrete:

If that scan comes back closed, you've built the core property this rung is teaching: a leaked database password,
by itself, gets an attacker nowhere, because there's no route to try it from. That's defence in depth in its
smallest honest form, one engineer, one config change, one verification command.

At company scale this becomes real network segmentation between tiers, formal egress allowlists, and someone whose
job includes being able to answer "was this reachable from the internet" instantly during an incident rather than
scrambling to find out under pressure.

Part 8, Audit, attribution, and proving it.

Every rung so far has been about preventing an incident. This one is about what happens once you're inside one,
and about the harder truth: an auditor, an enterprise customer's security questionnaire, or a regulator doesn't want
to hear that your controls are good, they want you to prove it, with records, on demand.

The test question this whole rung answers is the one that gets asked in exactly the worst possible moment: who
touched production at 3 a.m., and what did they run? If the honest answer is "we're not sure, we'd have to
reconstruct it from memory and whatever's in bash history on the box," you've failed this rung regardless of how
good every other control is. The properties that make the honest answer instead "here's exactly who, here's exactly
what, here's the full session replay" are: session recording (a full replay of what happened, not just a
summary), command level logging (every command run, attributable to a person, timestamped), and, critically, an immutable, off box audit trail, meaning the logs don't live only on the box that was accessed, because if
that box is the one that got compromised, on box logs are exactly the thing an attacker can quietly edit or delete on
their way out.

Real tooling doing pieces of this today, again without declaring a single winner because the honest answer is there
isn't one yet:
Teleport gives unified session recording, full terminal replay, plus command level audit logs across SSH,
Kubernetes, database, and web app sessions in a single place.
Azure Bastion Premium adds native graphical and SSH session recording, stored to a separate Azure Blob Storage
account, genuinely off box by construction, at the cost of the storage itself.
HashiCorp Boundary ships session brokering with audit events, typically leaning on Vault issued dynamic
secrets so there's frequently nothing long lived even worth trying to audit leak in the first place.
A wider open source landscape exists too and is worth knowing by name even without picking one, Apache
Guacamole, JumpServer, Pomerium, Warpgate, evidence that this is an actively evolving space with real options
at every budget, not a single vendor lock in situation.

Just as important as recording is the discipline of periodic access review that actually removes things. A
review that produces a spreadsheet nobody acts on is theater. A real review asks, on a schedule, "does this person
still need this access, right now, today" for every standing grant that exists, and removes the ones that fail the
test, which, if Part 5 and Part 6 have done their job, should be a very short list, because most access shouldn't
be standing at all.

The doable version of this rung on your own droplet, this week, without adopting any of the platforms above:

And set a real calendar reminder, quarterly is a reasonable cadence, to sit down and ask, of every credential and
every account with standing access to your droplet, "does this still need to exist." That reminder, kept honestly,
is the small scale version of the access review a real org runs formally.

At company scale, this rung is where session recording and audit trails stop being a nice to have and become the
literal artifact handed to an auditor or named in a security questionnaire response, "show us your access logs for
the last quarter" is a completely ordinary ask once you're selling to enterprise customers or operating under
regulation, and the honest answer needs to already exist, not get built the week the question arrives.

Part 9, Operating without standing access.

Here's the rung that makes everything before it survivable rather than just theoretically correct: if closing off
standing access means real work gets harder, people will quietly route around it, undocumented, unlogged, exactly
the outcome this whole discipline exists to prevent. So this rung is about doing the actual, real, everyday work of
running a production system without ever needing to just log in.

Deploys through pipelines, not hands. If shipping a change requires someone to SSH in and manually run a script,
that person now has a structural reason to hold standing SSH access forever, because "occasionally I need to
deploy" becomes the justification for permanent access. Route deploys through a pipeline instead, the pipeline
holds the (scoped, audited, non human) credential, a human triggers it, and no human ever needs a standing shell on
the production box just to ship code. Everything else about how to build that pipeline safely belongs to; what belongs here is the reason it matters for access: it's a direct replacement for
"I need to SSH in to deploy."

Runbooks and scripted operations. For the recurring things people do need to do in production, restart a
service, clear a cache, rotate a stuck job, write the privileged action once, as a script or a runbook step, run
through the same brokered path from Part 4, rather than as an ad hoc command someone types fresh each time from a
raw shell. This turns "I need root to fix this" into "I need to run this one specific, reviewed, logged operation,"
which is a dramatically smaller and more attributable grant of privilege.

Read replicas and read only consoles for investigation. The single most common reason someone reaches for
standing production database access is legitimate: they need to look at real data to understand a bug or answer a
question. Route that need to a read replica, never the primary, and put a short statement timeout, on the
order of fifteen seconds, on any ad hoc query console pointed at it, so a runaway query can't do damage even by
accident. This single pattern, read only console, replica only, short timeout, quietly removes the justification
behind a large share of "why does this person have prod DB creds" conversations.

Internal tooling that removes the reason to touch prod at all. The deepest version of this rung isn't a control
bolted onto direct access, it's building a purpose built internal tool that does the thing someone needed prod
access for, so the access itself is never requested in the first place. A support tool that lets someone look up
an account's status without a database console. An admin panel that lets someone reset a specific flag without a
shell. Every one of these is a permanent reduction in how often anyone needs the access this whole guide is about
governing.

The line that ties this rung together, and genuinely the line that decides whether an access discipline program
succeeds or gets quietly bypassed: a control that blocks work gets routed around. A control that arrives with a
better way to do the work gets adopted. Nobody resents a pipeline that deploys faster and more reliably than they
could by hand. Everybody eventually resents a rule that says "you can't SSH in anymore" if nothing was offered in
its place.

The doable version this week: pick one thing you currently do by manually SSH ing into your droplet, restarting a
service, checking a log, running a one off script, and turn it into something that doesn't require a shell at all:
a small script triggered by a systemd timer, a tiny endpoint you can hit instead of logging in, or a scheduled job.
Then set up one read only path into whatever data you actually query most often when debugging, scoped so it simply
can't write or run long.

At company scale, this rung is where an internal tools or platform team's mandate genuinely lives, building the
runbooks, the deploy pipelines, and the read only investigation tooling that make "nobody has standing prod access"
something people are glad about rather than something they work around.

Part 10, Designing the regime.

The first nine parts each taught one control in isolation. This one is about the judgment to choose how much of
this to actually build, for a given org, at a given size, under a given amount of regulatory exposure, and how to
migrate there without stopping delivery in the meantime.

Proportionality is the whole game. A five person startup with no regulated data does not need Entra PIM,
Teleport, and a formal quarterly access review board, building all of that would be over engineering that slows
delivery for a threat model that doesn't yet exist. A healthcare or financial services company with real regulatory
exposure that's still running on shared SSH keys and a bastion nobody's rotated the keys on in two years is
under engineered against a threat model that's already live. The judgment call this rung is training is: what does
this org, at this size, with this amount of what's at stake, actually need, not "what does the fanciest
tooling do," and not "what did the last place I worked do regardless of whether it fits here."

The migration sequence, when moving from "everyone has the password" toward a real access layer, has a real
order to it, and the order matters because each step makes the next one safe to do without stopping delivery:
Identity and MFA first. Named accounts, single sign on where you can manage it, multi factor everywhere.
Nothing later in this list works without this being true first, because every later control depends on being
able to say who.
Remove standing access and close the network path. Kill shared accounts, close the exposed SSH port or
database port, route through a broker or a private network instead. This is the step that actually shrinks blast
radius the most, and it's the one most often skipped because it's the most visible change to daily workflow.
Short lived credentials. Move off static keys and static passwords toward certificates, dynamic secrets, and
session bound cloud role assumption.
Just in time access. Turn standing privileged roles into eligible but inactive ones, activated on demand with
a reason.
Recording and audit. Once the access path itself is brokered and consistent, session recording and
command level logging become straightforward to bolt onto that one seam, rather than needing to be stitched
together across a dozen different ad hoc access methods.

Doing these out of order tends to fail: trying to add JIT approval workflows before you have named identities gives
you an approval process for a request that can't be attributed to anyone. Trying to add session recording before
you've consolidated onto one access seam means recording five different ad hoc paths instead of one.

The legacy system problem. Every real org eventually hits a system that simply cannot support any of this, an
old appliance with a single shared admin password baked in, a vendor tool with no SSO integration, a database engine
too old for dynamic credentials. The honest answer is not "fix it", that's often not possible without a rewrite or a
vendor relationship you don't control, the honest answer is wrap it: put it behind the same brokered access
seam as everything else, so that even though it can't enforce per identity access internally, reaching it at all
still goes through your identity aware proxy, gets logged there, and is time boxed there. The legacy system doesn't
get modernized; the path to it does.

The cultural half, said plainly, one more time because it's the thing that actually determines outcomes: any
control that's slower than the workaround will be worked around, and the workaround will be undocumented and
unlogged, which is strictly worse than not having the control at all, because now you have a false sense of
coverage. Every control in this guide has to justify itself against that test: does it make the right thing easier,
or does it just make the wrong thing feel more effortful, without removing the wrong thing as an option?

Your deliverable, this week: write a one page access policy for your own systems, the droplet, your Cloudflare
account, your Tailscale tailnet, anything else you personally operate. It doesn't need a template; it needs to
actually state, in plain sentences: who can reach what, through what path, with what credential lifetime, and what
gets logged. Then compare it, honestly, against what's actually true today, and close the biggest gap first.

The migration sequence, each step makes the next one possible without stopping delivery.

Closing: audit your own setup this weekend.

Here's the concrete pass, rung by rung, to run against your own droplet, Cloudflare account, and Tailscale tailnet.
Each one should take minutes, not hours, and each one is something you can act on immediately.
Inventory the paths (Part 1). List every route from your laptop to anything that matters, SSH keys,
database credentials, tunnel configs, tailnet membership, cloud API tokens. Write it down; you can't shrink a
surface you haven't located.
Kill one red flag (Part 2). If you're SSH ing in as root or with password auth enabled, that's today's
target. If that's already fixed, pick the next one on the list, a production credential sitting in a or
GUI client is the next most common.
Confirm attribution (Part 3). Check for a recent sudo action and confirm it's tagged to a
named account, not anonymous root. Enable MFA on your cloud provider console, your Cloudflare account, and your
Tailscale account if it isn't already on.
Close the standing network path (Part 4). Deny inbound 22 on the droplet's firewall and confirm you can still
reach it exclusively through Tailscale or a Cloudflare tunnel.
Trim long lived credentials (Part 5). Go through every API token and SSH key you hold that reaches
production infrastructure. Revoke or rotate anything you can't justify needing to exist permanently, starting
right now.
Build one break glass path (Part 6). Set up a separate, more privileged credential from your everyday one,
and wire a notification so you know the instant it's used.
Prove the database is unreachable (Part 7). Confirm the database is bound to localhost or a private
interface, and run an nmap scan against the droplet's public IP from an outside machine to confirm the port
comes back closed.
Ship logs off box (Part 8). Set up a simple rsync or equivalent that copies auth and sudo logs somewhere
other than the droplet itself, and put a real quarterly reminder on your calendar to review what's still granted.
Convert one manual task into a pipeline or script (Part 9). Pick the thing you SSH in most often to do, and
turn it into something triggered without a shell session, a systemd timer, a small script, a scheduled job.
Write the one page policy (Part 10). Who can reach what, through what path, with what credential lifetime,
what gets logged. Then compare it against what's actually true, and close the biggest gap.

That's the whole discipline, compressed into a weekend's worth of concrete, checkable work. None of it requires
adopting an enterprise platform to start, it requires deciding, deliberately, that your laptop can reach nothing by
default, and that every path from here to production is one you can name, justify, and prove.


Part 5. Deployment Makes It Real.

Deployment Is What Makes It Real.
Code in GitHub can't delete a customer's data. The running process on your droplet can. Everything in this guide exists because that gap is real.

Tier: Beginner
Lesson handle: L01 deployment makes it real

TL;DR.
Source code, a build artifact, and a running production system are three different things with three different risk profiles, only the last one can hurt anyone.
"Access to production" means a human or process can reach the running system: SSH in, open a DB console, call an admin API, read a secret. That's the thing this whole guide governs.
Blast radius is what a credential or session can do if it's misused, right now, by anyone holding it, not what you intend to do with it.
Standing access, a path that's open all the time whether or not anyone is using it, is the default failure mode. It costs you every second it exists, even the seconds nobody's looking.
The instinct to build here: stop thinking "my laptop can reach everything, and that's convenient." Start thinking "my laptop can reach nothing, and I request a bounded path when I have a bounded reason."
The first artifact in this guide is not a tool or a policy, it's a list. You're going to write down every way your own machine can currently touch something real.

Intuition.

You keep a spare house key under the mat. It's convenient, you never get locked out. It's also a standing, unattributed, unaudited path into your house that exists 24/7 whether you're home, asleep, on vacation, or dead. Anyone who finds it has exactly your access, and there's no log of who used it or when.

That's a file with production database credentials sitting on a developer laptop. That's a root SSH key with no passphrase, valid forever, sitting in. That's a shared "admin" login three people know the password to. None of these things are being used maliciously most of the time, they're just there, waiting, the way the key under the mat is there. The cost isn't "someone will definitely use it." The cost is that the path exists at all, priced in every second, whether or not it's ever walked.

Now contrast that with a hotel key card. It's cut for one guest, works on exactly one door, expires at checkout, and the front desk has a timestamped log of who was issued which card for which room and when it stopped working. If a maid, a guest, and a manager all walk into 214, the hotel can tell you which one used a key and which one used a passkey override, and the passkey override itself is logged and rare. That's what a mature access layer looks like: narrow, temporary, attributable, and revocable by design, not because someone remembered to be careful, but because the system doesn't offer any other shape.

Ben already runs a spare key house: a DigitalOcean droplet he SSHs into directly, Cloudflare tunnels he stood up himself, cloud accounts with passwords he knows by heart. None of that is wrong for a one person side project, the stakes are his own. The upgrade this guide teaches is the muscle memory for when the stakes stop being only his own.

What's actually happening.

Three different things that get flattened into "the code".

When people say "the code," they usually mean one of three distinct artifacts, and conflating them is where a lot of sloppy security thinking starts:
Source, the text in your git repository. It describes what should happen. It has no runtime, holds no customer data, executes nothing on its own. A leaked repo is a confidentiality problem (IP, maybe secrets accidentally committed) but by itself it does not have a blast radius against anyone's data, it has to be built and run first.
Build artifact, a compiled binary, a Docker image, a deployed static bundle. Closer to real, but still inert until something schedules it and points it at real infrastructure, real database connection strings, real API keys, real traffic.
Running production system, the artifact, executing, wired to real databases holding real customer data, real payment processors, real users depending on it right now. This is the only one of the three that can actually hurt someone. This is the thing "production access" refers to.

The reason this distinction matters for this guide specifically: engineers are trained from day one to secure source (code review, branch protection, secret scanning, see (././secrets management/ index.md) and (././supply chain security/ index.md)) and to secure the build (CI/CD hardening, see (././cicd pipelines/ index.md)). Far fewer engineers have ever been handed a rule for securing the path a human takes to reach step 3. That's the gap this guide fills. It's not about the application's security surface (see (././owasp top 10/ index.md)) or the network's security surface (see (././networking/ index.md)), it's about who can get in, through what door, proven how.

Blast radius: what the credential can do, not what you'll do with it.

Blast radius is a simple question asked honestly: if this credential, session, or key were used right now by someone other than its intended holder, what is the worst thing that happens?

A read only credential against a staging replica: small blast radius. A root SSH key to the box running the production database, with no MFA, no expiry, and a copy sitting in a laptop's folder: enormous blast radius, that key can read every customer record, drop every table, and pivot to anything else reachable from that host. The credential doesn't know or care that you're a trustworthy person who'd never misuse it. It only knows what it's capable of if it leaves your control, through phishing, a stolen laptop, a compromised dependency, or you just fat fingering the wrong command against the wrong host at 2 a.m.

This is why "I trust myself" is not a security control. Blast radius isn't a statement about your intentions; it's a statement about the credential's capability, full stop.

Standing access: the cost of a path that's always open.

Standing access is any path to production that exists continuously, independent of whether it's currently being used: a permanent SSH key, an always valid VPN certificate, a cloud IAM user with a password that never rotates, a shared login three people remember. The alternative, what most of this guide builds toward, is access that is requested, bounded, and expires: you ask for a window, you get exactly the door you asked for, and when the window closes the door is gone, whether you remembered to close it or not.

Standing access is attractive because it's convenient, no request, no wait, no friction. That convenience is exactly its cost. A standing path is a target 24 hours a day: it can be phished, socially engineered, found in a leaked laptop backup, or just misused on a bad night, and it will still be sitting there open the next morning whether anyone touched it or not. A bounded path only exists for the minutes it's needed, so there's a vastly smaller window in which any of that can happen, and a paper trail (who requested it, for what, for how long) attached every time it does.

None of this claims that request and expire access is free, every gate you build is friction someone will feel, and friction that's slower than the workaround gets routed around (this recurs at L09 and L10). The point of this lesson is only that the friction is buying something real: a shrinking of the window and a paper trail, not busywork for its own sake.

Why this gets treated as a security boundary at all.

If application code is going to have bugs (it always will), and infrastructure is going to have misconfigurations (it always will), the access layer is the thing standing between "a mistake happened" and "a mistake happened and an unaccountable number of people or unrevoked credentials could have caused or worsened it." A hardened access layer doesn't prevent every incident, it bounds who could have caused it and how fast the door can be shut. That's a genuinely different, and cheaper to maintain forever, kind of security investment than most people expect: harden the path once, and it pays out for years, in contrast to application level security which needs continuous attention as the app itself keeps changing (see (././defense in depth/ index.md) for how these layers stack).

Only the running system carries real blast radius, and today, your laptop is the shortest path to it.

The workflow (copy this).

This lesson's job is to get you from "I've never written this down" to "I have a complete, honest list of every way my machine currently reaches something real." Do these in order.
List every host you can SSH into.

For each one: is it production, staging, or genuinely disposable? Write down which.
List every long lived key sitting on disk.

Note the age of each key. A key you generated two years ago and have never rotated is exactly the "spare key under the mat" from the Intuition section.
List every tunnel and mesh network your machine is a member of.

Each entry is a standing path from this laptop into something. Note what's on the other end of each.
List every cloud account session and access key.

Anything in as a static access key (not an SSO brokered temporary session) is standing access by definition, this gets addressed head on in L05.
List every database your machine can reach directly, and how.
Check for connection strings in shell history, files, or app config that point at anything other than localhost:

For each hit, note: does this point at production? Is the credential a full read/write superuser, or something scoped?
For every item above, write down three things: what it can reach, what it can do there (read only? admin? root?), and whether it expires on its own or persists until you manually revoke it.

That list, not a diagram, not a tool, not a policy doc, is the actual surface this entire guide exists to shrink. Every later lesson in this guide (identity, the access layer, short lived credentials, JIT, audit) is a specific technique for taking one row off that list, or turning a standing row into a bounded one.

Produce the artifact.

Build your own access inventory, a single markdown table, checked in wherever you keep your own notes (or start it as a page in your paperstack). One row per path you found in the workflow above:

Do this honestly, including the embarrassing rows. This table is not for anyone else yet, it's the baseline you'll diff against at the end of L10, when you write the one page access policy and can point at exactly which rows got closed.

Pitfalls.
"It's just my own droplet, who cares.", The tell: reasoning about risk from your identity ("I'm trustworthy") instead of the credential's capability (what happens if this specific key leaves your control). Scale doesn't change the shape of the mistake, only its cost when it lands.
Treating "I have a password manager" as equivalent to "this access is bounded.", The tell: a strong, well stored password is still a standing credential if it never expires and works forever once entered. Strength and duration are different axes; see (././secrets management/ index.md) for storage, but duration is this guide's problem.
Skipping the inventory because "I already basically know what I have access to.", The tell: when asked to actually write it down, people routinely find a forgotten tunnel, an old key, or a they didn't remember copying to a second machine. The list is the exercise; a mental model of the list is not the same artifact.
Confusing "the repo is private" with "production is secure.", The tell: conflating source level confidentiality (who can read the GitHub repo) with runtime blast radius (who can reach the running system). A private repo with a public, unauthenticated admin endpoint is still wide open.
Assuming this is a "big company" problem., The tell: waiting for headcount or a compliance mandate before building any of this. The access layer is cheapest to build small, before there are five people's worth of standing habits to unwind.

Common misconception.
"If my code is reviewed and my repo is private, my production system is secure."

Code review and repo privacy protect the source. They say nothing about who can SSH into the box running that code, who holds the database credential, or whether that credential expires. A perfectly reviewed, perfectly private codebase can still be one leaked file away from a full data breach, because the breach doesn't happen at the source layer, it happens at the access layer, and that's a separate thing to secure on purpose.
"Production access is a policy problem for security teams, not something I build myself."

At one person or small team scale, there is no separate security team, the engineer running the droplet is the access layer, whether or not they've named it that. Waiting for someone else to formalize this means running with zero access discipline in the meantime. The discipline is buildable solo, starting today, on infrastructure you already own.

Check yourself.
Why doesn't a leaked GitHub repo, by itself, have a "blast radius" against customer data?

Because source code is inert, it describes behavior but isn't running anywhere. It has to be built and deployed against real infrastructure (real database, real API keys, real traffic) before it can act on anything. The blast radius exists at the running system layer, not the source layer, even though a leaked repo can still be a serious confidentiality or IP problem.
You have an SSH key that's five years old, has no passphrase, and you've never rotated it. Is this standing access or bounded access, and why does the distinction matter?

Standing access, it works forever, for anyone who obtains it, with no expiry and no request step. It matters because the cost of a standing credential is priced in continuously (every day it exists is a day it could be stolen or misused) versus a bounded credential, which only carries risk for the narrow window it's valid.
A teammate says "I trust myself, I'd never misuse this admin key." Why doesn't that answer the blast radius question?

Blast radius is a question about what the credential can do if it ends up in the wrong hands, through phishing, a stolen device, a compromised dependency, or simple human error, not a question about the holder's intentions. Trustworthiness doesn't shrink what the key is capable of once it leaves the trusted person's control.
Why is the access layer described as something you "harden once and benefit from for years," in contrast to application security?

Application code changes constantly, so its security surface needs continuous re review as features ship. The access layer, who can reach production, through what path, proven how, is comparatively stable infrastructure. Getting it right (identity based, short lived, bounded) pays out passively for years, rather than requiring the same ongoing vigilance application code does.
What's the actual deliverable of this lesson, and why is it a list instead of a diagram or a tool?

A personal access inventory: every SSH host, key, tunnel, cloud session, and database connection your own machine can currently reach, with its privilege level and whether it's standing or bounded. It's a list rather than a diagram because the goal is completeness and honesty about what exists today, every later lesson in this guide is a technique for removing or bounding one row of that exact list.

Terms used.
Blast radius, (./dictionary.md)
Standing access, (./dictionary.md)
Build artifact, (./dictionary.md)
Access layer, (./dictionary.md)
Bounded access, (./dictionary.md)

Going deeper.
Next in this guide: (./L02 red flags catalogued.md), turn the inventory you just built into a named list of red flags, and kill one this week.
Where credentials should actually live once you stop keeping them on your laptop: (././secrets management/ index.md)
What "production" means as an environment, distinct from the path used to reach it: (././environments/ index.md)
How to change production safely once you're allowed near it: (././processes/safe change/ index.md)
The layered defense idea that this guide's single seam fits into: (././defense in depth/ index.md)


Part 6. Red Flags Catalogued.

The Red Flags, Catalogued.
If you're SSH ing straight into prod, that's a red flag. If your creds to the prod DB are sitting on your machine, that's a red flag. This lesson names the whole family of them, and what to build instead of "be more careful."

Tier: Novice
Lesson handle: production access discipline/lessons/L02 red flags catalogued.md

TL;DR.
Six habits mark an unmanaged access regime: direct SSH into prod, prod DB creds on a laptop, a shared admin account, a long lived personal access token, a full of production values, and a VPN whose only decision is in or out.
Every one of them feels reasonable in the moment, that's exactly why they spread. Each is a local optimization (save ten minutes today) that produces a systemic cost (an unbounded, unattributable, unrevocable path into your running system) discovered only during an incident.
"Be more careful" is not a fix, because none of these habits fail from carelessness. They fail from structure, a credential that never expires, an identity that isn't a person, a network decision that's binary. Careful people using a broken structure still get burned.
The fix for each is structural too: something that expires, something that names a person, something that's brokered rather than possessed.
This lesson is a catalogue, not the full cure, the actual replacements (identity, the access layer, short lived credentials, JIT) each get their own lesson later in this guide. Read this one to learn to recognize the smell.
You will find at least one of these on your own droplet. That's not a confession, it's the starting condition every engineer who owns infrastructure shares, this guide exists to move you off it.

Intuition.

Picture a building where the front door has one master key. Every employee, every contractor, every past employee who never turned theirs in, all holding a copy of the exact same key, cut from the exact same blank, opening the exact same lock.

Now something goes missing from the building. Security pulls the log. The log says: "the front door opened at 3:14 AM." That's all it says. It can't say who, because the key doesn't know who's holding it, it only knows it fits the lock. To find out who was in the building, you now need alibis, camera footage, guesswork. The key itself gave you nothing.

That's what a shared admin account, a static SSH key, a full of prod values, and a long lived token all have in common: they are all master keys. They open the door. They don't say who opened it, and they never stop opening it until someone remembers to change the lock, which, since it's a master key everyone shares, means coordinating a rekey across every person who was ever handed a copy. Nobody does that on a Tuesday, so it doesn't get done.

The fix a serious access regime reaches for is not a better master key. It's replacing the master key with a badge reader: something issued to one named person, valid for a window, logged on every use, and revocable individually without touching anyone else's access. Every red flag below is a master key. Every replacement is a badge reader.

What's actually happening.

Red flag 1, SSH ing straight into production.

Why it feels reasonable: it's one command, it's the tool you already know, and it's fast. gets you a shell in two seconds. Compare that to whatever the "proper" path costs, a request, a broker, a session that expires, and the direct route wins on every axis except the one that matters.

What it actually costs: the connection terminates at a human's terminal with no intermediary that knows anything about the session other than "an SSH connection happened, authenticated with this key." There's no per command record beyond what the shell history on that box happens to keep (which the person with the shell can also edit or clear). If the key that got you in is ever used from somewhere you didn't authorize, a stolen laptop, a compromised CI runner that had the same key baked in, the path from "attacker" to "root shell on the database host" is exactly as short as yours. You built the shortcut for yourself; it's a shortcut for whoever else gets the key too.

Structural replacement: there should be no route from a laptop to a production shell at all. Access goes through a broker, a bastion at minimum, an identity aware proxy properly, that authenticates the human, authorizes the specific action, issues a short lived credential, and records the session. That's the entire subject of L04, The Access Layer and L05, Short Lived Everything; this lesson just needs you to recognize that a working ssh command straight to a prod hostname is the smell, not a convenience.

Red flag 2, prod DB credentials sitting on your machine.

Why it feels reasonable: you needed to check one row, one time, to debug something. Pulling the connection string into a local psql or a GUI client (TablePlus, DBeaver, Azure Data Studio) is the fastest way to look. So you save it. Now it's saved forever, because nobody goes back to delete a saved connection.

What it actually costs: a database credential on a laptop is now subject to every risk the laptop carries, disk theft, malware, a misconfigured backup tool that syncs to a personal cloud account, a screen share where the connection panel is visible for half a second. And it's primary access: most local DB clients don't distinguish read from write, so "I just wanted to look" and "I can drop the table" are the same credential. Worse, it's usually a credential that was never scoped to you, it's the same connection string three other people also have saved locally, which means revoking it because your laptop was compromised means rotating it for everyone.

Structural replacement: humans should reach production data through a read only path with a short statement timeout, ideally against a replica rather than the primary, never a raw primary connection string held locally. That pattern is built out fully in L09, Operating Without Standing Access; the credential lifetime half of it is in L05, Short Lived Everything. For now: if you can open your DB client right now and connect to prod without requesting anything, that's the flag.

Red flag 3, a shared admin account.

Why it feels reasonable: setting up individual accounts for every person and every service is work, IAM users, SSH keypairs, permission sets, onboarding steps. One shared admin login (or one shared root droplet password, or one shared cloud console login) is one thing to remember and zero things to provision per new person.

What it actually costs: this is the master key problem stated directly. A shared account has no way to answer "who did this", every action taken through it is attributed to the account, not the person typing. When someone leaves the team, the account either still works for them (nobody rotated the password) or gets rotated and now everyone else has to be told the new one out of band, usually over Slack, usually in plaintext. Both outcomes are bad, and there's no third option with a shared account, the structure doesn't support "remove this one person's access" as an operation, only "change the shared secret for everyone."

Structural replacement: every human identity that can act on production is a named account, ideally behind SSO, ideally with MFA, and privileged actions are attributable to that name in an audit log. This is the entire subject of L03, Identity Before Access, read it next if this is the flag you're carrying.

Red flag 4, a long lived personal access token.

Why it feels reasonable: a GitHub PAT, a cloud API key, a CI service token, you generate it once, paste it into a script or a CI secret, and it works forever. No expiry to fight with, no refresh flow to build. It's the "set it and forget it" option, and "forget it" is doing a lot of work in that sentence.

What it actually costs: a token with no expiry is a token that, once leaked, committed to a repo, logged by an overly verbose script, pasted into the wrong Slack channel, stays valid until someone notices and manually revokes it. Long lived tokens are the single most common thing security scanners find in public repos precisely because they're the kind of credential nobody thinks to rotate; there's no forcing function. And because they're usually scoped broadly (easier to generate one token with everything than to scope five narrow ones), a single leaked token often grants far more than the one task it was created for.

Structural replacement: short TTLs by default, scoped to the minimum the task needs, with an expectation that tokens get regenerated rather than reused indefinitely. The mechanism, SSH certificate authorities, session bound role assumption, dynamic secrets, is the whole subject of L05, Short Lived Everything; storage and rotation of the secrets themselves is covered in secrets management, which this lesson deliberately doesn't re teach.

Red flag 5, a file holding production values.

Why it feels reasonable: your app already reads config from locally. Pointing that same file at the production database, the production API keys, the production everything, means your local dev environment now behaves exactly like prod, which is genuinely useful for reproducing a bug. It's the path of least resistance, and it works.

What it actually costs: now the boundary between "my laptop" and "production" is a single file with no access control beyond your OS file permissions, frequently sitting in a project directory that gets tarred up for a backup, dragged into a zip to send a teammate "the whole project," or accidentally 'd in a moment of hurry despite a entry that only works if nobody ever creates or alongside it. The values inside are usually the same DB credentials and API keys from red flags 2 and 4, this is often just where those two other red flags physically live.

Structural replacement: local development points at local or staging resources, full stop. If a production value must be reachable for legitimate debugging, it comes from the same brokered, short lived path everything else does, not a plaintext file that outlives the reason it was created. Where and how secrets should actually be stored and injected is the full subject of secrets management; the distinction between environments that should never share credentials is covered in environments.

Red flag 6, a VPN whose only decision is in or out.

Why it feels reasonable: a VPN is the classic "secure the perimeter" model, and it's genuinely simple to reason about: connect, and you're inside the trusted network; don't connect, and you're not. One decision, one gate, done.

What it actually costs: the VPN's authorization model is binary, it decides whether you're on the network, not whether you're allowed to do the specific thing you're about to do. Once connected, a compromised VPN credential (phished, reused from a breached password list, stolen via malware) grants the same broad network reach any legitimate employee has, and lateral movement from there is a network routing problem, not an authorization problem, because the VPN already decided "trusted" the moment you connected. Full coverage of why VPN as perimeter is considered obsolete, and what identity aware access replaces it with, is in L04, The Access Layer and L07, Network Level Security You Should Be Conscious Of; a related but distinct topic, WireGuard mesh networking as Ben already uses it, is in tailscale.

The pattern underneath all six.

Every red flag follows the same arc, a shortcut nobody meant to make permanent, found by an incident instead of a review.

Notice what all six have in common: none of them are caused by a bad person doing a bad thing. They're caused by a reasonable person doing the fast thing, repeatedly, in a structure that never forces reconsideration. That's why "be more careful" doesn't work as a fix, carefulness is a property of a person on a given day, and these habits fail on a day nobody was thinking about them at all. A structural fix, something that expires on its own, something that requires a name to exist, something that has to be requested rather than already sitting there, doesn't depend on anyone remembering to be careful. It fails safe by default.

The workflow (copy this).

Use this as a five minute self audit, run against your own stack right now.
Check for direct SSH to anything you'd call production.

If either returns a hit, you have red flag 1.
Check for saved DB connections pointed at production.
Open your DB client of choice and look at saved connections. If any connection string contains a production hostname or the production database name, you have red flag 2, right now, without opening a ticket or asking anyone.
Check for shared accounts.
Ask: "if I got hit by a bus tomorrow, would anyone need to change a password that other people also use?" If yes, you have red flag 3.
Audit token expiry.

Then check your token settings pages (GitHub becomes Settings becomes Developer settings becomes Personal access tokens; your cloud provider's IAM console) for any token with "No expiration" or an expiry more than 90 days out.
Grep for files with production looking values.

Then open the hits and check whether the values are real production credentials, not just the word "production" in a comment.
Check what your VPN or tunnel actually decides.
If connecting grants you reach to everything on the private network rather than to the one specific service you needed, that's red flag 6, even if the tool itself (Tailscale, WireGuard) is a fine one, the flag is the all or nothing ACL, not the tool.

Produce the artifact.

Build a Red Flag Scorecard for your own stack: a short markdown table, one row per red flag, with three columns, Present? (yes/no), Where exactly (the file, the account, the saved connection), and Kill date (a real date, not "soon"). Example:

Pick the row with the nearest kill date and actually close it before moving to L03. This guide is going to keep handing you replacement mechanisms, the scorecard is what makes sure the replacements land somewhere real instead of staying theoretical.

Pitfalls.
Treating this as a one time cleanup instead of a standing check. The tell: you did the audit once, six months ago, and haven't looked since. New tokens, new saved connections, and new files accumulate at the same rate they always did, the habits that created the first ones are still active until you replace the structure, not just the instance.
Fixing the instance but not the habit. The tell: you delete the saved DB connection, then reach for "just one more quick check" next week and recreate it. Deleting today's copy of a red flag without building the replacement path (L04/L05/L09) guarantees a new copy shows up.
Assuming "small team" or "it's just my side project" exempts you. The tell: reasoning "this is fine at my scale." The habits are exactly as dangerous at one engineer and one droplet as at a thousand person org, what changes with scale is only how many people share the blast radius, not whether the blast radius exists.
Confusing "I rotated the credential" with "I fixed the red flag." The tell: you generate a new PAT with the same no expiry setting. Rotation without a structural change (an actual TTL, an actual broker) just resets the clock on the same problem.
Scoping the audit to servers and forgetting SaaS admin panels. The tell: you checked SSH and DBs but never asked whether your Cloudflare, DigitalOcean, or GitHub org owner login is itself a shared or unexpiring credential, those consoles are production too.

Common misconception.
"These are compliance checkboxes for big companies with auditors. On my own project, I am the auditor, so it doesn't matter."

The audit is not what makes these dangerous, the audit only makes them visible. A leaked long lived token, a stolen laptop with saved prod DB creds, a shared password nobody remembers to rotate: all of these hurt exactly as much on a one person project as inside a regulated org. The org just has a formal process that forces the discovery before an incident does; without one, you find out the same way everyone eventually does, during the incident, when it's expensive.
"SSH ing into my own droplet is different, because it's my droplet."

Ownership of the box doesn't change what the key does once it leaves your control, a stolen laptop, a compromised dependency in a script that reads, or a backup tool that syncs your SSH directory somewhere you didn't intend all bypass "it's my droplet" entirely. The risk isn't about permission to access the box; it's about how much reaches an attacker the moment any one credential is compromised.

Check yourself.

Q1: Why doesn't "just be more careful" fix any of these six red flags?

Because none of them fail from a moment of carelessness by an otherwise diligent person, they fail from a structure that has no expiry, no name, and no bounded scope built in. A careful person using a shared account, a static key, or a no expiry token is still exposed the day their laptop is stolen or their credential leaks, regardless of how careful they were being. The fix has to change the structure (something that expires, something that's named, something that's brokered) because carefulness isn't a property the structure can rely on.

Q2: What do a shared admin account and a file with production values have in common, structurally?

Both are master keys, a single credential that grants broad access, is shared or copied across contexts, has no built in expiry, and can't answer "who used this" on its own. The shared account fails to attribute an action to a person; the file fails to bound where a credential can travel. Both require a coordinated, manual rotation across everyone who holds a copy when something goes wrong, which is exactly why neither gets rotated in practice.

Q3: Why is a long lived personal access token more dangerous than the same token with a 90 day expiry, even if neither ever leaks?

Because "even if it never leaks" isn't the risk model, the risk model is "when it eventually does leak, how long is the window of exposure and how much has to happen manually to close it?" A no expiry token stays valid until a human notices and revokes it, which could be months. A 90 day token bounds the exposure window automatically, with no human action required, even if nobody ever notices the leak at all.

Q4: A VPN gets you "in," then your production database is reachable to anyone else also connected. What's the actual authorization gap here?

The VPN's decision is binary, connected or not, and stops there. It doesn't ask "is this specific identity allowed to reach this specific database for this specific purpose right now." Once inside, reachability is a network routing fact, not an authorization decision, so a single compromised VPN credential grants the same broad reach as any legitimate connected user, and containing it becomes a network segmentation problem after the fact instead of an access decision made up front.

Q5: You just deleted a saved production DB connection from your local client. Have you actually closed the red flag?

No, you've removed one instance of it. The underlying habit (reaching for a live primary connection whenever you want to check something) is still active, and without a replacement path (a read only console against a replica, a short statement timeout, a brokered session) the same saved connection reappears the next time you need to "just check one row." Closing the red flag means the replacement path exists and is the path you'd actually reach for next time, not just that today's saved connection is gone.

Terms used.
Blast radius becomes./dictionary.md
Standing access becomes./dictionary.md
Bastion / access broker becomes./dictionary.md
Short lived credential / TTL becomes./dictionary.md
Break glass account becomes./dictionary.md
Identity aware proxy becomes./dictionary.md

Going deeper.
L01, Deployment Is What Makes It Real, if you haven't inventoried every path from your laptop to production yet, that comes before this catalogue means much.
L03, Identity Before Access, the direct fix for red flag 3 (shared accounts) and the foundation everything after it builds on.
L04, The Access Layer, the direct fix for red flags 1 and 6 (direct SSH, all or nothing VPN).
L05, Short Lived Everything, the direct fix for red flags 2 and 4 (standing DB creds, no expiry tokens).
secrets management, where credentials should actually live instead of a file (red flag 5); this guide doesn't re teach storage, only the access path to it.
environments, why local, staging, and production should never share credentials in the first place.


Part 7. Identity Before Access.

Identity Before Access.
Before you can decide what someone is allowed to do, you have to know, for certain, who they are. Everything else in this guide, short lived credentials, JIT elevation, session recording, is built on top of that one fact.

Tier: Novice
Lesson handle: L03 identity before access

TL;DR.
Authentication answers "who are you." Authorization answers "what are you allowed to do." You cannot have working authorization if authentication is shared or anonymous, the permission check is only as good as the identity behind it.
A strong shared credential (root's password, one droplet SSH key everyone has, one admin token in a group chat) is still a broken access control, no matter how long or random it is. Strength of secret and quality of attribution are different axes.
Shared credentials fail three specific ways: can't be revoked per person (revoking it locks out everyone), can't answer "who" (a log entry says "root did X," not "Ben did X"), and outlive offboarding (nobody remembers to rotate it when someone leaves, so it just. doesn't get rotated).
SSO isn't a login convenience feature, it's the single front door that makes every downstream system inherit one identity provider's notion of who's real, who's still employed, and who just got their MFA revoked.
Human identities, service accounts, and workload identities are three different categories that get accidentally collapsed into "a login", collapsing them is where most of the damage starts.
On a one person droplet the discipline still applies: named accounts, MFA where it's available, no root login, no password login, and the willingness to actually go read the auth log and confirm it says a name and not a mystery.

Intuition.

Picture two apartment buildings.

Building A has a single front door key. Everyone who's ever lived there, worked there, or fixed something there has a copy. The lock has never been rekeyed because nobody's sure who has copies anymore. When something goes missing from a unit, the building log says "the front door opened at 2:14 AM", and that's the entire investigation. It doesn't say whose key it was, because it can't; every key is identical.

Building B has a doorman and individually badged key fobs. Every fob is tied to one resident's name in the building's system. When someone moves out, their fob is deactivated, not reissued, not "please give it back," just switched off centrally. The log says "unit 4C's fob opened the door at 2:14 AM," and unit 4C's badge photo is right there.

Building A's lock might be an extremely well made lock. Pick resistant, expensive, drilled steel. It doesn't matter. The lock's strength was never the vulnerability, the fact that the same key opens the door for everyone, forever, and the log can't tell them apart is the vulnerability. That's the difference between a strong secret and a real identity system, and it's exactly the gap between "one root password on the droplet that you and your cousin both know" and "two named accounts, each with their own key, each showing up by name in the log."

What's actually happening.

Authentication vs. authorization, two separate questions, one common mistake.

Authentication is the proof of identity step: a password, a key, a fingerprint, an MFA code. Authorization is the decision step that comes after: now that I know who you are, what are you allowed to touch. The mistake that produces most bad access setups is treating these as one step, "you got in, so you must be allowed to be here." SSH's authorized keys file conflates them almost by design: possessing the private key both authenticates you and implicitly authorizes whatever that account can do. There's no separate "who is this" step from "what can they do" step, they're fused into one file on disk.

Once you deliberately split the two questions, you can ask them independently: authentication can get stronger (MFA, short lived certs, hardware keys) without authorization changing, and authorization can get more granular (this person can read but not write, this person can reach staging but not prod) without touching how anyone proves who they are. Splitting the two is what makes the rest of this whole guide possible, every later lesson on short lived credentials, JIT access, and audit trails assumes authentication and authorization are separately engineered, not one fused login event.

Three kinds of "identity" that get collapsed into one.

It's worth naming these because production systems have all three, and treating them the same is a recurring source of trouble:
Human identity, a person, tied to an email, a name, an HR record if the org has one, an SSO account. Should always be individually attributable. This is what MFA protects.
Service account, a non human identity representing an application or automated process (a CI pipeline, a cron job, a backup script). Not tied to a specific person, but should still be tied to a specific purpose, narrowly scoped, and ideally short lived or rotated rather than a permanent static credential sitting in a config file.
Workload identity, the modern refinement of a service account: instead of a static credential the workload holds, the platform attests to what the workload is (this is pod X in cluster Y, this is instance Z in this account) and issues short lived credentials based on that attestation, with nothing long lived to leak. (Deeper cloud specific mechanics of this belong in and, not re taught here.)

The failure mode is using a human's personal credential to authenticate a service (a deploy script that SSHes in using someone's personal key), or using a shared service style credential for a human ("just use the deploy key to SSH in, it's easier"). Both directions blur who, or what, actually did something, and blurring that is precisely what this lesson exists to stop.

Why a strong shared credential is still broken.

Say the droplet's root password is 40 random characters, stored in a password manager, never guessed, never brute forced. It's cryptographically excellent. It's still a broken access control, for three specific, structural reasons, not vague ones:

It can't be revoked per person. If two people know it and one of them needs to lose access, they left the project, their laptop was stolen, you just don't trust them anymore, your only lever is to change the password for everyone, then redistribute the new one to everyone else. There is no scalpel here, only an axe. Compare that to a named account with its own key: revoke that one key, nobody else notices.

It can't answer "who." The auth log, the sudo log, the shell history on the box, all of it says root. If something breaks at 3 AM and you need to know whether it was your change or your cousin's, the logs are useless. Attribution isn't a nice to have for a post incident retro; it's the entire mechanism by which "what happened" gets reconstructed instead of guessed at.

It outlives offboarding. This is the quiet one. A named account tied to a person naturally prompts the question "should this still exist?" when that person leaves. A shared secret prompts nothing, nobody owns the reminder to rotate it, so it just persists, known by an ever growing and increasingly untracked set of people, for however long the system lives. This is exactly the "long lived credential" failure mode covers from the storage side; this lesson is naming why it's an identity failure, not just a storage hygiene one, the problem isn't where the secret sits, it's that no single person is tied to it.

SSO as the single front door.

Single sign on isn't primarily a convenience feature ("I don't need six passwords"). Its real job is making every downstream system defer identity decisions to one place. When someone's employment ends, disabling their SSO account is supposed to cut off everything at once, the VPN, the cloud console, the internal wiki, the deploy tool, because all of them check with the same identity provider instead of maintaining their own separate password.

The moment a system has its own local account outside SSO, a database with its own user table, a server with its own local admin account, an app with a separate login, it becomes a place where offboarding can silently fail to reach. That standalone local account is invisible to whoever runs the "deactivate this person everywhere" checklist, because there is no single checklist; there's SSO's reach, and then there's every exception to it. Every exception to SSO is a door that offboarding doesn't check.

MFA on top of SSO matters for a related but distinct reason: it raises the cost of impersonating an identity even if the password backing it leaks. Authentication proving who you are only holds up if the thing proving it can't trivially be handed to, guessed by, or phished away from someone else.

The workflow (copy this).

This is the droplet scale version of "identity before access", the same shape scales up when there's a team and an actual SSO provider, but the mechanics below are ones a single engineer can run today.

The line to actually go find in that log is the one with your username on the left of the colon, before. That's the difference between "root did something" and "a named person elevated to root to do something", same effective privilege, completely different accountability.

If there's a second person operating this box, they get their own adduser account and their own key. Not a shared key added to the same authorized keys file for two people, a genuinely separate account, so revocation and log attribution both stay per person.

Produce the artifact.

Build a one page identity inventory for your own droplet (or any box you run), a plain table, not a diagram, because the point here is enumeration, not flow:

For each row, the question that matters is the fourth column: can you point at exactly one person (or one clearly scoped automated process) responsible for this credential? Any row you can't answer that for is exactly the "strong shared credential" failure this lesson describes, just wearing a different account name. Delete or reassign anything that fails the test.

Pitfalls.
"It's just me, so a shared account is fine.", The tell: you're the only person today, but the account structure you build now is what a second person inherits later, usually under time pressure, usually by copying whatever's already there. Build the named account habit while it's cheap, on a box with one user, not later under a deadline with two.
Confusing "hard to guess" with "properly attributed.", The tell: reaching for a longer, more complex shared password as the fix when someone raises concerns about the root login. Complexity solves guessing attacks. It does nothing for revocation per person or attribution, those need a structural change (named accounts), not a stronger secret.
A service account that outlives its service., The tell: an authorized keys entry or a cloud service account key you can't confidently say what currently uses. Old deploy keys and forgotten CI credentials are exactly the "outlives offboarding" failure, just for automation instead of a person, nobody owns rotating something nobody remembers creating.
Treating SSO as done once it's turned on for the main login., The tell: a database, an admin panel, or a monitoring tool with its own separate username/password that isn't connected to the SSO provider. Every one of those is invisible to whatever process deactivates someone when they leave.
Verifying sudo attribution once, at setup, and never again., The tell: nobody has actually looked at since the day sshd config was hardened. Attribution you haven't confirmed recently is a claim, not a verified property of the system. (Making that log survive and get reviewed is, this lesson is about the log existing and saying a name; that one is about keeping it and reading it on a schedule.)

Common misconception.
"Our root password is really strong, so we're fine."

Strength of secret and quality of identity are unrelated properties. A 40 character random root password shared between three people is a worse access control than a simple SSH key on three separate named accounts, because the shared password fails at revocation and attribution no matter how strong it is, those are structural failures, not entropy failures.
"SSO means we don't have to think about this anymore."

SSO is only as complete as its reach. Any local account outside it, a database's own login table, a server's local admin, a SaaS tool's separate password, is a gap SSO can't see and offboarding can't reach through it. Turning SSO on is the start of the discipline, not the finish.
"Service accounts don't need the same rigor, nobody's going to phish a cron job."

Service accounts don't get phished, but their credentials get found, in a repo, in a config file, in an old CI log, far more often than a human's password does, because nobody treats them with the same "don't write this down anywhere" instinct. Scoping them narrowly and rotating them matters exactly as much as it does for a human account, for a different threat.

Check yourself.

Q1: What's the structural difference between authentication and authorization, and why does SSH's authorized keys file blur it?

Authentication proves who you are; authorization decides what you're allowed to do once you're known. authorized keys blurs the line because possessing the private key both gets you in and implicitly grants whatever that account can do, there's no separate authorization check layered on top of the authentication step.

Q2: Name the three specific failure modes of a shared credential, even a strong one.

It can't be revoked per person (revoking it locks out everyone). It can't answer "who" in a log (the log shows the shared account name, not an individual). It outlives offboarding (nobody owns the reminder to rotate it when someone leaves).

Q3: What's the actual job SSO does, beyond convenience?

It makes every downstream system defer identity decisions to a single provider, so that disabling one account (at offboarding, at compromise) cuts off access everywhere at once, as long as nothing has its own local account living outside that reach.

Q4: Human identity, service account, workload identity, what's the difference, and what goes wrong when they're collapsed?

Human identity is tied to a specific person; service account represents an app or automated process tied to a purpose; workload identity is the platform attesting to what a piece of infrastructure is, issuing short lived credentials with nothing static to leak. Collapsing them looks like a deploy script using a person's personal SSH key, or a person routinely logging in through a shared "service" account, either way, attribution breaks in exactly the way this lesson is about.

Q5: On your own droplet, what specifically proves sudo actions are attributable to a named person, not just "root"?

A line in (or the systemd journal for sshd) showing your username before in the sudo invocation, e.g. root being the elevated user is expected; the identity that matters is the name on the left of the colon.

Q6: Why is "our root password is really strong" a misconception, not a mitigation?

Because the vulnerability in a shared credential isn't guessability, it's the structural inability to revoke per person or attribute actions to an individual. A stronger password makes it harder to guess; it does nothing to fix either of those two properties.

Terms used.
Authentication, see./dictionary.md
Authorization, see./dictionary.md
SSO (single sign on), see./dictionary.md
MFA (multi factor authentication), see./dictionary.md
Service account, see./dictionary.md
Workload identity, see./dictionary.md
Attribution, see./dictionary.md
Offboarding, see./dictionary.md

Going deeper.
Previous: L02 red flags catalogued.md, the shared account and long lived credential red flags this lesson explains the identity theory behind.
Next: L04 the access layer.md, once identity is solid, the next question is what path a verified identity is allowed to take to reach production at all.
Where credentials backing an identity should physically live././secrets management/ index.md.
Where "what am I authorized to do once authenticated" is covered in depth././authorization/ index.md.
General web authentication mechanics (sessions, tokens, SSO protocols themselves)././web auth/ index.md.
How this same identity discipline extends to a mesh network's device identities././tailscale/ index.md.


Part 8. The Access Layer.

The Access Layer, One Seam to Harden.
Production doesn't have a thousand doors. It has one seam, the path a human takes to reach it, and that seam is the highest leverage thing you will ever secure.

Tier: Intermediate
Lesson handle:

TL;DR.
The "access layer" is the answer to one question: how does a human's keystroke get from their laptop to a production process? Everything else in this guide, identity, credentials, audit, rides on top of it.
The old answer was a bastion: one hardened box everyone SSHs through. It works, but it's a permanent tax, patching, key rotation, bolted on logging, HA nobody tested, paid forever.
The current answer is an identity aware access plane: a proxy that authenticates you per connection, issues a short lived credential, brokers the session, and records it, with no standing network path at all.
Real tools doing this today: Teleport, HashiCorp Boundary, AWS SSM Session Manager, Azure Bastion (Premium adds native recording), Cloudflare Access/WARP, Tailscale SSH.
You don't need all of them. You need exactly one seam, hardened once, that every privileged path funnels through, and nothing that goes around it.
The worked example in this lesson: close inbound port 22 on Ben's droplet entirely and reach it only through Tailscale or a Cloudflare tunnel.
The tell that you've done this right: if someone asks "how would I SSH into prod from a coffee shop laptop with no VPN," the honest answer is "you can't, and that's the point."

Intuition.

Think about how a bank vault actually works. The vault door itself is almost incidental, steel is steel, any welder can make it thick. What actually protects the money is the path to the door: one entrance, a mantrap, a camera that's always rolling, a log book, a guard who checks your badge against a list that gets updated the day you're fired. Nobody worries about someone tunneling in through the wall, because the walls aren't the interesting attack surface, the front path is, and it's the thing that's been engineered to death.

Now compare that to how most engineers, including one who runs his own droplet, actually reach production: an SSH key sits in, the security group allows port 22 from anywhere, and the "access control" is "you know the password, or your key is in authorized keys." There's no mantrap. There's no guard. There's a hole in the wall with your name loosely associated with it.

The access layer is the mantrap. It's the one seam between "person with a laptop" and "process running in production," and the entire discipline of this lesson is: stop thinking about protecting the vault, and start thinking about hardening the one door everyone has to walk through to get to it. Do that once, correctly, and you get years of leverage from it, every other control (identity, short lived creds, audit) attaches to that seam instead of being reinvented per system.

What's actually happening.

The bastion pattern, and why it's now considered legacy.

A classic bastion (jump host) is a single hardened server, usually with a public IP, that sits between the internet and a private network. You SSH into the bastion, then SSH again from the bastion into the actual target. It solved a real problem: instead of every production host having an open port to the world, only one host does.

But a bastion gives you a hop, not an identity. Everyone routes through the same box, often through the same handful of shared or per team keys. When something goes wrong, the audit trail says "traffic passed through the bastion at 03:14", not "Ben ran at 03:14." You've moved the exposed surface from many hosts to one host, but you haven't changed what the box knows about who did what.

And a bastion is not free to own. It's a permanent, ongoing tax:
Patching, it's an internet facing host running SSH; every CVE in is now your emergency.
Key rotation, someone leaves the team, and now you're auditing every key that might reach the bastion, plus every key the bastion's own users might have propagated onward.
Bolted on session logging, bastions don't record sessions natively. Ops teams wrap script, or a shell profile that tees to a log file, or a syslog forwarder someone configured once in 2019 that may or may not still be running.
Untested HA, the bastion becomes a single point of failure for all production access, and because it's "just a jump box," nobody load tested its failover the way they load tested the app.

None of this is imaginary risk. It's the literal, mundane, weekly cost of owning that box, and it buys you a hop, not an identity.

The paradigm shift: brokered, identity aware access.

The current model, sometimes called an identity aware proxy, sometimes a "zero trust access plane", inverts the bastion's logic. Instead of "reach a trusted network location, then you're in," it's "prove who you are at the moment of connection, get a bounded, short lived credential scoped to exactly this session, and have every keystroke attributable to you specifically."

Concretely, this means:
No standing network path. There is no open port 22 waiting for a connection. The proxy initiates an outbound tunnel from inside your network to the broker; nothing has to be reachable from the internet.
Per identity, not per host, authentication. You authenticate to the broker (often via your existing SSO), and the broker decides, per request, whether you, not "whoever holds this SSH key", can reach that target.
Short lived certificates instead of static keys. The broker issues a certificate valid for minutes to hours, signed by an internal CA the target hosts trust. No key to steal that still works next week.
Native session recording. Because the proxy is in the path of every connection, it can record terminal sessions and log commands without a bolted on wrapper script that someone has to remember exists.

This is the same shift covered from the credential angle in L05 and from the "who is this, really" angle in L03, this lesson is specifically about where the connection physically goes.

The tool landscape (name them accurately, pick one).

You do not need to evaluate all of these for a one person droplet. You need to recognize what each actually is so that at company scale you can pick the right one instead of cargo culting whichever tool a blog post mentioned.
Teleport, an identity based access proxy covering SSH, Kubernetes, databases, web apps, and RDP through one unified plane. Built on the BeyondCorp model: all traffic is routed through a proxy that authenticates and authorizes per connection. It issues short lived certificates instead of static keys, and gives you unified session recording and command level audit logs across every protocol it fronts, one place to look, not one log format per tool.
HashiCorp Boundary, an open source, identity based session broker. It's less of a single do everything platform and more of a composable piece: pair it with Vault, and Vault issues the ephemeral, dynamic credential (a database password, a cloud role) while Boundary brokers the session that uses it. The philosophy is principle of least privilege by default, with no persistent network exposure to the target.
AWS Systems Manager (SSM) Session Manager, agent based, passwordless access to EC2 instances with no open inbound ports required at all. It's tightly coupled to AWS IAM and CloudTrail, which is exactly its strength if you're all in on AWS and exactly its weakness if you're multi cloud or hybrid, it doesn't help you reach a droplet or an on prem box.
Azure Bastion, a PaaS jump host as a service: you reach RDP/SSH into Azure VMs without those VMs ever having a public IP. Worth naming honestly: the Premium SKU adds native session recording, written to a storage account. That's Microsoft's answer to "bolted on logging is a pain", build recording into the managed bastion as a service rather than eliminate the bastion concept. It's still fundamentally a hop, just one Azure operates and patches for you.
Cloudflare Access / WARP, clientless, reverse proxy zero trust access for web apps (Access), plus the WARP client for non HTTP protocols, SSH, RDP, VNC, databases, over TCP/UDP. cloudflared tunnels default to QUIC/HTTP3 now. This is the one most directly usable by a solo engineer with a droplet, and it's the one in the worked example below.
Tailscale SSH, a mesh VPN over WireGuard with a policy engine on top. Tailscale SSH (a paid tier feature) gives you identity based SSH with zero key management: no authorized keys file at all, ACLs on the tailnet decide who can reach what, and every device on the tailnet already has strong identity via the coordination server's auth. It's the lowest friction option for a small setup, and it's the other half of the worked example.

None of these eliminate the need to think, Teleport and Boundary are real operational commitments; Cloudflare Access and Tailscale SSH are close to "free lunch" at small scale. The point isn't "adopt Teleport." The point is: know what category you're choosing from, and choose deliberately instead of defaulting to an open port because it was already there.

Caption: same destination, but the bastion gives you a hop through shared trust; the access plane gives you a per identity, recorded, revocable session with no standing network path.

The workflow (copy this).

This is the sequence for moving one host, Ben's droplet, from "SSH open to the world" to "no inbound SSH port at all, reachable only through a brokered path." Two options are shown: Tailscale SSH (simplest) and a Cloudflare tunnel (works even for people who don't have Tailscale in the mix).

Option A, Tailscale SSH.

Option B, Cloudflare Tunnel.

The order matters in both options: prove the brokered path works before you remove the old one. Removing port 22 first, then debugging the tunnel while locked out, is how people end up filing a support ticket with their own cloud provider to regain access to their own box.

Produce the artifact.

Build the actual access diagram for your own systems, not Ben's droplet, yours (or Ben's, if you're following along verbatim). It should show every path a human currently takes to reach a production process, then the same diagram after this lesson's change.
List every current path: laptop becomes droplet (SSH, what port, what key), laptop becomes any cloud console (what auth), laptop becomes database (what connection string, from where).
For each path, mark it standing (always open) or brokered (requires an active session through a proxy).
Redraw the diagram with every standing path converted to brokered, and note next to each which tool from the landscape above is doing the brokering.
Keep this diagram, L10 asks you to turn it into a one page access policy, and this is the artifact that policy is written against.

Caption: one broker, three destinations, one place every session gets recorded, the shape you're aiming for.

Pitfalls.
Standing up a bastion and calling it done. A bastion with a shared key and no session recording is the exact anti pattern this lesson names, you've added a hop, not identity. The tell: if you can't say whose laptop initiated a specific bastion session without cross referencing a separate key inventory, you built a hop.
Removing the open port before the new path is proven. The tell: you're SSHing to your own droplet's IP from your phone's hotspot to check if it's really locked out, discover it is, and realize your only way back in is the DigitalOcean web console, which is itself an unaudited side door you forgot to close.
Treating the access broker as a network device instead of an identity device. If the "authentication" at your access plane is still just "is this device on the VPN," you've rebuilt the bastion with better branding. The tell: the broker's logs answer "which network segment" instead of "which named human."
Multiple undocumented ways in. A tunnel for normal work, plus a leftover open port "just in case," plus a cloud provider's web console that nobody remembered still has password auth enabled. The tell: you can't answer, off the top of your head, "how many ways total can someone reach this host", if you have to go check, that's the honest answer to whether you have an access layer or a pile of habits.
Picking a heavyweight tool (Teleport, Boundary) for a one person setup out of resume driven anxiety. The tell: you're spending more hours operating the access broker than you spend operating the thing it protects. At Ben's scale, Tailscale SSH or a Cloudflare tunnel is the correctly sized answer, see L10 for how this changes with team size.
Forgetting the tunnel/agent is itself privileged software. cloudflared and tailscaled run with meaningful permissions on the box; they need the same patching discipline you'd have given a bastion, just less of it, and concentrated in one well maintained binary instead of your whole OpenSSH stack facing the internet.

Common misconception.
"If I'm SSHing through a bastion, I'm not SSHing straight into prod, so I'm fine."

A bastion changes where the exposed port lives, not whether the connection carries an identity, expires, or gets recorded. If the bastion uses a shared key, has no session logging, and the SSH hop from bastion to target is still a static key in authorized keys, you've relocated the red flag from L02, not resolved it. The question was never "does traffic pass through an intermediate host", it's "can I attribute this exact session to one named person, was the credential that authorized it short lived, and was the session recorded." A bastion can be built to answer yes to all three. Most aren't. Don't credit yourself for the hop; credit yourself for the identity, the expiry, and the recording, same standard this lesson holds Teleport, Boundary, Cloudflare Access, and Tailscale SSH to.

Check yourself.
What's the structural difference between a bastion and an identity aware access proxy, not "one has a firewall and one doesn't," the actual mechanism?

A bastion authenticates you once, at the network boundary, and then trusts whatever comes from that IP/session for however long it lasts, the audit trail shows a location, not necessarily a person. An identity aware proxy authenticates and authorizes per connection, brokered against your actual identity (usually via SSO), and issues a short lived, scoped credential for that specific session, the audit trail shows who, not just where traffic passed through.
Name the four ongoing costs of running a classic bastion.

Patching (it's an internet facing SSH box), key rotation (revoking access means auditing every key that could reach it), bolted on session logging (recording isn't native, someone wired up a wrapper script), and untested high availability (it's a single point of failure for all prod access, and its failover was probably never load tested).
Why does Azure Bastion Premium's native session recording matter as a data point in this lesson?

Because it shows the industry's two honest answers to "bolted on logging is a pain": eliminate the bastion concept (Teleport, Boundary, Tailscale SSH, broker per identity, no standing hop) or build recording natively into the managed bastion as a service (Azure). Both are legitimate; what's not legitimate is a self managed bastion with logging duct taped on by a shell script someone wrote once.
Why must the new brokered path be proven working before the old standing path (e.g., open port 22) is removed?

Because the failure mode of doing it in the wrong order is total lockout with no way back in except an out of band console (cloud provider web console, IPMI, physical access) that is itself an unaudited side door, exactly the kind of undocumented access path this lesson is trying to eliminate, now reintroduced as your emergency recovery plan.
Is Teleport strictly "better" than Tailscale SSH? What determines the right choice?

No, they solve overlapping problems at different scales and different operational cost. Tailscale SSH is close to zero maintenance and fits a solo engineer or small team perfectly. Teleport is a fuller platform (SSH, Kubernetes, databases, web apps, RDP, unified recording) that earns its operational weight once you have enough surface area and enough people that a single unified audit plane matters more than minimal upkeep. The right choice is proportional to org size and surface area, the same theme L10 closes the guide on.
What does it mean that "network location trust" and "identity based trust" are different things, using the VPN as perimeter example?

A classic VPN answers one binary question, are you on the network or not, and then trusts everything from an in network IP the same way, regardless of who's actually typing. Identity based access asks who you are and what you're specifically allowed to touch, at the moment of the request, independent of which network segment you happen to be routing from. See L07 for why VPN as perimeter is now considered an outdated model on its own.

Terms used.
Bastion host / jump host becomes./dictionary.md
Identity aware proxy becomes./dictionary.md
Zero trust becomes./dictionary.md
SSH certificate authority becomes./dictionary.md
Session recording becomes./dictionary.md
BeyondCorp becomes./dictionary.md
Standing access becomes./dictionary.md

Going deeper.
L03, Identity Before Access, why every session the access layer brokers must resolve to a named human, not a shared credential.
L05, Short Lived Everything, the credential half of this lesson's mechanism: SSH CAs, dynamic secrets, and TTLs.
L07, Network Level Security You Should Be Conscious Of, why VPN as perimeter is obsolete and what defence in depth adds underneath the access layer.
L08, Audit, Attribution, and Proving It, what happens to the sessions this lesson's brokers record, and what a real access review looks like.
L10, Designing the Regime, how the tool choice in this lesson scales (or doesn't) from a solo droplet to a real org././tailscale/ index.md, deeper Tailscale mechanics beyond the SSH feature used here././networking/ index.md, the network fundamentals underneath tunnels, proxies, and closed ports././secrets management/ index.md, where the short lived certificates and dynamic credentials this lesson's brokers issue actually get stored and handled.


Part 9. Short Lived Everything.

Short Lived Everything.
The target answer to "who has standing access to production right now?" is nobody, access exists only for the minutes someone is actually using it, then it evaporates on its own.

Tier: Intermediate
Lesson handle: production access discipline/lessons/L05 short lived everything.md

TL;DR.
A static credential, an SSH key in authorized keys, an AWS access key in, a database password in an env var, is a secret that is true forever until someone remembers to make it false. That is the whole problem.
The fix is not "better secrets," it's ephemerality: credentials that expire on their own, on a timer, without anyone having to act.
SSH certificate authorities replace "distribute a public key to every server" with "sign a cert that's valid for an hour," so revocation is just "stop signing," not "log into every box and edit a file."
Cloud IAM has the same pattern: instead of a long lived access key sitting on a laptop, a human assumes a role for a session and the credentials that come back expire in under a day, often under an hour.
Databases follow suit: instead of one shared password everyone knows, a broker (Vault, IAM auth, a proxy) hands out a credential minted for this connection, gone in minutes.
Static long lived cloud keys are now treated as a compliance liability, not just a risk, auditors will ask you to name every one and justify why it isn't short lived.
authorized keys isn't wrong at 3 people. It silently becomes wrong somewhere between 15 and 20, because nobody can tell you the current, accurate list of who's in every file on every box.
This lesson is about the credential itself expiring, it's the sibling of L04 (the path a session takes) and L06 (whether the privilege is even active before someone asks for it).

Intuition.

Think about a hotel keycard versus a house key.

A house key is a static credential. You cut it once, it works forever, and the only way to revoke it is to change the lock, which means telling everyone who legitimately has a copy to come get a new one. If a key goes missing (an ex roommate, a dog walker who quit, a contractor from three years ago), your actual security posture depends entirely on your memory of who has copies. Nobody keeps that list. That's authorized keys on a growing team, and that's a static cloud access key sitting in a file.

A hotel keycard is a short lived credential. It's minted at checkin, valid until checkout, and encoded with exactly this room. If you lose it, the front desk cuts a new one and the old one instantly stops working, no locksmith, no re keying the door, no phone tree to every past guest. The card doesn't need to be trusted forever; it just needs to work for the next 47 hours. When those 47 hours are up, it's already garbage whether anyone deactivates it or not.

Short lived everything means treating every credential in your production path, SSH access, cloud role assumption, database logins, API tokens, like a keycard, not a house key. The security property you're buying isn't "a stronger key." It's "a key that turns itself back into nothing before anyone has to remember to revoke it."

What's actually happening.

Why static keys are the worst managed credential class.

An SSH public key in authorized keys, once placed, has no built in expiry, no built in usage record beyond what the OS logs separately, and no central place that lists every server it's been placed on. The same is true of an AWS access key ID/secret pair: once issued, it's valid until someone explicitly deletes it in the IAM console, and AWS itself won't nag you (though it will show "last used" if you go looking). Both are bearer credentials, whoever holds the bytes has the access, full stop, with no built in check for "is this still someone who should have it."

This is why long lived keys are described as "the most widely used and least managed credential in infrastructure." It isn't a controversial claim; it falls straight out of the mechanism. A credential with no expiry needs an external process, a human, a script, a policy, to ever go check whether it should still exist. Most orgs (and most solo engineers) don't have that process, so the actual state of "who currently has access" silently drifts away from the intended state of "who should have access" the moment the first person leaves, rotates laptops, or stops needing a permission they were granted for one task two years ago.

Why authorized keys stops scaling.

At 3 5 people, authorized keys works because you are the audit trail, you remember who has keys on which boxes, because you put them there yourself. The failure mode isn't a technology limit, it's a memory limit. Once you cross somewhere around 15 20 people (or, for a solo engineer, once you have contractors, a business partner, or CI systems needing access), a few things become true simultaneously:
Keys exist on multiple boxes, added at different times, by different people, and no single file lists them all.
Revoking someone means finding every box their key touches and editing every file, a task that's easy to get partially wrong.
There's no signal that ties "this connection happened" back to "this named person," beyond whatever the key's comment field says (which nothing enforces).

The SSH certificate authority model removes the distribution problem entirely. Instead of copying public keys around, you configure each server once to trust a CA:

From then on, a server doesn't need your key placed on it in advance, it just needs to trust certs signed by the CA. A user authenticates to the CA (via SSO, typically), the CA signs a short lived certificate, commonly valid for something in the range of 15 minutes to 8 hours, and that cert is what gets used to connect:

Revocation becomes "stop signing certs for this person" (at the CA, one place) instead of "find and edit every server." Offboarding becomes a non event: the cert that person was using expires on its own within the hour regardless of whether anyone remembers to do anything. This is the same mechanism as the hotel keycard, the credential is self limiting, so "did someone revoke it" stops being the load bearing question.

Why long lived cloud keys graduated from "risk" to "compliance liability".

An IAM user's static access key pair behaves exactly like an SSH key sitting in authorized keys: no expiry, portable, works from anywhere, and its existence outlives whatever task it was created for. The difference at cloud scale is blast radius, a leaked static AWS key can often reach billing, every resource in the account, and (if it has the right policy) the ability to create more long lived keys for itself.

The industry answer, and what auditors and security questionnaires now explicitly ask for, is session bound role assumption: instead of a static key, a human authenticates via SSO (AWS IAM Identity Center, Azure Entra) and assumes a role for a session. What comes back is a temporary credential set, access key, secret key, and session token, that expires on its own, typically well under 24 hours:

Nothing from that call is worth stealing next week, it's already expired. That's the entire point, and it's why "do you use long lived IAM access keys anywhere?" is now a direct line item on security questionnaires and audits: a "yes" isn't a yellow flag, it's a finding. The expected answer in 2026 is "we don't have any, and here's the CloudTrail alert that fires if one ever gets created."

Dynamic database credentials.

The same logic extends to databases, and it's the one most engineers skip because "it's just a password in an env var" feels harmless compared to cloud IAM. It isn't structurally different: a database password that never expires is a static bearer credential exactly like an SSH key, and if it's sitting in a file on a laptop, that laptop is now a single point of failure for the entire dataset.

The mechanism that fixes this is a credential broker sitting between the human and the database, HashiCorp Vault's database secrets engine is the reference implementation, but cloud native IAM database authentication (where supported) does the same job. Instead of a password that's true forever, the broker mints a database user on request, scoped to a short TTL:

Nobody has "the" production database password, because there isn't one, there's a broker that will hand out a fresh, disposable one to anyone who's allowed to ask, and the ask itself is logged. Token TTLs on API access follow an identical shape: a short lived bearer token instead of an API key that's valid until manually revoked.

The unifying pattern.

Every one of these, SSH certs, cloud session credentials, dynamic DB creds, short TTL tokens, is the same trade: give up the convenience of "grab it once, use it forever" in exchange for "the credential expiring is not a task anyone has to remember to do." Static credentials require a human (or a diligent process) to actively revoke them; short lived credentials require a human to actively renew them, and if nobody does, the default outcome is safe (nothing) instead of dangerous (still valid).

Caption: the whole argument for short lived credentials in one picture, static requires someone to remember; ephemeral requires nothing.

The workflow (copy this).

A concrete migration path, in the order to actually do it, each step leaves you in a working state, so you can stop after any of them and still be better off than before:
Inventory every long lived credential you currently hold. SSH keys with access to any server, cloud IAM access keys, database passwords, personal access tokens (GitHub, npm, etc.), API keys in files. Write it down, this list is the attack surface for this lesson.
For SSH: stand up a CA (or adopt one you already have access to).
Issue yourself a short lived cert instead of using a static key, and connect with it.
Once certs work, remove your static public key from authorized keys on that box. This is the step that actually changes your risk, until you delete the old key, the cert is additive, not a replacement.
For cloud: stop using IAM access keys for human login. Set up SSO based federation (IAM Identity Center, or Entra for Azure) and confirm you can into a session. Then delete the static access keys tied to your human identity, keep only what genuinely can't do role assumption (see the break glass exception in L06).
For any database you can reach directly: find or stand up a broker. Even a lightweight version, a script that creates a scoped Postgres role with an expiry and drops it after, beats a shared password that's typed into every teammate's.
Set a calendar reminder to re run the inventory in step 1 quarterly. Short lived everything isn't a one time migration; new static credentials get created by default unless you keep checking.

Produce the artifact.

Build a credential inventory + expiry audit for your own systems, a single markdown or spreadsheet table, one row per credential you currently hold that reaches something production shaped:

The point of the artifact isn't the table, it's that filling it out forces you to name every long lived credential you hold, which is usually more than you expect, and gives you a concrete "target TTL" column that turns "someday I should fix this" into a specific, trackable migration item per row.

Pitfalls.
Treating rotation as equivalent to expiry. Rotating a static key every 90 days is better than never, but it's still a credential that's valid for 90 days if nobody rotates it on schedule, which someone eventually won't. The tell: your "security control" is a recurring calendar reminder for a human, not a mechanism that fails safe on its own.
Building the CA/broker and then leaving the old static credential in place "just in case." The security benefit only lands when the static path is actually deleted. The tell: you can still ssh in with the old key, or the old IAM access key still shows up in the console.
Setting TTLs so long they're static in practice. A cert valid for 90 days is not meaningfully different from a static key for most purposes. The tell: nobody has ever had to re request a credential mid task because it expired, if it's never inconvenient, it's not actually short.
Forgetting service accounts and CI systems. A CI pipeline with a hardcoded, never rotated deploy key is exactly the same liability as a human's static key, and it's easy to exempt "because it's automation", automation is exactly where a leaked credential sits quietly the longest, since nobody's watching it fail to work.
Standing up the broker but keeping the shared password around as a "fallback." A fallback that's a static shared secret is the single point of failure the whole exercise was meant to remove. The tell: there's a password in a shared document "in case Vault is down."
Confusing short lived with anonymous. A short lived cert or session credential still needs to be tied to a named identity at issuance time, ephemerality doesn't replace attribution, it just bounds how long the attributed access lasts. See L03 for the identity half of this.

Common misconception.
"Short lived credentials are only a big company problem, on my own droplet, I'm the only one with the key, so there's nothing to revoke."

The count of people isn't the risk this defends against, the risk is that the credential itself is a standing liability regardless of headcount. If your laptop is compromised, or the key file leaks in a backup, or you lose the laptop, a static key on your droplet is valid forever until you manually go delete it from authorized keys, and "manually go delete it" depends on you noticing and remembering, under stress, during an incident. A short lived cert that would've expired in 8 hours anyway shrinks that whole failure mode to "worst case, it's good until this afternoon" without you having to do anything in the moment. Scale doesn't create the need for expiry; scale just makes the absence of expiry more likely to go unnoticed.
"Rotating my AWS keys every quarter is basically the same as short lived credentials."

Rotation and expiry solve different failure modes. Rotation limits how long a leaked static key stays useful if you're diligent about rotating on schedule, but between rotations, it's exactly as static and exactly as unrevoked by default as a key that never rotates. Expiry means the credential is useless on its own after a bounded window whether or not anyone does anything. A rotated quarterly key that leaks on day one is live for up to three months; a session credential that leaks is live for the remainder of its TTL, typically under a day.

Check yourself.

Why does a bearer credential with no expiry require an external process to ever get revoked, while a short lived one doesn't?
Because a static credential's validity has no built in check against "should this still work", it stays valid purely by existing, so removing it requires someone to actively act. A short lived credential's validity is time boxed at issuance, so it becomes invalid by default; no human action is required for the safe outcome to occur.

What specifically breaks about authorized keys once a team crosses roughly 15 20 people, given that the file itself works exactly the same at any size?
The file mechanism doesn't change, what breaks is the human ability to maintain an accurate mental model of who has keys on which boxes. Keys accumulate across multiple servers added at different times by different people, with no single source of truth, so revoking someone correctly requires finding and editing every file they might be in, and nobody can confidently say they got them all.

Why is an SSH CA's revocation model ("stop signing new certs") strictly simpler than the authorized keys model ("go edit every server")?
Because trust in the CA model lives in one place, the CA's signing decision, rather than being distributed as copies across every server. Revoking access means the CA declines to issue new certificates to that identity; existing certs already out in the world simply expire on their own shortly after, with no need to touch any server individually.

Why did long lived cloud IAM access keys move from "a risk to manage" to "a compliance liability" specifically?
Because the mechanism is identical to any other static bearer credential, no expiry, no built in usage check, but the blast radius is an entire cloud account rather than one server, and auditors/security questionnaires can directly and cheaply test for the presence of one ("do you have any IAM users with active access keys?"). A yes answer is now treated as a finding to remediate, not a risk to accept.

What does a database credential broker (like Vault's database secrets engine) actually change about the database itself, not just about who holds the password?
It changes the database from having one long lived shared credential everyone uses into having credentials minted per request, scoped to a role, with a lease that expires, the broker actually creates and later drops the underlying database user, so "the password" isn't a fixed secret anyone can leak in a way that stays useful past the lease window.

Why is setting a very long TTL (say, 90 days) on a "short lived" certificate functionally similar to using a static key?
The security property short lived credentials buy is that the safe outcome (expiry) happens without human action within a window short enough to matter for real threats. A 90 day TTL is long enough that, for most practical incident timelines, the credential behaves exactly like a static one that simply hasn't been revoked yet, the mechanism is technically ephemeral, but the practical exposure window is indistinguishable from static.

Terms used.
SSH certificate authority, see./dictionary.md
authorized keys, see./dictionary.md
role assumption, see./dictionary.md
TTL (time to live), see./dictionary.md
credential broker, see./dictionary.md
bearer credential, see./dictionary.md
dynamic secrets, see./dictionary.md

Going deeper.
L04 the access layer.md, the session path a short lived credential travels through; this lesson is about the credential itself, that one is about the route.
L06 jit and break glass.md, the next rung: making the privilege itself inactive by default, not just the credential short lived.
L03 identity before access.md, why every short lived credential still has to trace back to a named human at issuance././secrets management/ index.md, where and how secrets are stored at rest; this lesson assumes storage is solved and focuses on lifespan instead././pki certificate management/ index.md, the general certificate lifecycle mechanics underlying the SSH CA pattern here././aws/ index.md and././azure/ index.md, cloud specific IAM/Entra mechanics for session bound role assumption.


Part 10. Jit And Break Glass.

Just in Time and Break Glass.
Privileged access should default to off, turn on for a reason and a bounded window, and turn itself back off without you having to remember.

Tier: Intermediate
Lesson handle: production access discipline/lessons/L06 jit and break glass.md

TL;DR.
Eligible is not active. JIT access means a human can request the elevated role, not that they hold it. Holding it standing is the thing L05 already told you to kill.
Activation costs something small on purpose: MFA, a written reason, sometimes an approver, cheap enough to not block real work, expensive enough that nobody activates out of habit.
Elevation always expires. Nobody "turns it back off" manually, the system does, on a clock set before the access was granted.
Break glass is a different animal from JIT. JIT is for planned, moderate frequency privileged work. Break glass is for "the normal path is itself broken", it must not depend on the thing that might be down.
AWS gives you this via IAM Identity Center; Azure gives you this via Entra PIM (Activate becomes MFA becomes justify becomes optional approval), but PIM needs an Entra ID P2 license, which is a real reason some orgs never adopt it.
At Ben's scale, the whole regime collapses to: one normal identity for daily work, one separately credentialed elevated path, and a push notification the instant that path is touched.

Intuition.

Think about the fire alarm pull station versus the master key ring a building manager wears on their belt.

The manager's key ring is JIT in spirit even though nobody calls it that: they don't hand every tenant a copy of every key. Instead, a tenant who needs the boiler room today calls down, states why, and the manager walks over and unlocks it for the afternoon. Tomorrow the door is locked again, no key changed hands. If someone else needs it Thursday, same conversation, same trail, you always know who was in the boiler room and why.

The fire alarm pull station is break glass. It doesn't route through the building manager's key ring at all, because the emergency it exists for might be exactly the situation where the manager's office is the one filling with smoke. It has its own glass, its own mechanism, no dependency on the normal chain of custody. And the moment somebody pulls it, everyone in the building knows, immediately, loudly. There is no quiet use of a fire alarm. That's the whole design.

The mistake engineers make is treating these as the same problem with different frequency dials. They're not. JIT is "let me borrow the master key for a legitimate, plannable reason, through the normal channel, briefly." Break glass is "the normal channel is compromised or unavailable, and I need a path that never went through it in the first place." Building break glass on top of your SSO is building a fire alarm that only works when the power is on.

What's actually happening.

JIT: eligible, not standing.

In a standing access world, a human has a role (say, ) attached to their identity indefinitely. In a JIT world, that same human is eligible for, the assignment exists in the access system as a possibility, not as an active grant. To actually exercise the privilege, they go through an activation step:
Request activation of the eligible role.
Re authenticate, usually a fresh MFA challenge, not just "already logged in."
Supply a written justification (a ticket number, an incident link, a one line reason).
Optionally, wait for an approver, a second human who reviews the request and approves or denies it, sometimes with a required response SLA.
Receive the role, time boxed, the grant carries an expiry, typically minutes to a handful of hours, not days.
When the window closes, the grant is gone. No one has to remember to revoke it, because it was never granted as a permanent thing.

The load bearing property is step 6. A JIT system that requires someone to remember to de provision afterward isn't JIT, it's just "asking nicely before you skip the automatic expiry," which degrades to standing access the first time someone forgets, gets pulled into an incident, or goes on vacation with the grant still live.

AWS IAM Identity Center is where this lives in AWS accounts. Instead of long lived IAM users with attached admin policies, humans federate in through SSO and are assigned permission sets, bundles of IAM policy that get attached to a session, not to an identity, when they assume a role. Some organizations layer a request/approval workflow on top (through partner tooling or Identity Center's own access request flows) so that even the elevated permission sets aren't just "click and you're in", there's a request, a reason, and often a reviewer, before the temporary session credentials are issued. The 2026 guidance is blunt about the alternative: stop creating IAM users for humans at all; if you're still doing that, every one of those users is a standing credential that JIT was supposed to make unnecessary.

Entra Privileged Identity Management (PIM) is Microsoft's version, and it's the cleanest illustration of the pattern because the UI makes every step visible:
A user opens My Roles becomes Eligible assignments and finds a role they're eligible for but not currently holding (say, or a scoped role like on one resource group).
They click Activate.
They complete an MFA challenge, even if they're already signed in for the day, activation forces a fresh proof of "this is really you, right now."
They type a justification, free text, tied permanently to this specific activation event in the audit log.
If the role requires it, the request goes to an approver, who sees the justification and approves or denies.
Once approved (or immediately, if no approval is configured), the role is live, commonly within 30 60 seconds of activation, for a bounded duration set by policy (often measured in hours, not days).
When the duration expires, the role deactivates automatically. No one has to remember.

PIM for Groups extends the same idea one level up: instead of making a role eligible not active, you make membership in a group eligible not active, and the group itself carries the permissions. Useful when access is modeled as "member of the on call database admins group" rather than a raw role assignment.

The real adoption blocker worth naming honestly: PIM requires Entra ID P2 licensing. That's a genuine cost and licensing tier decision, not a technicality, it's the reason some organizations that would otherwise want this pattern don't have it turned on, and it's worth knowing that before you promise a client or employer "we'll just turn on PIM."

The JIT activation flow: nothing is standing, everything is timed, and the justification is attached before access is granted, not requested afterward as an excuse.

Break glass: independently credentialed, loudly alarmed.

Break glass access exists for exactly one scenario: the normal access path, the one you just spent five lessons building, is itself down, wrong, or the thing under investigation. If your SSO provider is having an outage, or someone suspects the identity provider itself has been compromised, "log in through SSO to request emergency access to fix SSO" is circular and useless.

So a break glass account has to violate several of the rules you'd otherwise enforce everywhere else, on purpose, because it exists to survive the failure of those rules:
No SSO linkage. It authenticates independently, its own credential, not "sign in with the company identity provider." If it required SSO, an SSO outage would also break your only path to fix an SSO outage.
No workloads or automation attached to it. Nothing runs as this account day to day. If something depended on it, that dependency would be running on a credential nobody is supposed to touch, defeating the "unused except in emergencies" property that makes any use of it meaningful.
Minimal, deliberately narrow permissions, scoped to what emergency recovery actually requires, not a blanket keys to everything grant, even though the instinct is to make break glass maximally powerful "just in case." AWS's own guidance on this: acceptable uses for non federated IAM users are break glass, tools that structurally require static keys, and workloads that genuinely can't assume a role, nothing else.
Alerting is not optional and not quiet. The moment a break glass credential authenticates or a break glass role is assumed, that event should fire an alert immediately, CloudTrail to EventBridge to notification, a paging integration, whatever the stack supports. There is no legitimate scenario where break glass gets used and nobody finds out until the next access review. If your break glass account can be used silently, it isn't break glass, it's a backdoor with a nicer name.
Reviewed after, every time. Every activation gets a retrospective: why was it needed, was there a gap in the normal JIT path that forced this, should that gap be closed. Break glass usage is itself a signal that something upstream, an approver was unreachable, a JIT window was too short, an on call engineer didn't have an eligible assignment they should have had, needs fixing.

The credential itself is usually stored somewhere physically or procedurally separate from daily tooling: a sealed secret in a safe, a secrets manager entry with restricted access and its own audit trail, a hardware token kept by a small number of people. (Where and how you store that secret is the domain of, this lesson is about the policy around when and how it gets used and alarmed, not the storage mechanics.)

Two separate roads to the same destination, one routine and revocable, one deliberately independent of everything that might be the reason it's needed.

Why these are two different mechanisms, not one dial.

It's tempting to think break glass is just "JIT but faster, for emergencies." It isn't, because JIT's entire design assumes the identity provider and approval chain are healthy. Break glass's entire design assumes they might not be. Building break glass as "a role you can activate really fast in PIM" means your emergency access still dies the moment Entra ID has a bad day, which is a plausible day for you to need emergency access in the first place.

The workflow (copy this).

This is the shape of a JIT request end to end, using Entra PIM as the concrete example (AWS Identity Center's request/approval flow, where an org has one configured, follows the same shape with different verbs):
Confirm eligibility exists before you need it. Check. If the role you'll need during an incident isn't listed as eligible for you today, that's a gap to close now, not during the incident.
At the moment of need, activate, don't pre activate "just in case." Open the eligible assignment, click Activate.
Write the justification like it will be read by someone who wasn't there. Not "fixing bug," but "INC 4821: restoring truncated orders table from replica per runbook §3, approved by name in incident 4821."
Set (or accept) the shortest duration that covers the actual task, not the maximum the policy allows.
If approval is required, ping the approver directly, don't just submit and wait silently; PIM approval requests can sit unseen in an inbox.
Do the work. Assume the session is recorded (see ) and act accordingly, narrate what you're doing in the incident channel as you go.
Let it expire. Don't manually deactivate early out of a sense of tidiness and don't extend it past the task, if you need more time, that's a second, justified activation, not a stretched first one.
For break glass specifically, add a step zero and a step nine that don't exist in the JIT flow:
Step zero: confirm the normal path is actually unavailable or actively under investigation, break glass is not a faster JIT, it's the path of last resort.
Step nine: within one business day, file the mandatory post use review, what broke, why break glass was necessary, what upstream fix would have made it unnecessary.

Produce the artifact.

Build a break glass runbook card for your own systems, one page, so that at 3 a.m. nobody is improvising the emergency procedure while also trying to remember what the emergency procedure is. At Ben's scale (droplet + Cloudflare + Tailscale, no formal IdP), the artifact looks like this:

For the JIT half of the artifact, since Ben doesn't run Entra or AWS Identity Center on his own droplet, the small scale equivalent is a second, separately credentialed elevated identity he stands up deliberately:
Normal day to day identity: his regular Tailscale/SSH identity, scoped to what daily work needs (no root, no prod DB).
A second identity, a distinct SSH key or Tailscale ACL tag, that carries elevated scope (root, or DB write access) and is not the one he's logged in as by default.
Switching to it is a deliberate, logged action (, a distinct, or a Tailscale ACL rule scoped to a tag he has to explicitly request device access for), and that switch is wired to fire a push notification (ntfy.sh, per his existing droplet setup) the moment it's used.

That's JIT and break glass shrunk to one person scale: not a PIM workflow with approvers, but the same underlying shape, elevated access is a separate, deliberate, alarmed act, not the identity he's logged in as all day.

Pitfalls.
Pre activating "just in case" before an on call shift. Defeats the entire point, you've recreated standing access with extra steps. Tell: activation timestamps that always start at the beginning of a shift rather than at the moment of an actual task.
Justification text that's a rubber stamp. "fixing stuff," "prod issue," copy pasted every time. Tell: grep the audit log's justification field, if every entry is nearly identical, nobody's actually writing a reason, they're satisfying a form field.
Approvers who auto approve without reading. An approval step that takes under two seconds every time isn't a control, it's theater. Tell: approval latency in the logs is suspiciously and uniformly fast, or the same approver approves their own team's requests instantly at all hours.
Break glass credentials that quietly depend on the normal path. E.g., the break glass account's MFA is tied to a device managed through the same SSO/MDM that might be down. Tell: trace every dependency of the break glass credential back, if any hop touches the normal identity system, it isn't independent.
Silent break glass use. No alert fires, or the alert exists but goes to a channel nobody watches. Tell: ask "who would know within five minutes if this were used right now", if the honest answer is "no one," the alert isn't wired, it's aspirational.
Skipping the post use review because the emergency got resolved. The access worked, everyone moves on, the gap that forced break glass in the first place never gets fixed. Tell: the same break glass credential gets used more than once for structurally the same reason.
Treating JIT duration as "however long the policy allows" by default. Requesting the maximum window out of convenience rather than estimating the task. Tell: activation durations cluster at the policy ceiling rather than varying with task size.
Licensing gets treated as a technicality and PIM never actually gets turned on. The org talks about JIT in design docs but every admin still holds standing roles because nobody budgeted for P2. Tell: ask to see the eligible assignments list, if it's empty or nobody uses it, the policy exists on paper only.

Common misconception.
"We have MFA and SSO, so we basically already have JIT."

MFA and SSO answer "is this really you." JIT answers a completely different question: "should you be holding this privilege right now, for this reason, for this long." A person can pass MFA every single day while holding a standing admin role continuously for years, that's strong authentication wrapped around zero time boxing. JIT isn't a stronger login; it's the elimination of standing privilege between logins.
"Break glass is just JIT with a shorter approval SLA."

If it goes through the same approval chain, the same identity provider, and the same audit pipeline as everyday JIT, it isn't break glass, it's JIT with an impatient requester. Break glass earns its name by being independently reachable when that entire chain is unavailable.

Check yourself.
A engineer holds the role in AWS IAM Identity Center every day, all day, because they're frequently on call. Is this JIT?

No. JIT means the role is eligible, activated per instance with a bounded window. Holding it continuously "because they're often on call" is standing access wearing a JIT tool, the tool being present doesn't make the practice JIT if it's never deactivated between uses.
Why must a break glass credential not depend on SSO, even though SSO is your normal, stronger authentication path?

Because break glass exists specifically for the scenario where the normal path, which can include the SSO/identity provider itself, is down or under suspicion. A break glass path that routes through SSO would be unusable in exactly the situation it's designed for.
What's the real cost of Entra PIM that can block adoption even when the design is agreed on?

PIM requires Entra ID P2 licensing. An organization can want the JIT pattern and still not have it turned on because of that licensing tier, worth checking before promising it as a quick fix.
An approver reviews and approves every PIM activation request within two seconds, at any hour, without exception. Is the approval step working as intended?

Almost certainly not. A meaningful approval step should show variance, some requests get questioned, delayed, or denied. Uniformly instant approval suggests the approver isn't actually evaluating the justification, just clearing a queue.
Why does break glass usage require a mandatory post use review even when the emergency was resolved successfully?

Because break glass being needed at all is a symptom that the normal JIT/standing access path had a gap, an approver unreachable, a role nobody had eligible, a system down. Reviewing after closes that gap; skipping the review means the same emergency recurs with the same workaround, which erodes the "break glass is rare and alarming" property that makes it meaningful.
At Ben's one person scale, what's the practical stand in for "eligible role" and "approver"?

A separately credentialed elevated identity (distinct SSH key or Tailscale ACL tag) that isn't his default logged in identity, switched to deliberately and rarely, with a push notification firing the moment it's used, no approver needed at that scale, but the alerting still has to be real, not aspirational.

Terms used.
Just in time (JIT) access, see./dictionary.md
Break glass access, see./dictionary.md
Eligible assignment, see./dictionary.md
Privileged Identity Management (PIM), see./dictionary.md
Standing access, see./dictionary.md
Permission set, see./dictionary.md

Going deeper.
Previous: L05 short lived everything.md, the ephemeral credential foundation JIT builds on top of.
Next: L07 network level defence.md, once access is time boxed and alarmed, the network path itself still needs hardening.
L08 audit attribution proof.md, every JIT activation and break glass use is only as good as the record it leaves behind.
L04 the access layer.md, the brokered, identity aware proxy that JIT activation typically rides on top of.
Related guides./secrets management/ index.md for where a break glass credential actually lives././incident response/ index.md for how a break glass alert plugs into on call paging././aws/ index.md and././azure/ index.md for the cloud specific identity mechanics referenced here.


Part 11. Network Level Defence.

Network Level Security You Should Be Conscious Of.
The access layer decides who can knock on the door. Network level defence decides how many doors exist, and what's behind each one when a stolen key opens it.

Tier: Advanced
Lesson handle: L07 network level defence

TL;DR.
The database should never be reachable from the public internet, full stop, not "protected by a strong password," not reachable at all, from anywhere except the specific hosts that need it.
Segmentation is what turns "one leaked credential" into "one leaked credential to one narrow thing" instead of "one leaked credential to everything."
Defence in depth is a property of the whole system, not a single control, it's the reason a compromised host isn't a compromised company.
Egress control (what a host can call out to) matters as much as ingress, most real breaches move data out, not just credentials in.
This is the layer everyone quietly agrees is "beyond scope for now", right up until an incident, when the first question from someone senior is "was the DB routable from the internet, and what could that box reach?"
VPN as perimeter ("connect to the VPN, then you're trusted") is obsolete as a security model, though a lot of "zero trust" rollouts secretly still have one.
None of this requires an enterprise platform team. A pg hba.conf line, a ufw rule, and a private network toggle on your droplet get you real segmentation today.

Intuition.

Picture two buildings that both got broken into.

Building one is an open plan office: one door, no interior walls, and every desk drawer unlocked. Once the intruder is inside, they have the whole building, filing cabinets, server closet, the CEO's laptop, all of it, instantly, with zero additional effort.

Building two is a bank branch: the public lobby is one room. Behind it is a locked door to the back office. Behind that is a vault with its own separate lock, on its own separate alarm circuit, that doesn't share a key with anything else in the building. Getting into the lobby buys the intruder. the lobby. Every additional room costs additional, unrelated effort, and every door they open sets off its own alarm.

Access layer discipline (L01, L06) is about who gets handed a key to the front door, and for how long. Network level defence is about how many doors are behind the front door, and whether the vault has its own lock. You can have flawless identity and JIT access at the front door and still be building one inside, if every host on your network can freely reach every other host and every database is listening on.

The uncomfortable truth this lesson exists to fix: most engineers, Ben included, by his own instinct as someone who owns his boxes, design for "can I reach it when I need to," not "can anything else reach it that shouldn't." Those are different design questions, and only one of them gets asked by default.

What's actually happening.

The three questions defence in depth answers.

Every network level control on this page is really answering one of three questions:
Who can start a connection to this thing at all? (segmentation / ingress control)
Where does this thing sit, such that "who" even includes the public internet by default? (private vs. public networking)
If this thing is compromised, what can it reach next? (egress control / blast radius)

Question 3 is the one nobody asks until the incident. A compromised web server that can freely call out to your database, your internal admin API, and the wider internet is a launchpad. A compromised web server that can only reach the one database it's supposed to talk to, on one port, and can't make arbitrary outbound connections, is a dead end for the attacker, expensive, containable, boring. Boring is the goal.

Segmentation: not one network, several.

A flat network, every service able to reach every other service, is the default state of "spin up a few servers and connect them." Segmentation means deliberately breaking that default:
Public tier: things the internet is allowed to touch directly (a load balancer, a reverse proxy, maybe a web server on 80/443).
Private/application tier: your app servers, workers, internal APIs. Reachable from the public tier and from each other as needed, not reachable directly from the internet.
Data tier: the database, caches, message queues, secrets stores. Reachable only from the specific application tier hosts that legitimately need it. Never from the public tier directly, never from the internet.

The rule of thumb the source teaching is circling: the database should not be reachable from the internet at all. Not "protected by a password that's hard to guess", not reachable. If a port isn't open to a network path, there's no password to guess, no CVE to exploit, no connection to attempt. This is the cheapest, highest leverage control on this entire page, and it's binary: either the data tier has a public IP with an open port, or it doesn't.

At company scale this is VPCs (AWS), VNets (Azure), or equivalent, subnets with route tables and security groups/NSGs that encode exactly this tiering. At Ben's scale, this is a private network between his droplet and anything else that needs to talk to it, with ufw or the cloud firewall closing every port that doesn't have a named, current reason to be open.

Private networking: the data tier shouldn't have a public IP problem to begin with.

Segmentation via firewall rules is good. Segmentation via "this host doesn't have a routable public address for that service at all" is better, because it removes an entire class of misconfiguration risk (a firewall rule that gets accidentally loosened, a security group edited in a hurry during an incident and never tightened back).

Concretely: bind the database to localhost or to a private network interface only, never to on the public interface. DigitalOcean, AWS, and Azure all offer a private networking layer (VPC/VNet, or DO's private network) specifically so that a database can have an address other machines on the same private network can reach, without ever holding a publicly routable address at all. If it has no public address, there's no port to scan from the internet, no matter what the firewall rules say.

Egress control: the forgotten half.

Ingress rules get attention because "can someone get in" is the intuitive fear. Egress rules, "what can this host call out to", get skipped because it doesn't feel like an attack surface. It is one. A web server compromised via an application vulnerability doesn't need an open inbound port to do damage; it needs to be able to reach the database (to exfiltrate data), reach the internet (to exfiltrate data to an attacker controlled endpoint), or reach other internal services (to move laterally). Restricting egress, allowing outbound connections only to the specific hosts/ports a service actually needs, and denying everything else by default, means a compromised host can't freely become a data exfiltration or lateral movement platform even if the initial compromise succeeds.

This is genuinely the layer most likely to be "beyond scope" for a small team, and honestly, tight egress control at true internet scale (arbitrary destination allow listing, DNS level egress filtering) probably is more than a solo engineer needs today. But being conscious of it, knowing your droplet can currently reach anything on the internet from any process, and knowing that's a choice rather than a law of nature, is the actual ask of this lesson. You don't have to build the full control. You have to stop being surprised it exists.

Why VPN as perimeter is obsolete.

The classic model: connect to the corporate VPN, and once connected, the network trusts you, you can reach internal services the way an employee sitting in the office could. The security decision is made once, at connection time, based on network location: "you're inside the tunnel, therefore you're inside the trust boundary."

This fails for reasons that are now well understood rather than theoretical:
A stolen VPN credential is a stolen trust boundary. Phishing or credential stuffing the VPN gets an attacker the same network position a legitimate employee has, full lateral reach, no further checks.
It's a location decision, not an identity or posture decision. It doesn't ask who you are beyond the login, or whether your device is patched, or what you're actually trying to reach, it asks "are you inside the tunnel," and stops there.
Once inside, movement is often unrestricted. A flat internal network behind a VPN means the same "one door, no interior walls" problem, an attacker who gets the tunnel gets the building.

The replacement model, the one L04's identity aware proxies (Teleport, Cloudflare Access, Tailscale, BeyondCorp style zero trust) implement, makes the trust decision per request, based on identity, device posture, and the specific resource being reached, not "which network segment is this packet coming from." There's no broad tunnel to compromise because there's no broad tunnel.

The honest caveat, because false certainty is worse than a gap: a lot of real world "zero trust" rollouts still smuggle in network trust zone thinking. A device that authenticates once and then gets a long lived session with broad reach across "trusted" internal ranges has recreated the VPN model with a fresh name on it. "Zero trust" is sometimes genuine per request, per resource brokering, and sometimes it's incremental hardening wearing a marketing label. Worth checking which one you actually have, including on your own setup: does your Tailscale ACL grant broad subnet level reach, or does it name specific hosts and ports? The label doesn't answer the question; the ACL does.

Why this is the layer that surfaces at 3am.

This is the honest framing worth sitting with: application security, access layer discipline, and secrets management all get attention because they show up in code review, in onboarding docs, in the tools people use daily. Network level segmentation shows up in a Terraform file or a cloud console someone configured once, possibly years ago, and then nobody touches again because it isn't broken.

Until an incident. The night something is compromised, the questions from whoever's running the incident are blunt and specific: Was the database routable from the internet? What could the compromised host reach, internally, and out to the internet? Is this contained to one box, or could it have moved? If nobody can answer those quickly, the incident takes longer, the blast radius estimate is a guess, and "we don't actually know what that host could reach" becomes the finding that lands in the post mortem. This is expected knowledge precisely because it's invisible until the one night it isn't.

Each tier is a door behind a door: the internet reaches only the load balancer, the data tier has no public address at all, and even a compromised app server has no free path back out to the internet.

The workflow (copy this).

This is the concrete, repeatable version of "harden the network path," scaled to what one engineer can actually execute against a droplet, a managed database, or a cloud VPC.
Inventory every listening port on every host.

Anything listening on (all interfaces) that isn't your reverse proxy on 80/443 is a candidate to fix.
Prove what's reachable from the outside, don't trust the config, test the network.

or a timeout is what you want. succeeded means that port is reachable from wherever you ran this, if that's the internet, stop and fix it before doing anything else.
Bind the database to a private interface or localhost, not the public one. For Postgres, postgresql.conf:

And restrict who can even attempt auth once connected, in pg hba.conf:

No entry for. If it's not in the file, it can't authenticate, full stop.
Close the port at the firewall too, defence in depth means this isn't either/or.

A binding fix and a firewall rule doing the same job isn't redundant, it's two independent things that both have to fail before the port is actually reachable.
If using a managed database (RDS, Cloud SQL, DO Managed Databases), turn off public access explicitly and use its private networking / VPC peering option instead of a public endpoint + IP allow list. An IP allow list on a public endpoint is still a public endpoint, it's a smaller door, not a private one.
Re run step 2 from the outside to confirm the fix actually took. Don't declare victory on the config change alone, prove the network state, not the intent.
Check egress, at least once, consciously. From the app server:

If that succeeds and you didn't expect your app server to need arbitrary outbound internet access, that's a live finding, not a null result. You don't have to fix it today, you have to know it's true.

Produce the artifact.

Build a one page network segmentation diagram for your own stack (droplet, tunnels, and any managed services) that a security reviewer, or you, at 3am during an incident, could read in under a minute. It needs three things the mermaid diagram above models: tiers, what's allowed to cross each boundary, and what's explicitly blocked. For each host/service in your stack, write down:
Public or private address? (if public, why does it need to be)
What can reach it, from where, on what port?
What can it reach outbound, and is that intentional or just "whatever wasn't blocked"?

Then run the reachability test in step 2 above against every "private" thing on that diagram and paste the actual command output next to each one. A diagram that says "private" and a nc result that says succeeded is a diagram that's wrong, and you want to find that out on a quiet afternoon, not during an incident.

Pitfalls.
"It's got a strong password, so it's fine to be public." The tell: describing exposure in terms of authentication strength instead of reachability. A strong password stops a guessing attack; it does nothing about a vulnerability in the database software itself, a misconfigured auth method, or a leaked credential from an unrelated breach. Reachability is the first control, not the last resort.
IP allow listing mistaken for private networking. The tell: a database with a public endpoint and a firewall rule listing "trusted" IPs. Office IPs and home IPs change, get spoofed less often than people assume is guaranteed, and the endpoint is still, technically, on the public internet. This is a smaller door, not a locked one.
Segmenting the network but leaving egress wide open. The tell: every ingress rule has been reasoned about, but every host can still reach anywhere outbound with no comment about why. This is the half of defence in depth that gets skipped because it doesn't feel like "letting someone in", but exfiltration and lateral movement both use egress paths, not ingress ones.
One firewall rule as the only control. The tell: "the security group blocks it, we're good." A single misconfigured rule, one edited in a hurry during an incident change, and the sole control is gone. Defence in depth means the binding, the firewall, and the network topology all have to fail together, not just one of the three.
Treating "beyond scope for now" as "handled." The tell: nobody can answer "was the DB routable" without going and checking. Being conscious of the gap and explicitly deferring it is fine; assuming it's fine because nobody's raised it is not the same thing, and the difference only becomes visible during an incident.
Confusing "zero trust" branding with an actual per request trust model. The tell: a device authenticates once and then has broad reach across an internal IP range for the rest of the session. That's VPN as perimeter with a rebrand. Ask what decision gets made on each individual connection attempt, not just at login.

Common misconception.
"We use a VPN / we're on a private cloud network, so the database being reachable from other internal services is fine, it's all inside our trust boundary anyway."

Being inside a network boundary answers whether traffic is routable, not whether it should be trusted. The whole point of segmentation is that "internal" isn't one trust level, the app tier and the data tier are both "internal" to the company and still shouldn't default to full mutual reachability. A compromised internal host is exactly the scenario segmentation and egress control exist for; if "internal" were an automatic trust boundary, this lesson wouldn't need to exist.
"This is infrastructure team stuff, a solo engineer or small team can't reasonably do network segmentation."

A ufw rule, a listen addresses config line, and toggling private networking on in a cloud console are all things one engineer does in an afternoon on a single droplet. The full enterprise version (VPCs, NACLs, egress proxies with allow lists) is more machinery than a solo project needs today, but "the database isn't reachable from the internet" is not an enterprise scale problem, it's a one line config problem available at any scale.

Check yourself.

Your production database has a public IP and a firewall rule allow listing your office's static IP and nothing else. Is this equivalent to private networking? Why or why not?

No. The database still has a public, internet routable address, the allow list narrows who can attempt a connection, but the endpoint itself is still exposed to internet facing scanning, DNS enumeration, and any future misconfiguration or bypass of that single rule. Private networking removes the public address entirely, which is a stronger and simpler guarantee: there's no public route to attack in the first place, independent of any rule.

Why does egress control matter if an attacker already has to compromise a host to use it, isn't the compromise itself the real problem?

The compromise is the entry point, but egress control determines the blast radius after that entry point is used. A compromised host that can only reach the one database it's authorized for, on one port, with no free outbound internet access, is a contained incident. The same compromised host with unrestricted egress can exfiltrate data to an attacker controlled server, reach other internal services it has no business touching, and turn a single vulnerability into a company wide breach. Ingress control decides if the door opens; egress control decides how much the intruder can carry out once it does.

What's the concrete, testable difference between "we believe the database isn't publicly reachable" and actually knowing it isn't?

Belief is reading the config and reasoning it should be fine. Knowing is running a connection attempt from a machine outside the private network, or equivalent, and getting a refusal or timeout, then documenting that result. Config describes intent; a network probe describes the actual current state, and only the second one is admissible evidence during an incident review.

A teammate says "we're zero trust, we use a VPN with per app access rules." What's the follow up question that tells you whether this is real per request trust or VPN as perimeter with new branding?

"Once a device is connected, does every subsequent request to a different internal resource get its own identity/posture check, or does the initial connection grant standing reach across a range of internal resources for the rest of the session?" If it's the latter, the trust decision is still being made once, at connection time, based on network position, the defining flaw of VPN as perimeter, regardless of what the product is called.

Your app server currently has unrestricted outbound internet access and you haven't restricted it. Is that automatically a finding you must fix today?

Not necessarily, for a solo project or small team, full egress allow listing is often genuinely more machinery than the risk currently justifies, and the lesson explicitly says so. What's not optional is knowing it's true and having made that a conscious, named tradeoff rather than an unexamined default. The failure mode this lesson targets is being surprised by the answer during an incident, not the mere existence of an open egress policy.

Terms used.
Segmentation becomes./dictionary.md
Blast radius becomes./dictionary.md
Ingress / egress becomes./dictionary.md
Private networking / VPC becomes./dictionary.md
Defence in depth becomes./dictionary.md
Zero trust becomes./dictionary.md
Trust boundary becomes./dictionary.md

Going deeper.
(././defense in depth/ index.md), the general principle this lesson applies specifically to the network path to production.
(././networking/ index.md), the underlying networking fundamentals (routing, interfaces, ports) this lesson assumes.
(././tailscale/ index.md), a concrete tool for replacing "VPN as perimeter" with per device, per ACL private reachability.
(././threat modeling/ index.md), how to reason systematically about what a compromised host could reach, before an incident forces the question.
Sibling lesson (./L04 the access layer.md), the identity aware proxy model that replaces VPN as perimeter for human access; this lesson is about the network topology underneath that access.
Sibling lesson (./L08 audit attribution proof.md), proving who reached what, complementary to this lesson's proving what could be reached.


Part 12. Audit Attribution Proof.

Audit, Attribution, and Proving It.
If nobody can answer "who touched production at 03:00 and what did they run," you don't have an access layer, you have a door with no camera on it.

Tier: Advanced
Lesson handle: L08 audit attribution proof

TL;DR.
Every earlier lesson in this guide was about preventing bad access. This lesson is about the layer underneath that: proving, after the fact, exactly who did what, because prevention fails sometimes, and when it does, the audit trail is the entire recovery story.
The test question that should pass through your head for every access decision you make from now on: "if this were the access used in this quarter's incident, could I answer who touched production at 03:00 and what they ran?"
There are three separable layers of proof, and most homegrown setups only have the weakest one: who connected (auth log), what session they had (recording/replay), what commands they issued (command level audit). You want all three, not just the first.
Logs that live only on the box they describe are not audit logs, they're a diary the intruder can burn. The defining property of a real audit trail is that it survives the compromise of the system it's watching.
Enterprise/regulated tooling (Teleport, Boundary, Azure Bastion Premium, and several open source options) solve this natively, session replay, command logs, and centralized storage bundled with the access broker itself. There is no single winner; the right pick depends on your stack, and this lesson surveys the field rather than picking one.
Recording without review is theater. The other half of "audit" is a periodic access review that actually removes stale grants, not just a report that gets filed and ignored.
At Ben's scale (one droplet, Tailscale, Cloudflare tunnel), this whole discipline reduces to two cron jobs and one recurring calendar event, cheap enough that there's no excuse to skip it.
This is downstream of L04 (the access layer) and L06 (JIT/break glass), those control who can get in; this lesson is entirely about what you can prove happened once they did.

Intuition.

Think about the difference between a building with a keycard reader and a building with a keycard reader plus a security camera pointed at the door plus a logbook of what each visitor did once inside.

The keycard reader alone tells you a valid card was used at 03:14. It does not tell you if that card was stolen, if the person swiped it and immediately left, or if they walked straight to the server room and started pulling drives. It answers "was access granted," not "what happened."

Most engineers who've only ever run their own infrastructure have, at best, the keycard reader, an SSH auth log that says a key was accepted. That's identity at the door. It is not proof of what happened inside. A regulated shop, an enterprise customer's security questionnaire, or a serious incident review is going to ask you for the camera footage and the logbook too, and if you don't have them, "trust me, I looked at the bash history before I rm rf'd it" is not an answer anyone can act on.

The three layers map directly onto the building analogy:

You need all three because they fail independently. A stolen keycard defeats the swipe record (it "correctly" shows an authorized entry). A camera with no logbook shows you a shape moving through frames but not why. A logbook with no camera can be edited by whoever's writing it in real time, from the very box you're trying to audit. The correct architecture makes the logbook immutable and off box, so possessing the compromised system doesn't let you rewrite history.

What's actually happening.

The three layers, precisely.

1. Attribution (who). Every privileged connection needs to resolve to a named human, not a role, not a shared account. This was L03's job to establish (named accounts, SSO, MFA), audit depends on it existing already. If your SSH auth.log shows, that's a role, not a person, and your audit trail is broken before it starts. If it shows, and ben's key is only ever used by Ben, you have attribution.

2. Session recording (what it looked like). A full terminal replay, every keystroke, every screen redraw, captured as the session happens, stored somewhere the session's own participant can't edit afterward. This is the security camera layer. It matters because command logs alone miss things: a vim session that edits a config file interactively leaves no discrete "command" in a shell history, but a terminal replay shows exactly what was typed and what the screen showed. RDP/GUI access has no equivalent to shell history at all, session recording is the only audit mechanism that works there, which is why Azure Bastion's Premium tier exists specifically to record RDP and SSH sessions to Blob Storage.

3. Command level logging (what actually ran). A structured, queryable record: this identity, at this timestamp, ran this exact command, against this host. This is what lets you answer "did anyone run last night" with a grep instead of watching six hours of screen recording. Tools built for this (Teleport is the clean example) log commands as structured events across every protocol they broker, SSH, Kubernetes exec, database queries, web app requests, in one place, not scattered across per host auth.log and history files with different formats and different retention.

None of these three replace each other. A serious auditor or enterprise security questionnaire will ask about all three separately, because each one closes a different gap the others leave open.

Why "logs on the box" don't count as audit.

This is the load bearing idea for this lesson, and it's easy to miss if you've only ever run infrastructure you fully trust. If your only record of what happened on a server lives on that server, shell history, whatever, then the audit trail's integrity depends entirely on the integrity of the exact system you're trying to audit. Anyone who gets root can, truncate the log, or just delete the file. The audit trail is only real if it can survive the very compromise it's meant to help you investigate.

That's the entire argument for shipping logs off box, in near real time, to storage the compromised host has no write access to revoke. It doesn't need to be exotic, a syslog forward to another host you control, a lightweight log shipper writing to object storage, or (at company scale) a managed audit/SIEM sink. The property that matters is one directional: the source can append, nothing on the source can delete what's already shipped.

This is also why "bolted on session logging via a script wrapper on a bastion" was named as an anti pattern back in L04, a wrapper script that logs commands, sitting on the same box a compromised session controls, is not an audit trail; it's a note the intruder can also read and erase. The tools that solve this properly (Teleport, Boundary, Azure Bastion Premium) work because the recording happens at the proxy/broker, a separate control plane the session never gets root on, not on the target host itself.

The test question, and why "03:00" is the right hour to pick.

"Who touched production at 03:00 and what did they run" isn't a cute framing, it's a deliberately adversarial test case. 03:00 is chosen because it's the hour where the fewest humans are awake to remember anything, the hour an automated alert or a customer's angry email is most likely to be your only warning, and the hour where "I'll just ask around" completely fails as an investigation method. If your access regime can only answer this question when someone happens to remember what they did, it doesn't actually have an audit trail, it has a collective hope that nobody needs one.

Concretely, being able to answer it means: given a timestamp and (optionally) a hostname, you can produce, without asking a single human, the identity that connected, a replay or log of what the session did, and confirmation that the change matches something that was supposed to happen (a deploy, a ticket, an approved break glass activation) or doesn't.

What auditors, enterprise customers, and security questionnaires actually ask for.

This is worth naming plainly because it's what turns "nice practice" into "contractually required":
SOC 2 / ISO 27001 style audits ask for evidence of access reviews performed on a cadence (commonly quarterly), with evidence that stale access was actually removed, not just noted.
Enterprise security questionnaires (the kind a prospective customer's security team sends before signing) routinely ask: "Do you log and record privileged access to production systems? Can you provide session logs for a specific time window? How long are logs retained? Are logs tamper evident / stored separately from the systems they describe?" These are yes/no with evidence questions, "we could technically reconstruct it if we tried hard enough" is a no.
Incident postmortems (internal or customer facing) ask for a timeline of who had access and what they did during the incident window, this is the same 03:00 question, just retroactively urgent instead of proactively designed for.

None of these ask for a specific vendor. They ask whether the capability exists and is exercised. That's the target, not owning a particular product.

The tooling landscape (surveyed, not ranked).

There is no single correct choice here, it depends on your stack, team size, and what you're already running. What follows is what each actually does for this specific job (recording + command audit), not a general feature comparison:
Teleport, the most complete single vendor answer for this lesson specifically. Because it brokers SSH, Kubernetes, databases, and web apps through one identity aware proxy, it produces unified session recording (terminal replay) and command level audit logs across all of those protocols in one place, rather than one log format per system. If you're trying to answer the 03:00 question across a heterogeneous stack, this is the shape of tool built to make that a single query instead of a multi system reconstruction.
Azure Bastion (Premium SKU), if you're already on Azure, this is the native answer: RDP and SSH session recording built into the Bastion service itself, landing in a storage account. Notable because it's the platform vendor explicitly choosing to add session recording to the bastion pattern rather than replace it, a reasonable choice if you're not ready to adopt a separate identity proxy product, though it does mean paying for the storage.
HashiCorp Boundary, session brokering with audit events, typically paired with Vault issuing short lived, dynamic credentials. The audit story here leans more on "there's nothing long lived to leak in the first place" than on rich session replay, less turnkey terminal replay than Teleport, but a strong story for the "what credentials existed" half of the audit question.
AWS Systems Manager Session Manager, passwordless, agent based access to EC2 with no open inbound ports, integrated with CloudTrail for who connected when. Worth naming honestly: how deep its command level/session replay logging goes wasn't independently confirmed for this lesson against AWS's own docs, so treat "does it fully answer the command level half" as something to verify against your specific compliance need rather than assume.
Cloudflare Access / WARP, strong on the connection authorization side (who's allowed to reach what) with logging of access decisions; not primarily built as a session recording/replay tool the way Teleport or Azure Bastion Premium are.
Open source PAM options with session recording, Apache Guacamole, JumpServer, Pomerium, Warpgate, Bastillion all exist in this space and record sessions to varying degrees. Naming them isn't an endorsement of any one, it's evidence that "session recording for privileged access" is a well established, multiply solved problem, not a niche ask, and that evaluating for your own stack (not defaulting to whatever's most marketed) is the right posture.

The honest summary: pick based on what you're already running (Azure shop becomes Azure Bastion Premium is nearly free to adopt; heterogeneous stack with SSH+K8s+DB becomes Teleport's unification is worth the migration; already all in on Vault becomes Boundary is the natural pairing). Don't let vendor comparison become the excuse for shipping nothing.

The workflow (copy this).

This is the droplet scale version, no Teleport, no enterprise budget, just the same three layers built from what's already on the box.

1. Confirm attribution is already real (prerequisite from L03).

If this shows a shared account instead of individual names, stop here and go fix that (L03) before building audit tooling on top of it, recording a session accurately attributed to "admin" doesn't answer "who."

2. Ship auth and sudo logs off box, continuously.

The minimum viable version is rsyslog forwarding to a second host you control (a cheap secondary droplet, or even a home machine that's reliably up), the property you need is "not the same box," not "expensive service."

Verify the forward survives a reboot and that a manually triggered sudo on the droplet shows up on the collector within seconds, that round trip is your proof the shipping works, not just that the config parses.

3. Alert on interactive login, not just log it.

A log entry nobody reads until an incident is a diary; an alert that fires the moment someone logs in is closer to the "07:00" version of the 03:00 test, you find out when it happens, not three weeks later during a review.

This is the same pattern L06 used for break glass alerting, reused here because "any interactive login to prod is notable enough to page for" is a defensible policy on a one engineer droplet, where interactive logins should already be rare precisely because L09's discipline (deploy through pipelines, not hands) is working.

4. Record the session itself, not just the fact of connecting.

script is the low tech, always available terminal replay tool, not as good as a purpose built proxy's recording, but genuinely better than nothing, and a fair stand in for understanding what session recording buys you before adopting a real tool.

At real scale this step is what Teleport/Boundary/Azure Bastion Premium do natively and correctly (captured at the proxy, not by a script the session could tamper with), the script version here is a single engineer approximation, not a production grade replacement, and the pitfall section below calls that out directly.

5. Run a quarterly access review that removes things.

Put a recurring calendar entry on this, quarterly, named plainly ("access review: remove what's unused"), and treat "nothing to remove" as a valid, boring outcome, not a sign the review was pointless. The failure mode isn't skipping the review once; it's the review becoming a rubber stamp that never actually revokes anything.

Produce the artifact.

Build a one page audit trail map for your own systems, the artifact is deliberately small enough to keep current. For each system you can reach (droplet, cloud console, database), fill in:

Fill this in honestly for the droplet, the DigitalOcean/Cloudflare/Tailscale consoles, and any database, you'll likely find gaps in rows 3 4 (session/command logging is almost always the thinnest row for a single engineer setup) and that's the accurate, useful outcome: it tells you exactly which of the workflow steps above to do first.

The three layers only count as an audit trail once they've left the box they describe.

Pitfalls.

Logging on the box you're trying to audit. The tell: your only evidence of a 03:00 incident is a file that lived on the exact server someone might have compromised. If the log's survival depends on the attacker not thinking to delete it, it isn't audit infrastructure, it's luck.

Recording without ever reviewing. The tell: you can point to terabytes of session recordings nobody has ever watched, and a quarterly access review that hasn't actually removed anyone in over a year. Recording that exists purely to say "we record" is compliance theater, the value is in being able to use it, which means someone occasionally has to.

Treating script (or equivalent shell side wrappers) as equivalent to a proxy based recorder. The tell: your "session recording" can be disabled or wiped by the same session it's supposed to be recording, because it runs with the same privileges as the thing it watches. This is fine as a stopgap on a one person droplet where you trust yourself; it is explicitly not the same guarantee as recording at the broker/proxy layer, and saying otherwise to an auditor or customer would be a real gap.

Confusing "we have logs" with "we can answer the question in minutes." The tell: producing an answer to "who touched X at 03:00" requires you to manually correlate three different log formats across two different hosts by hand. If the honest answer takes a day of grepping, you don't have a working audit trail during an actual incident, you have raw material for one, assembled too late to matter.

Access reviews that only add, never subtract. The tell: the review meeting happens, gets minuted, and the list of people with standing access is the same size or bigger every quarter. A review that never removes anything isn't reviewing, it's ratifying.

Alerting fatigue from over broad triggers. The tell: every login pages you, including your own routine ones, so you've muted the channel. If legitimate access is genuinely rare (because L09's discipline is working), alerting on all of it should be sustainable; if it's paging constantly, that's a signal your standing access reduction isn't actually done yet, not a reason to mute the alert.

Common misconception.
"We have logs, so we're covered."

Having log files is not the same as having an audit trail. A trail requires the three separable layers (attribution, session record, command record), off box durability that survives the compromise of the system described, and, critically, a review process that actually acts on what's found. A pile of auth.log files nobody ships anywhere and nobody reviews answers "do logs exist" with yes and "can you prove who touched prod at 03:00" with no.
"Session recording is only for compliance theater, real engineers don't need to be watched."

This framing mistakes the audience. Recording isn't primarily there to catch a malicious insider (though it can); it's there so that six weeks from now, when something in production breaks and nobody remembers exactly what they changed, there's a factual record instead of a reconstructed guess. It protects the honest engineer's memory as much as it deters the dishonest one.

Check yourself.

Q1: Your droplet's auth.log shows a successful SSH login at 03:14 last night. What two additional pieces of evidence would you want before concluding what happened, and why isn't the auth log entry alone enough?

You'd want the session recording (what the terminal actually showed/did during that connection) and the command level log (the specific commands executed). The auth log alone only proves a valid credential was used to connect, it says nothing about what was done afterward, and if the credential was stolen, the auth log will look identical to a legitimate login.

Q2: Why does a log file living only on the server it describes fail as an audit trail, even if it accurately recorded everything up to the moment of compromise?

Because whoever gains root on that server can also edit or delete the log, the audit trail's integrity would depend entirely on the integrity of the system under investigation. A real audit trail has to be shipped somewhere the compromised host has no delete/write access to revoke, so it survives the exact event it's meant to help investigate.

Q3: Name the three distinct layers of proof this lesson describes, and give one concrete example of something each layer catches that the other two would miss.

Attribution/auth log (who connected), catches a login from an unexpected time/location even if nothing else went wrong yet. Session recording (what it looked like), catches an interactive vim/GUI edit that leaves no discrete shell command behind. Command level logging (what specifically ran), lets you search across many sessions for a specific dangerous command (e.g., a particular ) without watching hours of replay.

Q4: Why is "03:00" specifically chosen as the test question hour, rather than just "can you audit access"?

It's the hour where human memory is least available (nobody's awake to just ask), where an automated alert is likeliest to be the only warning, and where "ask around" completely fails as an investigative method, forcing the test to actually depend on tooling rather than on someone happening to recall what they did.

Q5: What's the difference between a quarterly access review that's "compliance theater" and one that's doing real work, and what's the one behavior that separates them?

Theater is a review that gets scheduled, minuted, and filed but the list of who has standing access never actually shrinks. Real review work means it results in access being removed, stale grants revoked, not just noted. The separating behavior is whether anything was actually taken away last time, not whether the meeting happened.

Q6: Your homegrown script based session recording on the droplet is running as the same user as the session it's recording. What guarantee does this setup lack that a proxy based recorder (Teleport, Azure Bastion Premium) provides?

The recording isn't tamper resistant against the session it's recording, a user with shell access to that session can disable, corrupt, or delete the recording, because it runs with the same privileges as what it's watching. A proxy based recorder captures the session at a separate control plane the session never gets privileged access to, so the recording survives even a fully compromised target host.

Terms used.
Session recording / terminal replay./dictionary.md
Command level audit log./dictionary.md
Off box / immutable audit trail./dictionary.md
Attribution./dictionary.md
Break glass access./dictionary.md
Just in time (JIT) access./dictionary.md
Access review./dictionary.md
Identity aware proxy./dictionary.md

Going deeper.
L03 identity before access.md, attribution has to exist before audit means anything.
L04 the access layer.md, the proxies (Teleport, Boundary, Azure Bastion) surveyed here for recording are the same tools introduced there for brokering the connection itself.
L06 jit and break glass.md, the alerting pattern reused in this lesson's step 3 comes directly from break glass alerting.
L09 operating without standing access.md, if interactive access is rare because deploys run through pipelines, alerting on every login stays sustainable instead of noisy.
L10 designing the regime.md, where recording and review sit in the overall migration sequence././incident response/ index.md, the 03:00 test question is exactly what an incident postmortem asks of your access layer././secrets management/ index.md, storing the credentials this lesson assumes exist; not the same problem as proving who used them././defense in depth/ index.md, audit trails are one layer in the broader layered defense picture.


Part 13. Operating Without Standing Access.

Operating Without Standing Access.
The controls in L01 L08 close the doors. This lesson is about what you build so nobody minds the doors being closed, because they never needed to walk through them in the first place.

Tier: Expert
Lesson handle: L09 operating without standing access

TL;DR.
Standing access is a door. This lesson is about not needing the door: deploys ride a pipeline, investigations ride a read replica, routine ops ride a runbook, none of them require a human session on the production host.
A pipeline job is a privileged action encoded once, reviewed once, and run identically every time. An SSH session is a privileged action improvised live, unreviewed, and different every time.
Read replicas plus a read only, timeout capped console give you real investigative power without ever putting a write capable credential near your laptop.
Internal support tooling, a button that does the one risky thing safely, is how you delete the reason a support engineer would ever ask for prod access, not just the means.
The regime survives on adoption, not compliance. A control that blocks work gets routed around in the dark. A control that ships with a faster, safer way to do the same work gets used on purpose.
The measure of a mature access discipline program is not "how hard is it to get in", it's "how rarely does anyone need to."
Practical output of this lesson: one recurring SSH task converted into a pipeline job, and a read only query path for the investigations you'll still need to do.

Intuition.

Think about how a bank actually moves cash between branches. Nobody hands a teller a car and a sack and says "drive it over, be careful." There's an armored truck, a fixed route, two people, a schedule, and a manifest that gets reconciled at both ends. The cash still moves, the business still happens, but no single human is ever the thing standing between "money exists" and "money is stolen."

Standing production access is the teller with the car and the sack. It usually works. But every time it works, it worked because a person was careful, this one time, under time pressure, possibly at 2am. Operating without standing access is building the armored truck once: a pipeline that always deploys the same way, a runbook that always restarts the service the same way, a read replica that always answers the analytics question without touching the account that can also write to it. You harden the truck once. After that, being careful is the truck's job, not the driver's.

The uncomfortable part, the part this lesson exists to say out loud: building the truck is more work up front than just handing someone the keys. That's exactly why most teams don't get past L04 L08, they close SSH, stand up a bastion, add MFA, and then quietly reopen a side door the first time someone needs to do something the access layer wasn't built for. This lesson is the side door's replacement.

What's actually happening.

The shape of "needing prod access".

Almost every reason an engineer reaches for standing production access decomposes into one of four jobs:
Deploy, ship a new version of the running system.
Operate, restart a service, rotate a log, clear a queue, run a one off maintenance task.
Investigate, answer "what actually happened," usually by querying data or reading logs.
Support, fix one customer's one broken record.

None of these four jobs requires a human to hold a live, interactive, arbitrary command session on the production host or database. Each one requires a human to cause a specific, bounded action to happen. The access layer (L04) makes reaching prod safer when you do need a session. This lesson removes the need for the session in the first place, for each of the four jobs in turn.
Deploy: the pipeline is the privileged actor, not you.

and cover the mechanics of a deploy pipeline in depth, this lesson only needs one property of it: the pipeline, not the engineer, holds the credential that touches production.

That's the whole trick. Your CI/CD runner has a scoped service identity with exactly the permissions needed to push a build artifact and trigger a restart. You never get that identity. You get to trigger the pipeline (by merging, by tagging, by clicking "deploy" in a UI that's itself behind SSO), and the pipeline does the privileged thing on your behalf, every time, the same way, with a log entry that says which commit, which pipeline run, which human clicked go.

Compare the two failure modes:
SSH and by hand: works fine until the one time you're tired, pull the wrong branch, forget to restart the right service, or fat finger a config file that only exists on that box. The failure is unique to that session and unrecoverable without another human session to fix it.
Pipeline deploy: if it's wrong, it's wrong the same way every time, which means it gets caught in a lower environment  before it ever reaches prod, and rolling back is "run the last known good pipeline job," not "remember what you typed."

The practical shift: any command you currently run over SSH to make a new version live belongs in a pipeline step, not in your fingers.
Operate: the runbook is the privileged action, frozen.

Not everything is a deploy. "Restart the worker," "clear the dead letter queue," "rotate this log file," "flip this feature flag", these are operational tasks that don't fit neatly into "ship new code" but still require some privileged action against production.

The move here is the same one, applied smaller: instead of SSH ing in and typing the command by hand, you write the command once as a script, a runbook operation, and you invoke it through the same access layer plumbing you already built in L04/L05 (a short lived cert, a JIT grant, a session that's recorded), calling a script whose contents are reviewed and version controlled, not commands you're composing live under a broken service, sirens going off kind of pressure.

The distinction that matters: an SSH session lets you run anything. A runbook operation lets you run this one specific, already reviewed thing, with its own inputs. If the runbook needs a new capability, that's a pull request against the runbook, reviewed like any other code change, not a new standing permission for a person.

A minimal version of this, even solo:

That script is still an SSH call under the hood, the point isn't to eliminate SSH, it's to eliminate the improvisation. What you're allowed to do is exactly what's in the file. What ran is exactly what's in git history. Compare that to typing commands live: the audit trail (L08) has to guess at intent from a terminal replay instead of just reading a diff.
Investigate: read replicas and a leash on the console.

This is the job that most tempts people back toward standing DB access, because investigation genuinely needs to see real data, and it's genuinely unpredictable what you'll need to query next. You can't pre write a runbook for "figure out why this customer's order total is wrong", that's real exploratory work.

The answer isn't "no access to investigate." It's investigate against a copy, with a leash:
Read replica: a copy of the production database, kept in sync, that only ever serves reads. Point human investigation at the replica, never the primary. If the query is slow, wrong, or accidentally locks a table, it happens on a box that isn't holding customer traffic.
Read only role: the database role the human authenticates as is only, no INSERT, UPDATE, DELETE, DROP. Even a typo'd destructive query fails at the permission layer, not because the human remembered to be careful.
Short statement timeout: cap how long any single query is allowed to run (Postgres: per session, or enforced at the role/database level) so a runaway SELECT on a huge table can't become its own incident.
Ephemeral credential to reach it: the console itself is reached the same way you reach anything else in this guide, a short lived credential (L05), not a connection string sitting in a on your laptop.

None of this is exotic. It's the same "primary vs. replica" split most relational databases  already support for performance reasons, you're reusing an existing capability as an access control boundary, not building new infrastructure.

Worked example against a Postgres primary/replica pair:

If the investigator role tries against that connection, Postgres refuses it at the grant level, before it ever becomes an incident of its own.
Support: remove the reason to touch prod at all.

The first three jobs still put a human near production, just more safely. The fourth job, a support engineer needing to fix one customer's one broken record, is the one you can often eliminate entirely, by building internal tooling that does the risky thing on the support engineer's behalf, inside guardrails you designed when you weren't under pressure.

Concretely: instead of "support needs DB write access to resend a stuck webhook, refund an order, or reset a locked account," you build an internal admin panel with exactly those buttons, "resend webhook," "issue refund," "unlock account", each one calling application code that validates the action, logs who clicked it and why, and does the one thing it says it does. No from the admin panel. No arbitrary SQL. One button, one blast radius, one audit line.

This is the same idea as the runbook in job number 2, aimed at your support org instead of your ops rotation: turn the recurring, well understood exception into a designed, reviewed, self service action, so the request for prod access never gets made, because the person asking never needed prod, they needed the one thing prod can do, and now they can just do that thing.

Caption: the four jobs that used to justify standing access, and where each one gets routed instead.

The adoption rung: why this is the lesson that makes the regime survive.

Every lesson before this one made reaching production harder in a specific, justified way, more identity, shorter lived credentials, an approval step, a recorded session. Justified doesn't mean free. Every one of those controls costs the engineer doing real work a few extra seconds, or minutes, or a Slack message to an approver.

Controls that only cost time, with no offsetting benefit to the person paying it, get worked around. Not maliciously, just quietly, the way a "no personal devices" policy gets worked around by someone emailing themselves a file. Someone leaves a long lived key in a shell profile "just for this week." Someone screen shares their laptop session to a teammate instead of routing through the JIT flow because the approver's asleep and the fix can't wait. Someone keeps a file around because the read only console is one extra login screen slower than the connection string they already have memorized. Every one of those workarounds is undocumented and unlogged, which means the exact audit trail L08 was built to guarantee has a hole in it, and nobody finds out until the night it mattered.

The fix isn't more enforcement. It's this lesson: build the alternative to be better than the workaround, not just safer than it. A pipeline deploy that's one and a green check is faster than remembering the manual steps to SSH in and restart things correctly. A read replica with a saved connection profile is faster than hunting for the primary's credentials in a password manager. An admin panel refund button is faster than writing a one off SQL statement and hoping you got the WHERE clause right. When the safe path is also the fast path, people take it on purpose, and the access layer you built in L04 L08 stops being a wall people climb over and becomes the way work actually gets done.

That's the rung this lesson sits on: not "another control," but "the control that makes all the other controls sustainable."

The workflow (copy this).

Applies at Ben's scale (one droplet, no team) exactly as written; the "at company scale" note at the end of each step says what changes when there's a platform team and multiple engineers.
Inventory your recurring SSH sessions. For one week, keep a one line log every time you SSH into a box that runs something real: what you typed, why. (Ben already inventoried every path to production in L01, this is the same discipline aimed at what you do once you're in, not just how you got there.)
Sort each recurring task into one of the four jobs: deploy, operate, investigate, support fix. Most solo dev logs turn out to be 80% deploy or operate and 20% investigate.
Pick the highest frequency deploy/operate task and encode it. For a deploy: wire a GitHub Actions workflow  that builds, pushes, and restarts on merge to main, using a deploy key scoped to that one action, not your personal key. For an operate task: write the runbook script (as above), commit it, and call it through the access layer you already built, not around it.
Set up the read only investigation path once. If your database supports replication, stand up a replica (many managed Postgres/MySQL offerings make this a checkbox) and create a role with SELECT only grants and a default statement timeout. If a replica isn't feasible at your scale yet, at minimum create the read only role against the primary with the timeout set, it's a smaller win than a true replica, but it's not zero, and it's the honest answer for a one box droplet.
Retire the credential the new path replaces. If the pipeline can now deploy, revoke your personal SSH key's ability to touch the deploy path, or at minimum stop using it that way (L05's expiry habits apply here directly). If the read only role can now answer your questions, delete the write capable connection string from wherever it was sitting.
Measure adoption, not just existence. A month later, check: did you actually use the pipeline, or did you SSH in "just this once" anyway? If the workaround still won, the tool isn't fast enough yet, go back and cut the friction, don't just document the policy harder.
At company scale, steps 3 4 become platform team responsibilities (a paved road CI template everyone inherits, a shared read replica and role convention baked into provisioning) and step 5 becomes an access review (L08) that checks nobody's still holding the credential the new path was supposed to replace.

Produce the artifact.

Two small, concrete deliverables, do both, they're each about 30 60 minutes of real work on Ben's droplet:

A. One SSH task converted to a pipeline job. Pick the deploy step you currently do by hand (e.g., ). Write a GitHub Actions workflow that does it on push to main, using a deploy key or a scoped SSH identity stored as a repo secret (see for how that secret should be held, this lesson only says the pipeline should be the one holding it, not you). Confirm: after the workflow exists, you no longer need your personal SSH key to deploy, only to admin the box.

B. A read only query path. If your droplet's database supports it, create a read only role:

Save a connection profile for investigator (through whatever access layer path you built in L04, a Tailscale only endpoint, or a tunnel, not a raw public port) and delete any saved connection string that uses your write capable admin account for routine looking around. If a true replica isn't realistic yet at one droplet scale, note that honestly as the gap to close when the box's write load justifies the extra infrastructure.

Pitfalls.
Building the pipeline, then still keeping the old SSH habit "just in case." The tell: your deploy pipeline has a 100% green streak but your shell history shows manual s on the same dates. The fix is real credential revocation, step 5 above, not just a nicer tool sitting unused next to the old one.
Making the safe path slower than the workaround. The tell: the pipeline takes ten minutes and needs three approvals for a one line config change, so people start editing the config file directly on the box "to save time." A control that's correct but too slow gets bypassed exactly like one that's just wrong.
Confusing a runbook with permission to skip review. The tell: the runbook script has grown flags and options until it can do six different things, and now running it is functionally the same as an unrestricted shell. A runbook operation should do one narrow thing well; when it needs a new capability, that's a new reviewed script, not a new flag on the old one.
Pointing investigation at the primary "because the replica lags a few seconds." The tell: someone says "the replica's stale, I'll just check the primary real quick." A few seconds of replication lag is a documented, acceptable feature of the investigation path (L01's blast radius framing applies: the primary is where real risk lives), the fix for staleness is a faster replica, never a detour to the write capable box.
Treating the admin panel as a place to add "just one more" raw query feature. The tell: the support tool grows a "run custom SQL" text box "for edge cases." That text box is standing DB access with extra steps, it just moved which UI it's reachable from.
Solo scale skip: deciding none of this is worth it because it's "just me." The tell: "I'm the only engineer, why would I need a pipeline instead of just SSH ing in." The pipeline isn't there to stop you from being untrustworthy, it's there so the privileged action is defined once, reviewed once, and doesn't depend on you being careful at 2am during an incident, which is exactly when you're least likely to be careful.

Common misconception.
"We closed SSH and added MFA, so we're done, that's what an access layer is for."

Closing the door (L04) and proving who opens it (L03, L08) only matters if people stop needing to walk through it. If every real task still requires a human session on production, you've built an expensive, well audited version of the exact same risk, every session is still a chance for a mistake, it's just a logged mistake now. This lesson is what makes the sessions rare instead of routine.
"Runbooks and pipelines are a platform team luxury, solo devs just SSH in, that's the tradeoff of moving fast."

The version of this that fits a one person droplet is smaller, not absent: a GitHub Actions workflow instead of a full internal deploy platform, one read only role instead of a fleet of replicas. The size scales with the org; the principle, encode the privileged action once, don't improvise it live, doesn't change with team size.

Check yourself.
What's the actual difference between an SSH session and a pipeline job, in terms of who holds the credential?

In an SSH session, the human's identity is the thing authorized to act on production. In a pipeline job, the pipeline's scoped service identity holds the credential; the human only triggers the pipeline (by merging, tagging, or clicking a button behind SSO). The privileged action is the same either way, what changes is that the pipeline runs it identically every time and leaves a diff based record of exactly what was reviewed and what ran.
Why is a read replica plus a read only role a better investigation path than "just be careful with the primary connection"?

Because it moves the safety property from the human's attention (which fails under fatigue or pressure) to the infrastructure (a replica that isn't serving live traffic, a role that structurally cannot write, a timeout that structurally cannot let a query run away). A mistake against the replica/read only path fails safely at the permission or timeout layer instead of becoming an incident on the primary.
A support engineer says they need production database write access to fix a stuck customer record. What should you build instead, and why?

An internal admin panel action (or narrowly scoped runbook) that does exactly that one fix, e.g., "resend webhook," "reset account lock", validated and logged by application code, rather than granting raw write access. This removes the reason to ask for prod access at all, instead of granting a bounded version of it; the blast radius of "click the resend webhook button" is one webhook, not "everything this credential can reach."
Why does this lesson call itself "the rung that makes the whole regime survivable rather than resented"?

Because every earlier lesson (identity, short lived credentials, JIT, network controls, audit) adds friction to reaching production, and friction with no offsetting benefit gets quietly routed around, undoing the audit trail those lessons were built to guarantee. This lesson is what makes the safe path also the fast path, so people take it on purpose instead of working around it in the dark.
Why is a runbook script that's grown six optional flags a warning sign, even though it's still "just a script, not a live shell"?

Because a script with enough flags to do six different things is functionally equivalent to an unrestricted session, it can be steered live, in ways that weren't individually reviewed, the same way an SSH session can be steered live. A good runbook operation does one narrow, fully reviewed thing; new capability should mean a new reviewed script, not a new flag on an existing one.
At one droplet, solo developer scale, what's the honest minimum version of "read replica plus read only console," if a true replica isn't feasible yet?

A read only database role (SELECT only grants) against the primary, with a default statement timeout set on that role, reached through the same access layer path used for everything else (Tailscale/tunnel, not a raw public port). It's a smaller win than a true replica, investigation still touches the primary, but it still removes the write capable credential from the human's hands and caps how much damage a runaway query can do.

Terms used.
Standing access./dictionary.md
Blast radius./dictionary.md
Read replica./dictionary.md
Statement timeout./dictionary.md
Runbook./dictionary.md
Just in time (JIT) access./dictionary.md
Service identity./dictionary.md
Audit trail./dictionary.md

Going deeper.
L04 the access layer.md, the seam this lesson routes work around instead of through.
L05 short lived everything.md, why the pipeline's own credential should itself be short lived, not a permanent deploy key.
L06 jit and break glass.md, for the exploratory investigation cases that genuinely can't be pre encoded into a runbook.
L08 audit attribution proof.md, how pipeline runs, runbook invocations, and admin panel actions each get logged so "who touched prod" stays answerable.
L10 designing the regime.md, where this lesson's pipelines/runbooks/replicas/admin tools fit into the full migration sequence./cicd pipelines/ index.md, the mechanics of the pipeline itself./release management/ index.md, how a deploy is scheduled, staged, and rolled back./relational databases/ index.md, replica topology and read/write splitting in more depth./secrets management/ index.md, how the pipeline's own credential should be stored and rotated./processes/safe change/ index.md, the broader discipline of changing production safely, of which "route the change through a pipeline" is one instance.


Part 14. Designing The Regime.

Designing the Regime.
Every earlier lesson gave you one seam to harden. This lesson is about ordering the seams, sizing them to the org you actually have, and building the muscle that keeps the whole thing from being routed around the day it gets in someone's way.

Tier: Master
Lesson handle: L10 designing the regime

TL;DR.
There is no universal access regime, the right amount of ceremony is a function of org size, stack, and regulatory exposure, and both "too little" and "too much" are real failure modes, not just the obvious one.
The migration off "everyone has the password" runs in a fixed order: identity + MFA first, then close standing access and the network path, then short lived credentials, then JIT elevation, then recording. Each rung needs the one under it, you cannot bolt JIT onto shared accounts and expect it to mean anything.
You migrate without stopping delivery by running the old and new path in parallel and retiring the old one only after the new one is proven, not by cutting over on a Friday.
The legacy system that can't do SSO, can't issue short lived creds, and can't be touched, you don't fix it, you build a wrapper in front of it and put the regime at the wrapper's edge.
The cultural law that makes or breaks all of this: any control slower than the workaround gets worked around, and the workaround is by definition undocumented and unlogged. Your job is to make the sanctioned path the fast path.
A one page access policy is the artifact that turns "we're pretty careful" into something you can actually check yourself against a year later.

Intuition.

Think about the locks on a house you actually live in versus a house you're designing from a blank lot for a client with a security budget. On your own house you probably have: a front door deadbolt, maybe a camera, and you trust the people who have keys. You do not have a mantrap, a guard rotation, or biometric scanners on the pantry, that would be insane for a house. But if you're designing a bank branch, the deadbolt and trust model is insane in the other direction.

The mistake most engineers make with production access isn't picking the wrong lock, it's not asking "what building am I actually protecting" before they start bolting things on. A two person startup with a single droplet does not need Entra PIM and a bastion fleet; it needs SSH keys that aren't shared and a place to check who logged in last week. A 200 person company processing payment data that still SSHs into prod with a shared root key isn't "keeping it simple," it's a house with the deadbolt but no door.

This lesson is the architect's job: matching the locks to the building, sequencing the construction so the family can keep living there while it's built, and writing down the rule so the next person who moves in doesn't have to guess what the locks were for.

What's actually happening.

Proportionality is not an excuse, it's a design input.

Every rung in this guide, identity (L03), the access layer (L04), short lived credentials (L05), JIT (L06), network segmentation (L07), audit (L08), operating without standing access (L09), costs something to build and maintain. The question "how much of this do I actually need" is not a cop out, it's the first real design decision, and it has three inputs:
Org size. Below roughly 10 15 people, per identity accountability and killing shared credentials (L03, L05) buys almost all the safety per hour spent. A bastion fleet or a PIM rollout is over engineering, there's no population of engineers to lose track of. Past 20 30 people, "who still has access" stops being answerable from memory, and that's exactly where authorized keys and long lived cloud keys stop scaling (see L05) and JIT/PIM start paying for themselves.
Stack shape. One droplet and a managed database is a different problem than a fleet of VMs, a Kubernetes cluster, and third party SaaS with its own admin consoles. More surface area means more places a standing credential can hide, which pushes you toward a single access layer chokepoint (L04) sooner rather than later.
Regulatory exposure. SOC 2, PCI DSS, HIPAA, and enterprise security questionnaires all ask some version of "who can reach production, prove it, and show me you reviewed it recently", and once a customer or auditor is asking, the answer "I trust my team" stops being acceptable regardless of team size. This is often the actual trigger that forces a company to build the regime, not a felt security need.

The honest failure mode in each direction: under engineering looks like the red flags in L02 persisting past the point where they're proportionate, a 50 person company still on one shared prod SSH key. Over engineering looks like a two person shop running a Teleport cluster nobody but the founder understands, spending more hours on care and feeding of the access layer than the layer saves in incident risk. Both are the same mistake: picking a regime without first answering "protecting what, from whom, for whom."

The migration sequence, and why the order is not arbitrary.

You cannot go from "everyone has the password" straight to "we have JIT elevation", JIT elevation over an unidentified shared account elevates nobody in particular, which is worse than useless because it looks like a control. The sequence in this guide is a dependency chain, not a checklist you can reorder for convenience:

The migration sequence: each rung is meaningless without the one before it. Recording without identity just tells you an anonymous account did something.

Why the order has to be this way:
Identity before anything else, every later control (JIT, short lived certs, recording) answers "who did this," and none of them can answer that question if the underlying account is still shared. Build the named account foundation first (L03) or every later rung is theater.
Remove standing access and close the network path second, there is no point issuing short lived certs to reach a host that's still reachable directly from the internet on port 22 with no cert at all. You have to collapse all paths to one path (the access layer, L04) before it's worth hardening that path's credential lifetime.
Short lived credentials third, this is what makes "who still has access" answerable as "nobody, by default" (L05). It's the direct fix for the red flag "creds sitting on your machine" (L02), a cert that expires in an hour can sit on a laptop and it barely matters.
JIT fourth, JIT only means something once the default state is no access and credentials expire on their own. JIT on top of standing access is just an extra click that changes nothing; JIT on top of short lived by default is the thing that makes privilege genuinely rare and reviewable (L06).
Recording last, but never skipped, you could theoretically bolt on session recording earlier, but it's most valuable once the paths are narrow (one access layer, not fifty ad hoc SSH routes), narrow paths are cheap to record completely. Recording early against a sprawling set of paths gives you partial, misleading coverage, which is worse than an honest gap (L08).

Migrating without stopping delivery.

The failure mode teams fear is "we announced the new regime and broke everyone's workflow on day one." The fix is the same pattern used in zero downtime deploys (see ) applied to access instead of traffic: run old and new in parallel, cut over per person or per service, retire the old path only after the new one is proven under real use.

Concretely, for each rung:
Stand up the new mechanism (SSO, the access layer proxy, the CA) alongside the old one. Nobody's existing access is touched yet.
Migrate the lowest risk user or service first, usually yourself, or a service account nobody's actively depending on, and use it for a real task, not a smoke test.
Migrate the rest in small batches, watching for the workaround signal (see below): if people quietly stop using the new path, that's your signal the new path is too slow or too confusing, not that people are lazy.
Only after everyone who needs the new path is verified using it do you revoke the old credentials / close the old network path. Revocation is the actual cutover, everything before it is additive and safe to roll back.

This is exactly the strangler fig approach you'd use to retire any legacy system, you don't rip it out, you build the replacement path next to it and starve the old one once traffic (or in this case, access) has moved.

The legacy system that can't do any of this.

Every org past a certain age has one: an appliance with a hardcoded admin password, a database that only speaks a decade old auth protocol, a vendor tool with no SSO support, a piece of on prem hardware that will not take a short lived cert no matter what you do to it. The instinct to "fix" it, patch it, fork it, replace its auth stack, is usually a multi quarter distraction from a problem that has a much smaller answer.

Wrap it, don't fix it. Put the access layer chokepoint (L04) in front of the legacy system instead of inside it:
A bastion or proxy host that itself requires SSO + MFA + short lived cert to reach, sitting between humans and the legacy box. The legacy box still only knows its one old static credential, but no human ever holds that credential; the wrapper does, and only the wrapper connects to it.
The wrapper is the thing you put session recording and audit logging (L08) on, since the legacy system can't produce its own.
The wrapper is also the thing you can decommission cleanly later, without having touched the legacy system at all, when it's finally replaced.

This is the same "wrap it" instinct engineers already apply to legacy code, an anti corruption layer, a facade, pointed at an access problem instead of a data model problem. The legacy system's weakness stays contained to one edge you control, instead of leaking into how every human reaches it.

The cultural half: the workaround always wins on speed.

This is the load bearing idea for this entire lesson, and it is not a soft point, it is a mechanism:
Any control slower than the workaround will be worked around, and the workaround is by definition undocumented and unlogged.

If requesting JIT elevation takes 20 minutes of ticket filing and the person has a production incident burning right now, they will find the old SSH key someone forgot to revoke, or ask a teammate who still has standing access, or discover the legacy box's static password still works. None of that shows up in the audit log you built in L08, because the whole point of a workaround is that it routes around the thing that logs it.

The practical implication for designing the regime, not just building it: every control you add has to be evaluated on speed as much as strength. A JIT flow that takes 30 60 seconds (the kind Entra PIM targets) gets used. A JIT flow that takes 20 minutes and needs a Slack thread gets bypassed the first time someone's paged at 3am. The controls that stick are the ones that are, from the engineer's point of view, a better way to work, faster than memorizing a shared password, or at least not slower, not just a compliance tax layered on top of the old fast path that quietly still exists (this is exactly the point L09 makes about runbooks and pipelines replacing hands on keyboard work: the good version of "no standing access" gives people a faster way to do the task, not just a slower gate in front of the old one).

This is also why you cannot skip straight to the strongest control. An org that jumps to "mandatory approval + written justification for every production touch" before it has fast, low friction identity and short lived credentials in place is building a control people will hate and evade, not a control that holds.

The workflow (copy this).

A concrete sequencing checklist you can run against any system, including your own droplet, scaled to whichever size you're actually operating at:

Run this checklist once for your droplet today, and it will double as the audit you re run whenever you add a new system (a second server, a managed database, a SaaS admin panel), the same six steps, applied fresh to the new surface, before it quietly becomes another shared password red flag.

Produce the artifact.

Write a one page access policy for your own systems (droplet, Cloudflare tunnels, Tailscale network, any managed databases or cloud accounts). This is deliberately short, if it doesn't fit on one page, it will not get read, which defeats the purpose given everything above about controls losing to speed.

Fill it out for real, then run it against the checklist in the previous section. The gaps you find, a shared key you haven't rotated, a database still reachable directly, a review that's never actually happened, are your backlog. Pick one and close it this week, the same way L02 asked you to kill one red flag.

Pitfalls.
Copying an enterprise regime onto a two person project. The tell: you're spending more hours configuring the access control tool than you'd lose in a worst case incident. If nobody can name the specific threat a control defends against, it's cargo culted, not designed.
Treating "we wrote a policy" as equivalent to "we have a regime." The tell: the policy document exists but nobody can point to where in the actual infrastructure each line is enforced. A policy that isn't backed by a technical control (closed port, expiring cert, revoked key) is a wish, not a regime.
Sequencing JIT or recording before identity and network closure. The tell: you've bought or built an elevation approval tool, but the account being elevated is still a shared one, or the network path it "elevates into" was reachable directly the whole time anyway. Fix the foundation first.
Big bang cutover instead of parallel migration. The tell: an announcement that "as of Monday, the old SSH keys are dead" with no proof the new path has been used for real work yet. This is how migrations get reverted under pressure during the first incident that hits after cutover, reverted quietly, with no record of why.
Fixing the legacy system instead of wrapping it. The tell: a multi quarter project to "modernize the auth" on an appliance or vendor tool nobody wants to touch, when a proxy in front of it would have taken a week and produced the same safety.
Building a control that's slower than the workaround. The tell: people quietly stop using the sanctioned path, a personal SSH key resurfaces, someone asks a teammate for standing access "just for now," a Slack DM shares a password. This isn't a discipline problem to lecture people about; it's a design defect in the control, and the fix is to make the sanctioned path faster, not to add a rule demanding compliance.
No revocation step. The tell: a "quarterly access review" that produces a report nobody acts on. A review that doesn't remove anything isn't a review, it's a newsletter.

Common misconception.
"We're small, so we don't need any of this, it's overkill for a team our size."

Proportionality means choosing the right rungs for your size, not skipping the regime entirely. A two person team still benefits enormously from killing shared credentials and closing a direct internet SSH port, those are cheap and the payoff is immediate. What scales with size is the ceremony (approval workflows, dedicated tooling, formal review cadences), not the principles (named identity, no standing access you don't need, credentials that expire). "We're small" is a reason to pick lightweight implementations of every rung, not a reason to skip rungs.
"Once we buy the access layer tool, we're done."

The tool is the access layer from L04. It does nothing for you if accounts are still shared (no identity, L03), if credentials issued through it never expire (no short lived by default, L05), or if nobody ever reviews who's still eligible for what (no audit, L08). The tool is one rung of five.

Check yourself.

Q1. Why can't you deploy JIT elevation before removing standing access and shared accounts?

Because JIT elevation is a control on top of an identity, it grants a bounded, justified, time boxed increase in privilege to someone who otherwise has less. If the baseline account is shared or has standing broad access already, "elevating" it either does nothing (it already had the access) or elevates an account, not a person, which means you still can't answer "who." JIT only becomes meaningful once the default state per named person is "no privileged access," so activation is a real, attributable, temporary change.

Q2. Your five person startup runs everything through one droplet, one Cloudflare tunnel, and Tailscale. Do you need break glass accounts, a dedicated PAM tool, and a quarterly PIM review process?

No, that's over engineering for the size and exposure. What you do need at that size: named accounts with MFA, the SSH port closed to the internet with Tailscale SSH or Cloudflare Access as the only path in, and credentials (SSH keys, any cloud keys) that you can name and that don't sit around forever. A lightweight break glass equivalent (a second credentialed path, alerting when used) is cheap enough to be worth it even at this size, but a formal PIM rollout and a dedicated audit tool are premature until there's a population of people and privileges large enough that memory stops being a viable review method.

Q3. You've just closed direct SSH access to a legacy on prem device that only supports a static admin password with no SSO hooks. What's the correct next move, patch it to support your identity provider, or something else?

Wrap it. Put an access layer chokepoint (a small proxy/bastion host that itself requires SSO + MFA + a short lived credential) between humans and the legacy device. The device keeps its one static password, but no human holds that password, only the wrapper connects to the device, and the wrapper is what you put session recording and audit logging on. Attempting to retrofit SSO into hardware or a vendor tool that doesn't support it is usually a multi quarter distraction with a much smaller available fix.

Q4. Two weeks after rolling out a new JIT approval flow, you notice engineers quietly asking each other for standing access "just for this sprint." What does this tell you, and what's the fix?

It tells you the sanctioned path is slower than the workaround, the actual mechanism this lesson names explicitly: any control slower than the workaround gets worked around, undocumented and unlogged. The fix is not a policy reminder or a talking to; it's making the JIT flow itself faster (fewer approval hops, a self service activation with MFA + justification instead of a ticket queue) so that using it is genuinely the path of least resistance.

Q5. Why does the migration off "everyone has the password" need to run old and new access paths in parallel, rather than switching over on an announced date?

Because revoking the old path before the new one is proven under real work risks an outage of the ability to reach production at all, exactly the kind of failure that gets migrations rolled back under pressure, usually quietly and without a record of why. Running both in parallel and cutting over person by person or service by service means each migration is individually reversible, and the final revocation step (deleting the old keys, closing the old route) only happens once there's evidence the new path already works for everyone who needs it.

Q6. A customer security questionnaire asks "can you demonstrate that access to production data is reviewed periodically and unnecessary access is removed?" What in your one page policy answers this, and what would actually fail the check?

The policy's "Audit" section, a stated review cadence, plus the claim that the review "actually revokes anything unused." What fails the check is having a review that produces a report nobody acts on: if you can't point to specific access that was removed as a result of a specific past review, you don't have a review, you have a document that looks like one, which is the exact gap the "no revocation step" pitfall names.

Terms used.
Standing access./dictionary.md
Just in time (JIT) access./dictionary.md
Break glass account./dictionary.md
SSH certificate authority./dictionary.md
Access layer / identity aware proxy./dictionary.md
Blast radius./dictionary.md
Strangler fig migration./dictionary.md

Going deeper.
L01 deployment makes it real.md, the mental shift and the initial inventory this whole regime is designed against.
L02 red flags catalogued.md, the specific habits this migration sequence is systematically removing.
L03 identity before access.md, step 1 of the migration in depth.
L04 the access layer.md, step 2's chokepoint, and the real tool landscape (Teleport, Boundary, SSM, Azure Bastion, Cloudflare, Tailscale).
L05 short lived everything.md, step 3 in depth.
L06 jit and break glass.md, step 4 in depth, including the break glass pattern referenced in the artifact above.
L07 network level defence.md, the network closure half of step 2.
L08 audit attribution proof.md, step 5 in depth.
L09 operating without standing access.md, how to keep doing real work once the fast path is gone, which is what keeps this regime from being routed around././processes/safe change/ index.md, the parallel discipline for changing production safely, once you can reach it././secrets management/ index.md, where the credentials this regime governs actually live at rest././environments/ index.md, what "production" is being defended, as distinct from how humans reach it././risk management/ index.md, the general framework for sizing controls to actual exposure, which this lesson applies specifically to the access layer././zero downtime operations/ index.md, the parallel run/cutover pattern this lesson's migration sequence borrows from deploys.


Part 15. Debug.

Debug: Production Access Discipline.

This is the playbook for two distinct situations that both live in this guide's blind spot: the access
regime itself is broken (you designed a lock and now it's locking you out), and the access regime is
suddenly the story of an incident, the thing nobody budgeted time for that a senior engineer asks about
at 3am. The source teaching's line applies directly here: network and access level security "is sometimes
forgotten about, and becomes expected knowledge during incident." This file is what to do the night it
becomes expected knowledge.

Cross links for the adjacent failure modes this file does not cover: secret rotation mechanics live in./secrets management/ index.md, what counts as a valid environment
lives in./environments/ index.md, the general "how do I change production
safely" loop lives in./processes/safe change/ index.md, and the
general incident response process (comms, severity, postmortems) lives in./incident response/ index.md, this file is narrower: it's about the
moment access itself is the obstacle or the audit target.

Failure taxonomy.

Each failure below has a signature, the specific way it presents, so you can pattern match instead of
guessing.

Locked out of your own system.

Signature: you close inbound SSH, roll out the identity aware path, and then the day you actually need
emergency access, the new path itself is what's down, the proxy's dead, the tailnet won't come up, DNS for
the tunnel hostname isn't resolving. You have exactly the access you designed and no more, which was the
point, and now it's a problem.
This is the predictable cost of "lock and key around the access layer", you've concentrated risk into one
seam. It's not a reason not to build the seam. It's a reason the seam needs a second, independently failing
way in (see break glass below).

Expired short lived credential mid incident.

Signature: you SSO'd in, requested a cert or JIT role activation, started debugging a live outage, and
30 90 minutes in your session just ends. You're mid command, the incident is still open, and now you're
re authenticating through the exact flow that's supposed to take under a minute but suddenly feels like an
obstacle course because you're stressed and typing wrong.
Short TTLs are correct policy (see./lessons/L05 short lived everything.md).
The failure isn't the TTL, it's that nobody built an easy re up path for the "I am still actively working"
case, which is exactly the gap JIT tooling should close (see./lessons/L06 jit and break glass.md).

Break glass that nobody tested.

Signature: the outage is bad enough that someone reaches for the break glass account, and it turns out
the password was rotated eight months ago and never written down anywhere reachable, or the account was
swept up in a "clean up old IAM users" pass because nobody remembered what it was for.
Break glass that isn't exercised is documentation, not access. If you've never actually logged in with it,
you don't have it.

Bastion down.

Signature: every path to production goes through one jump host, and that jump host is unreachable, patch that didn't come back up clean, disk full, the VM itself got terminated by an over eager cleanup
script. There is no privileged path left because there was only ever one.
This is the "permanent tax" of the classic bastion pattern made concrete: it's a single point of failure
for the ability to operate, not just a security control. See./lessons/L04 the access layer.md for why identity aware proxies
reduce but don't eliminate this, they still have an availability story you have to actually check.

MFA device lost.

Signature: the on call engineer's phone is dead, lost, or the authenticator app's TOTP seed lived on a
device that just got wiped. SSO won't complete. Every downstream JIT and short lived cred flow is gated on
that SSO login, so the person who's supposed to fix the incident can't authenticate at all.
The identity layer is a dependency of everything above it, see./lessons/L03 identity before access.md. MFA recovery needs its
own tested, out of band procedure, not "call IT and hope."

SSO outage blocking all access.

Signature: the identity provider itself, Okta, Entra, whatever, is down or degraded. Every access
path that correctly requires SSO (which is most of them, on purpose) is now unreachable, including the
paths you'd use to investigate why the identity provider is down.
This is the sharpest version of "the access layer is a single seam", when that seam's dependency fails,
everything downstream fails with it. Break glass exists specifically for this case: independently
credentialed, no SSO dependency (see./lessons/L06 jit and break glass.md).

A service account with standing prod access nobody remembers.

Signature: an access review turns up a service principal, API key, or CI credential with broad,
long lived production permissions, and nobody on the current team can say what created it, what still uses
it, or whether it's safe to revoke. Revoking it might break a nightly job; leaving it is a standing
liability with no owner.
This is what "long lived cloud access keys are a compliance liability" looks like in practice, the risk
isn't theoretical, it's a specific credential sitting there that someone now has to investigate before
touching. See./lessons/L05 short lived everything.md.

An audit log with a gap.

Signature: you go to answer "who touched production at 03:00" and the session recording or auth log
trail has a hole, log shipping was down for a window, the bastion's local logs rotated before they shipped
off box, or the tool that should have recorded the session simply didn't for that protocol.
A gap in the audit trail during the exact window under investigation reads, to anyone reviewing it later,
indistinguishable from "this was hidden." Intent doesn't matter once the gap exists, see./lessons/L08 audit attribution proof.md.

A credential found in a repo.

Signature: a grep, a secret scanner alert, or a while debugging something unrelated turns
up a production database URL, an API key, or an SSH private key committed, sometimes years ago, sometimes
in a branch that was never merged, sometimes in a commit that was later "removed" but is still in history.
This is a secrets management incident more than an access discipline one, full response lives in./secrets management/ index.md, but it belongs on this list because
the access discipline question is unavoidable once you find it: what could that credential reach, and does
your access layer even make "committed prod credential" a survivable event (short lived creds, network
segmentation) or a fatal one (standing access, flat network)?

Triage sequence.

The first ten minutes when you cannot get in and something is burning.
Confirm it's actually an access problem, not an outage you're about to make worse. Is the service
down, or is it fine and you just can't reach your tooling? Don't start bypassing controls to fix
something that isn't broken.
Check the identity layer first, not the access layer. Can you complete SSO / MFA at all? If not,
every downstream step is blocked until this is resolved, stop investigating the bastion and go straight
to identity recovery or break glass.
Try the normal path once, cleanly. One clean attempt through the standard flow (SSO becomes JIT request becomes
short lived cert). Don't hammer it, a stressed retry loop against a rate limited auth provider is how
you turn an access delay into an account lockout.
If the normal path is down, go to break glass, deliberately, not by reflex. State out loud (or in
the incident channel) that you're invoking break glass and why. This is the one moment where speed and
audit are not in tension: invoking it loudly is the audit trail.
If break glass is also unavailable, that's now a second incident. Don't quietly route around it with
an ad hoc workaround (a forgotten local key, a console password someone remembers), that's exactly the
red flag pattern this guide exists to kill, and doing it under pressure is how it becomes permanent.
Once in, do the minimum to stop the bleeding, not the whole fix. You're on an emergency path with
elevated, probably unaudited in real time privilege. Mitigate, then get out, then do the real fix through
the normal path once it's back.
Log what you did as you do it, even roughly, command, timestamp, reasoning, because the automatic
session recording you rely on day to day may be exactly the thing that's degraded right now.
After the fire's out, immediately schedule the review, not "eventually," this week. See "the hard
ones" below for why access related root causes get skipped if you don't force this.

The tension you must plan for.

Security regimes fail closed, no path in without a positive grant. Incidents need speed, no waiting for
a form and an approver while revenue burns. These are not reconcilable by trying harder at both; they have
to be designed as two separate paths that don't compromise each other.

The wrong resolution is a standing back door: a shared password "just in case," a firewall rule that never
got closed, an emergency account with no MFA because "it needs to work when everything else is broken."
Every one of those feels reasonable the day it's created and is a permanent liability every day after,
because it's always available, not just during declared emergencies, it's a red flag from./lessons/L02 red flags catalogued.md wearing an incident response
costume.

The right resolution is break glass done honestly: a separate credential, independently issued (not gated
on the same SSO that might be down), attached to no routine workload, that alerts loudly the instant it's
used and gets reviewed after every single use, not audited quarterly, audited tomorrow. The alert and
the mandatory review are what let it stay fast without becoming a permanent hole: it's fast to use and
expensive to have used, which is exactly the asymmetry you want. Slow to use but cheap to ignore is what
regular access should feel like; fast to use but loud and reviewed is what break glass should feel like.
Detail on the shape of this in./lessons/L06 jit and break glass.md.

Two paths, deliberately separate: the fast one is loud and always reviewed, so it never quietly becomes permanent.

The hard ones.

The circular dependency: the tool you need to fix auth requires auth. The identity aware proxy is
misconfigured, and fixing its configuration requires logging into the box that runs it, through the very
proxy that's broken. This is why break glass access has to bypass the primary identity aware path entirely,
not just have a different looking front door on the same backend. If your break glass path shares
infrastructure with the thing it's meant to route around, it isn't actually a second path.

A rotated credential that broke a job nobody knew existed. You correctly kill a long lived credential
during a cleanup pass, and two days later a scheduled job, a nightly export, a partner integration, a
health check script someone wrote three years ago, starts failing silently or loudly, and nobody connects
it to the rotation until someone finally reads the error. The fix isn't "don't rotate", it's that rotation
needs a discovery step first: grep for the credential's usage across CI configs, cron/systemd timers, and
any service that might reference it, and give it a deprecation window with monitoring before the hard cutoff,
not a same day kill. This is a case where "short lived by default" (rung 5) and "nobody remembers what uses
this" (the standing service account red flag) collide, the fix for one exposes the debt of the other.

An access review that revealed standing access to a departed employee. Someone left months ago,
offboarding removed their SSO account, but a direct cloud IAM user, a database role, or an SSH key in
authorized keys on a box that predates the identity aware access layer was never tied to that SSO account
in the first place, so removing the human's login didn't remove the access. This is the concrete argument
for identity first design (rung 3): if every privileged path is provisioned through the identity system,
offboarding one identity actually revokes everything. If any path was provisioned by hand outside that
system, offboarding leaves it standing, and you only find out at the next audit, or never.

Investigating "who touched production?".

The test question a good access regime has to survive: who touched production at 03:00, and what did
they run? What "good evidence" looks like, concretely:
A named human, not a shared account. "The admin account" is not an answer. "jsmith, authenticated via
SSO with MFA at 02:58" is.
A session record you can replay or read, not just a login timestamp. Full command level logging (what
was typed) is stronger than connection level logging (that a connection happened); full terminal replay
(what appeared on screen) is stronger still where it's available.
A reason attached to the elevation, if the access was JIT, the written justification from the
activation request, not reconstructed after the fact from memory.
The evidence lives off the box that was accessed. If the only record of what happened on a
compromised or crashed host is on that host, you don't have an audit trail, you have a hope.

Real commands/queries that help when investigating, labeled by what they check:

If you're running Teleport, Boundary, Azure Bastion Premium, or similar, the equivalent evidence is the
session recording/audit event for that specific session ID, pull it by timestamp and principal, don't
grep raw storage. See./lessons/L08 audit attribution proof.md
for the tooling landscape and./tools.md for specifics.

False trails.
"The bastion/proxy log shows a connection, so we know what happened." A connection level log tells
you that a session opened, not what was typed or seen inside it. Don't stop at "someone connected", confirm you have command or session level detail before treating the question as answered.
"Nobody's SSO shows a login, so it wasn't a person." Check for standing service account or
break glass access too, those legitimately don't show up in normal SSO logs, and their absence there
isn't evidence of nothing happening.
"The credential was only used once, so it's probably fine." A single unexplained use of a
break glass or long lived credential is exactly the signal it exists to surface. One use with no matching
incident ticket or written reason is the finding, not something to wave off because it's "just once."
"We rotated the credential, so the incident is contained." Rotation stops future use of that
credential. It says nothing about what was already accessed, copied, or changed with it before rotation, don't let "we fixed the leak" substitute for "we checked what the leak touched."
"It's on the bastion, so it must be logged." Bolted on logging is exactly the anti pattern rung 4
names, confirm the specific session and protocol you're investigating actually landed in the log, don't
assume the box's general reputation for logging covers it.

When to stop and escalate.
You're about to invoke break glass and you're not sure it's warranted, pause and ask whether the normal
path really failed, not whether it's merely inconvenient right now. Break glass invoked out of impatience
erodes the signal for the time it's invoked out of necessity.
You find a credential in a repo, in history, or in a config file, this is a secrets incident first;
follow./secrets management/ index.md's response, and only come back
here for the access blast radius question once containment is underway.
An access review turns up standing access you can't explain (a departed employee, an unowned service
account, a role nobody remembers granting), don't quietly revoke it solo if it's shared infrastructure;
flag it, confirm nothing production critical depends on it, then remove it with a witness or a second
approver.
You're at the point of writing a new standing exception "just for now" to get past a broken control, stop. That's the moment described above where a fast, honest break glass path is the answer, not a
permanent hole. If you don't have that path yet, that gap is itself the finding to bring back to./lessons/L10 designing the regime.md.
The investigation reaches a genuine audit gap, a window with no session record at all, where anyone
reviewing it later cannot distinguish "the logging failed" from "this was hidden." Escalate rather than
quietly noting it and moving on; a gap like that needs to be disclosed, not just discovered.

See also./lessons/L02 red flags catalogued.md, the red flags this file's failures are the incident time version of./lessons/L04 the access layer.md, bastion/proxy availability tradeoffs./lessons/L06 jit and break glass.md, how to design break glass correctly./lessons/L08 audit attribution proof.md, what good audit evidence requires./lessons/L10 designing the regime.md, closing gaps this file surfaces./incident response/ index.md, general incident process this file plugs into./secrets management/ index.md, response for a leaked credential itself


Part 16. Tools.

Tools of Production Access Discipline.

This is the toolbox that hardens the path to production, not the app running there. It maps onto the lesson
spine: L04 covers the seam (bastions vs. identity aware proxies), L05
covers ephemeral credentials, L06 covers just in time elevation, L07
covers network segmentation, L08 covers audit and recording, and L09
covers routing around standing access entirely. This page is the reference you come back to once you know the
shape of the problem, for the conceptual map, start at concepts.md.

For where secrets live once you're authorized to read them, see secrets management.
This page is about the road to the vault, not the vault.

Toolbox at a glance.

The core tools, deeply.

OpenSSH + certificate authorities.

Plain OpenSSH with authorized keys is what most solo engineers run, Ben included. It doesn't fail because SSH is
weak, it fails because a public key dropped into a file is a standing credential with no expiry, no per session
identity, and no clean way to revoke it once it's copied to a second machine. An SSH CA flips the model: the server
trusts a Certificate Authority instead of a list of keys, and a human requests a cert (typically valid 15 minutes
to 8 hours) after authenticating via SSO/MFA. The cert expires on its own. Offboarding someone is a non event, you didn't hand them a key to begin with, so there's nothing to hunt down and delete.

Options that issue these certs: Vault's SSH secrets engine, Smallstep's, or Teleport's built in CA (see
below). All three follow the same shape, authenticate once centrally, get a short lived cert, connect, it dies on
its own.
Power move: an offboarded engineer's access is already gone the moment their SSO account is disabled, you
never touch a server.
Blind spot: someone has to run and protect the CA itself. If the CA's signing key leaks, every cert it ever
issued (and could issue) is suspect, the CA is now the single point of failure you traded key sprawl for.

AWS Systems Manager Session Manager.

SSM Session Manager gives you a shell into an EC2 instance with no open inbound port at all, no port 22, no
bastion in front of it. The agent on the instance calls out to AWS, IAM decides who's allowed, and the session
is logged to CloudTrail. It's the AWS native answer to "how do I reach a box without a jump host."
Power move: closing inbound SSH entirely on every instance in the fleet and still being able to get a shell,
gated purely by IAM policy.
Blind spot: it's AWS only. The moment you have a box outside AWS, a droplet, an on prem server, another
cloud, this tool has nothing to say about it, and teams that lean on it exclusively end up with a second,
inconsistent access story for everything non AWS.

Azure Bastion + Entra PIM.

Azure Bastion is jump host as a service: RDP/SSH into Azure VMs through the browser or a native client, without
giving those VMs public IPs. On its own it's still "a hop through a trusted host", the improvement Azure made is
the Premium SKU, which adds native session recording (video/terminal capture landing in a storage account),
answering the "bolted on audit logging" complaint without you standing up separate tooling.

Entra Privileged Identity Management (PIM) is the JIT half: instead of a standing admin role, a user holds an
eligible role and activates it for a bounded window, MFA, a typed justification, optionally an approver, then
auto expiry. This needs Entra ID P2 licensing, which is a real adoption blocker for smaller Azure tenants, budget for it before promising PIM to a team that doesn't already have P2.
Power move: Premium's native recording means audit and access brokering live in the same product instead of
being duct taped together.
Blind spot: it's still fundamentally a bastion, a hop through a shared host, plus a licensing gate (P2) that
a lot of orgs discover only after they've already committed to the plan.

Teleport.

Teleport is the closest thing to a single vendor answer to this entire guide: an identity aware proxy in front of
SSH, Kubernetes, databases, RDP, and web apps, built on the BeyondCorp model where all traffic, not just some, routes through the proxy. It issues short lived certs instead of static keys (so it doubles as your SSH CA), and it
gives you unified session recording and command level audit logs across every protocol in one place, instead of a
different log format per tool.
Power move: one access control and audit story across SSH, K8s, DB, and web, no protocol specific tooling
to reconcile during an incident review.
Blind spot: it's a platform, not a patch. Standing it up, keeping it patched, and understanding its own
failure modes is real ongoing work, proportionate for a team with several services and several engineers, not
for Ben's single droplet today.

HashiCorp Boundary.

Boundary is the open source, do it yourself version of the same idea: a session broker that authenticates and
authorizes per connection rather than granting network level trust. Its natural partner is Vault, Vault issues a
dynamic, short lived credential for the target (a DB password, a cloud token), and Boundary brokers the session
that uses it. The combination means there's often no long lived secret sitting anywhere to leak in the first place.
Power move: paired with Vault, there's frequently nothing standing to audit leak, the credential is
minted per session and dies with it.
Blind spot: less turnkey than Teleport on session replay/recording out of the box, you're assembling a
system from two open source pieces rather than buying one integrated product, which is more control and more
operational surface at the same time.

Cloudflare Access / WARP.

Cloudflare Access is a clientless reverse proxy for web apps, put a login wall (SSO backed) in front of an
internal dashboard without a VPN. WARP is the client side half, extending the same identity aware model to non HTTP
traffic, SSH, RDP, databases, over Cloudflare's private network. cloudflared tunnels default to QUIC/HTTP3 now,
and Cloudflare Zero Trust generally runs cheaper per seat than the mesh VPN alternatives, which matters for a solo
dev or small team on a budget.
Power move: a tunnel means the droplet never has an inbound port open to the internet at all, Cloudflare's
edge is the only thing it dials out to.
Blind spot: no native session recording or command level audit trail, Access/WARP get you the identity aware
reach, not the proof of what happened once someone's in. Pair it with something else if audit is a
requirement, not just access control.

Tailscale SSH + ACLs.

Tailscale builds a WireGuard mesh where every device gets an identity, and ACLs (a JSON/HCL policy file) decide who
can reach what. Tailscale SSH (paid tier) goes further, it brokers the SSH session itself using tailnet identity,
so there's no authorized keys file to manage on either end. This is the tool Ben most plausibly already half uses,
and it's a strong fit for a solo dev or small team wanting identity based access without running a CA or a proxy
platform.
Power move: SSH access becomes an ACL entry, not a key on disk, revoking a device from the tailnet revokes
its SSH reach in the same motion.
Blind spot: no centralized command level audit log comparable to Teleport or Boundary, good for reach
control, thin for "prove what they ran at 3am."

Cloud IAM role assumption.

The pattern across AWS, Azure, and GCP in 2026 is the same: stop creating long lived IAM users/access keys, and
instead federate through SSO (AWS IAM Identity Center, Entra ID, Google Workspace) into temporary role
assumption. A long lived access key is now treated as a compliance liability, not just a risk, it's a static
target that outlives the reason it was created. AWS's own guidance is that non federated IAM users are acceptable
only for break glass, tools that genuinely require static keys, or workloads that can't assume roles, everything
else should go through federation.
Power move: "who still has a standing key to this account?" becomes "nobody, by default", every session is
freshly assumed and expires.
Blind spot: legacy tools and scripts that were written assuming a static AWS ACCESS KEY ID will break or
need wrapping, migrating off long lived keys is real refactoring work, not a config flag.

Secret managers as credential brokers.

A secrets manager (Vault, AWS Secrets Manager, Doppler, etc.) is covered in depth in
secrets management for storage. The access layer angle here is narrower:
used well, the secret manager doesn't hand out the production DB password at all, it issues a dynamic,
short lived credential scoped to one session, the same way an SSH CA issues a short lived cert. The human never
holds the long lived secret; they hold a broker issued token that expires.
Power move: a leaked session credential is worthless an hour later, there's no "rotate the password
everywhere it was copied" scramble because it was never a durable password.
Blind spot: this only works if every consumer actually requests fresh credentials instead of caching one, a script that grabs a dynamic credential once and holds it for a week has quietly reinvented the static secret.

Session recording / audit tooling.

Teleport and Boundary bundle this in; Azure Bastion Premium adds it as a paid SKU; and there's a wider open source
field, Guacamole, JumpServer, Pomerium, Warpgate, Bastillion, each doing some version of terminal replay,
command logging, or connection level audit events. No single tool here is declared a winner in current practice;
which one fits depends on protocol mix and what you're already running.
Power move: when someone senior asks "who touched prod at 3am and what did they run," the honest answer
is a query, not a shrug.
Blind spot: recording without shipping the logs off box is nearly as bad as no recording, if the only
copy lives on the box that got compromised, it's gone or untrusted exactly when you need it. See
L08 for the off box requirement.

Read replica and query proxy paths.

For human database access specifically, the safe pattern is routing investigation to a read replica, never
the primary, and doing it through a read only console with a short statement timeout (roughly 15 seconds is a
commonly cited figure) so a runaway query can't take the replica down either. RDS Proxy and similar connection
proxies do the analogous job for application traffic, pooling and gating connections so nothing gets a raw,
durable credential straight to the primary.
Power move: "I just need to look at the data" stops requiring primary DB write path access at all, a
read only replica console satisfies almost every ad hoc investigation.
Blind spot: replicas lag, and they can't reproduce write path bugs, for anything involving a write, this
path is honestly insufficient and you need a different, more deliberate route (see
L09 on runbooks and pipeline mediated writes).

Choosing under pressure.

You need to reach production right now. What's the sanctioned path?

The only two branches that end in a human touching prod directly (G and I) are bounded, logged, and expire on their own.

Rules of thumb for picking among the tools above once you're on a legitimate branch:
AWS only fleet, no multi cloud ambition becomes SSM Session Manager for shells, Identity Center for role assumption.
Azure only fleet, already paying for Entra P2 becomes Bastion Premium + PIM.
Mixed protocols (SSH + K8s + DB + web), team growing past a handful of engineers becomes Teleport, or Boundary if
you're already committed to Vault.
Solo dev or small team, budget conscious, already using Cloudflare or want a mesh becomes Cloudflare Access/WARP or
Tailscale SSH, cheap, fast to adopt, thinner on audit than the platform options.
Anything touching the primary DB for a human "just checking" becomes read replica, always, regardless of which
access layer tool got you there.

Setup that pays rent.

What Ben can configure once, this week, on the droplet + Cloudflare + Tailscale stack he already runs, each of
these is the kind of seam the source teaching means by "lock and key around the access layer, you're safe for
years."

1. Close inbound SSH on the droplet; reach it only via Tailscale.

2. Enable Tailscale SSH instead of managing keys by hand.

3. Kill root/password login; confirm sudo lands in the auth log under a name.

4. Bind the database to localhost/private networking only, and prove it from outside.

5. Ship auth and sudo logs off box so a compromised droplet can't erase its own history.

6. Route the Cloudflare tunnel through named config instead of an ad hoc quick tunnel.

7. Set up a break glass path that's separate from daily identity.

For a solo setup this is simple and cheap: a second, independently credentialed way in (a hardware key held
offline, or a separate account with no SSO linkage) that you only ever use if Tailscale/Cloudflare/SSO itself is
the thing that's broken, and that pings you (ntfy, a webhook) the moment it's used, so "break glass" never
happens silently. See tailscale for tailnet specific hardening and
networking for the general segmentation background this setup leans on.

See also././secrets management/ index.md, where credentials live once you're authorized to read them././environments/ index.md, what "production" means as an environment, distinct from how you reach it././processes/safe change/ index.md, changing production safely once you're there././threat modeling/ index.md, reasoning about what an attacker does with a compromised access path././networking/ index.md, segmentation and private networking fundamentals behind L07././tailscale/ index.md, deeper Tailscale ACL and mesh networking detail./concepts.md, the conceptual map this toolbox implements./lessons/L04 the access layer.md, bastions vs. identity aware proxies, worked in full./lessons/L07 network level defence.md, the segmentation half of this toolbox


Part 17. Dictionary.

Dictionary, Production Access Discipline.

Every term this guide uses, in one place. This dictionary is about the human path to production, who can
reach it, through what, proven how, and what it costs to get wrong. It does not re teach storing secrets (see
secrets management), what environments are (see
environments), how to change things safely once you're in
(see processes/safe change), threat modeling
(see threat modeling), general networking
(see networking), or Tailscale mechanics specifically
(see tailscale).

Where a term names a habit that marks an unmanaged access regime, it is flagged RED FLAG, not "be more
careful," a structural problem with a structural fix, covered in L02.

Identity & Accounts.

Account lifecycle.

The full span of an identity's existence: provisioned, granted roles, used, and, the part everyone forgets, deprovisioned. It exists so that access maps to a person's actual employment status, not to whether anyone
remembered to clean up. The common mistake is treating provisioning as the whole job and offboarding as an
afterthought; a regime is only as good as its worst maintained offboarding step.

Attribution.

The property that every privileged action can be traced to one named human being, not to a role, a team, or a
shared login. It is the entire point of identity based access, without it, "who touched production at 03:00" has
no answer. People get this wrong by conflating attribution with logging: a log line that says "admin" logged in
proves nothing if five people share the admin password.

Authentication.

Proving who you are, a password, an MFA prompt, a certificate. It answers identity, not permission. The mistake
is treating strong authentication as sufficient on its own: a perfectly authenticated session on a shared account
still can't answer "who did this," because authentication proved the credential, not the person holding it that day.

Authorization.

Deciding what an already authenticated identity is allowed to do. It's a separate axis from authentication and
must be evaluated per action, not once at login, a common mistake is granting broad standing authorization at
the door and never re checking it for the rest of the session.

Break glass account.

See Break glass account under Elevation & Approval, cross referenced here because it's
also an identity concept: a deliberately separate, independently credentialed identity for the case where the
normal identity system itself is down.

Federated identity.

An identity that lives in one system (your SSO/IdP) and is trusted by many downstream systems, instead of a
separate username/password per system. It's what makes SSO possible and what makes offboarding a single action, disable one identity, lose access everywhere. The mistake is federating everything except the one legacy system
that "doesn't support SSO," which quietly becomes the weakest link.

Human identity.

An account that represents one specific person, as opposed to a service account or workload identity representing
a piece of software. Every privileged human action should trace to one of these. Conflating human and service
identities, a person authenticating "as" a service account to get broader access, destroys attribution.

Identity provider (IdP).

The system of record for who someone is, Okta, Entra ID, Google Workspace, etc., that other systems federate
trust to via SSO. It's the single front door everything else should route through. The mistake is standing up
access paths that bypass the IdP "just this once," which is how shared accounts get created in the first place.

Least privilege.

Granting an identity only the access it needs for its current task, not the broadest role that would cover every
future one. It bounds blast radius before anything goes wrong, rather than relying on people to be careful after
the fact. The common failure is granting admin "to save time" and never revisiting it.

MFA (multi factor authentication).

A second proof of identity beyond a password, a hardware key, an authenticator app, a push prompt, required
before authentication succeeds. It's the cheapest large reduction in credential theft risk available and should be
mandatory for anything privileged, not optional for anyone. The mistake is treating MFA as covering login only and
skipping it on step up moments like elevation or break glass activation.

Named account.

An account tied to one specific human, as opposed to a generic or role based login ("admin", "deploy user"). It's
the prerequisite for attribution. RED FLAG if any account with production access isn't traceable to exactly
one person.

Offboarding.

Revoking every credential, role, and standing session a departing person held. The test of a good access regime is
whether offboarding is a single click (disable the federated identity) or a scavenger hunt across a dozen systems
for keys and tokens that were never centrally tracked. Long lived local credentials are what turn offboarding into
a scavenger hunt.

Root account.

The account with unrestricted control over a system or cloud account, root on a Linux box, the root user in an
AWS account. It should almost never be used directly for day to day work; it exists as a fallback, not a daily
driver. RED FLAG: routine work performed as root instead of through a named account with sudo.

Service account.

A non human identity used by an automated process, a deploy pipeline, a monitoring agent, to authenticate to
other systems. It's for machine to machine access, not for a human to "borrow" when their own access is inconvenient.
The mistake is a person using a service account's credentials to get around a personal access restriction, which
erases attribution.

Shared account.

RED FLAG. One login used by multiple people, "the admin account," "the deploy user everyone knows the
password to." It feels efficient and low friction; it actually means no individual action is attributable, the
credential can't be revoked for one person without breaking it for everyone, and it silently outlives every
person who ever had the password, including people who left the company. The structural fix is a named account
per person plus SSO, not a stricter policy about who's "allowed" to use the shared one.

Single sign on (SSO).

Authenticating once against a central identity provider and using that session to access many downstream systems,
instead of maintaining separate credentials per system. It's the practical foundation everything else in this
guide sits on: revoke the SSO identity and every downstream access path closes at once. The mistake is assuming
SSO alone is "zero trust", SSO establishes identity, not per request authorization or session brokering.

Sudo.

The mechanism for a named user to run a privileged command under their own login, rather than logging in as root.
It exists so elevated actions still land in the audit log under a real name. The thing to verify, not assume: that
sudo actions actually show up in the auth log attributed to the person, not just as an anonymous "root" entry.

Workload identity.

An identity assumed by running code, a pod, a function, a VM, rather than by a human or a static service account
key, typically issued short lived credentials automatically by the platform. It's the machine identity equivalent
of short lived everything (see L05): no static secret sitting in
config, no key to rotate by hand. The mistake is falling back to a long lived static key "because it's easier to
set up" once, and never migrating off it.

The Access Layer.

Access broker / access plane.

A system that sits between a human and the resource they want to reach, making a per connection decision about
identity and authorization rather than granting a standing network path. Teleport, Boundary, and Cloudflare Access
are all instances of this pattern. It's the structural answer to "how do I stop SSH ing straight into prod": the
human never gets a direct path, only a brokered one.

Agent based access.

An access model where a lightweight agent runs on the target host and receives connections only from an
authenticated control plane, AWS Systems Manager Session Manager works this way, so the host needs no open
inbound port at all. It's for closing inbound SSH/RDP entirely rather than merely restricting who can use it. The
limit worth knowing: it ties you fairly tightly to one cloud's control plane.

AWS Systems Manager Session Manager.

AWS native agent based access to EC2 instances with no open inbound ports required and integration into IAM and
CloudTrail logging. Strong choice if you're all in on AWS; a poor fit for multi cloud or hybrid estates since it
doesn't extend past AWS managed compute.

Azure Bastion.

Managed jump host as a service for RDP/SSH into Azure VMs without giving those VMs a public IP. The Premium SKU
adds native session recording to a storage account, which matters because it's Microsoft's answer to the
bolted on logging problem: build recording into the managed service rather than requiring a separate tool. It's
still architecturally a bastion, a single hardened hop, just a managed one.

Bastion host.

A single hardened server that all administrative traffic passes through on its way to private resources, the
classic jump box. RED FLAG in its unmanaged form: it proves traffic passed through a host, not who did what
inside it, and it carries a permanent tax of patching, key rotation, bolted on session logging, and untested
failover. Modern identity aware alternatives (Teleport, Boundary, Cloudflare Access, Tailscale SSH) replace the
network hop with a per identity brokered session. See L04.

Boundary (HashiCorp).

Open source identity based session broker that authorizes and brokers connections to infrastructure without
exposing a standing network path, commonly paired with Vault so the session carries a dynamically issued,
short lived credential rather than a static one. It's lighter weight than Teleport and DIY composable; it doesn't
ship the same turnkey session replay UI out of the box.

Clientless access.

Access brokered through a browser or reverse proxy with no agent or VPN client installed on the user's device, Cloudflare Access for web apps is the canonical example. It's for reducing what has to be installed and trusted on
an end user machine. It generally covers HTTP(S) only; non HTTP protocols (raw SSH, databases) need a client like
WARP or an SSH aware proxy instead.

Cloudflare Access.

Zero trust reverse proxy access control for web applications: a request hits Cloudflare's edge, gets
authenticated against your identity provider, and is authorized per app before ever reaching the origin. It's for
gating internal web tools without a VPN. It doesn't natively broker raw SSH/DB sessions, that's what WARP is for.

Cloudflare Tunnel (cloudflared).

An outbound only tunnel daemon that exposes an internal service to Cloudflare's edge without opening any inbound
port on the host. It's how you put a droplet's services behind Access/WARP without ever exposing the droplet's own
IP. The worked example in L04 uses exactly this to close SSH port 22.

Identity aware proxy (IAP).

The general pattern all the current access layer tools implement: authorize and broker each connection based on
who the user is right now, not based on which network segment their packet arrived from. It's the replacement for
"if you're on the VPN, you're trusted." The mistake is standing one up and still leaving a second, older path (a
bastion, a direct port) open behind it, the new control only helps if the old path is actually closed.

Jump host.

Synonym for bastion host in most usage, a host you hop through to reach another. See Bastion host
for the tradeoffs.

Reverse tunnel.

A connection initiated outbound from the private resource to a public broker, which then routes inbound traffic
back through it, the mechanism behind cloudflared and Teleport's proxy model. It's for reaching a private host
without opening any inbound port on that host at all, which is why it replaces "open port 22 to the world" rather
than just restricting who can hit it.

Tailscale SSH.

SSH access brokered by Tailscale's control plane over a WireGuard mesh network (a "tailnet"), gated by ACLs rather
than by distributing and managing authorized keys files. It's a practical single engineer scale answer to
identity based SSH: join the tailnet, get an ACL rule, connect, no key management. See
tailscale for the networking mechanics.

Teleport.

An identity based access proxy covering SSH, Kubernetes, databases, RDP, and internal web apps behind one control
plane. It issues short lived certificates instead of static keys, replaces a VPN perimeter with identity aware
reverse tunnels, and unifies session recording and command level audit logging across every protocol it fronts.
The most complete single vendor option as of this writing; still a vendor lock in decision worth making
deliberately.

WARP (Cloudflare).

The client side component of Cloudflare's zero trust stack, extending Access style per identity authorization to
non HTTP protocols, SSH, RDP, VNC, raw database connections. It's paired with Cloudflare Access when clientless
web only coverage isn't enough.

Zero trust network access (ZTNA).

The umbrella term for "authorize per request based on identity and device posture, never on network location
alone." It's the philosophy the access layer tools implement; it is not itself a product. The honest caveat worth
keeping (see L07): many real world "zero trust" rollouts still smuggle
in network trust zones and VPN like re authentication, so the label alone proves nothing, check what the
implementation actually does.

Credentials & Lifetime.

API key.

A static bearer credential used to authenticate to a service's API. Long lived by default in most systems and
therefore subject to the same red flags as any static key, see Static key. Preferred replacement
where the provider supports it: session bound or short TTL tokens issued through federated auth.

authorized keys file.

A per server list of SSH public keys allowed to log in, the traditional way SSH access has been managed for
decades. It scales fine for a handful of servers and a handful of people; past roughly 15 20 engineers or more than
a few hosts it stops scaling, keys accumulate, nobody remembers to remove a departed engineer's key from every
host, and there's no central revocation. RED FLAG at scale: an authorized keys file nobody has audited
recently. The replacement is an SSH certificate authority issuing short lived certs. See
L05.

Certificate authority (SSH CA).

A central authority (Vault's SSH secrets engine, Teleport, step ca, etc.) that servers are configured to trust; a
user authenticates once via SSO/MFA and receives a certificate signed by the CA, valid for a short window (often
15 minutes to 8 hours), instead of a permanent key distributed to every server. It's for making
"who still has access" answerable as "nobody, by default", access expires on its own instead of requiring active
revocation.

Credential sprawl.

The accumulation of many static credentials, API keys, SSH keys, tokens, across systems and people over time,
with no single inventory of what exists or who holds it. It's the natural end state of never migrating to
short lived credentials. The fix isn't a bigger spreadsheet; it's removing the standing credentials that make the
sprawl possible.

Dynamic secrets.

Credentials generated on demand by a broker (canonically HashiCorp Vault's secrets engines) for the exact duration
of a session, then automatically revoked, a database password minted for one query session and expired after,
rather than a shared connection string that never changes. It's the credential lifetime half of what Boundary
pairs with for session brokering.

Ephemeral credential.

The general category: any credential that is issued for a bounded window and expires automatically rather than
requiring manual revocation. Short lived SSH certificates, dynamic database secrets, and session bound cloud role
assumptions are all instances of this. It's the target state this whole section is pushing toward, see
L05.

Key distribution.

The operational work of getting a credential (an SSH public key, an API key) onto every system that needs to
trust it. It's the hidden cost that makes static key regimes expensive to maintain and expensive to revoke, a CA
model removes key distribution entirely because trust is in the CA, not in per host key files.

Long lived credential.

RED FLAG. Any credential, an access key, a token, an SSH key, with no expiry or an expiry measured in
months/years. It feels convenient because it never needs refreshing; it's exactly what an attacker wants to steal,
because it keeps working long after the legitimate need for it has passed, and it's now treated as a compliance
liability in its own right, not just a risk. The structural fix is short TTLs plus JIT elevation, not "rotate it
more often by hand."

Offboarding non event.

The design goal for credential lifetime: when someone leaves, there is nothing left to manually revoke because
nothing they held outlives a short TTL or a disabled SSO identity. It's the practical payoff of moving off static,
long lived credentials.

Personal access token (PAT).

A long lived, user scoped API token (common in GitHub, GitLab, and similar tools) that authenticates as a person
without going through SSO/MFA per use. RED FLAG when scoped broadly and left to sit indefinitely, it's a
static credential wearing a friendlier name, and it inherits every problem a long lived credential has.

Rotation.

Periodically replacing a credential with a new one. It's a mitigation for static credentials, not a substitute for
making them short lived by design, rotating a key every 90 days still leaves a 90 day static key window; issuing
a certificate with a 1 hour TTL removes the window almost entirely.

Secrets engine.

A component (e.g., Vault's SSH or database secrets engines) that generates dynamic, short lived credentials on
request rather than storing and handing back static ones. It's the mechanism behind "dynamic secrets" above, distinct from a secrets store, which just holds static values securely (see
secrets management for that adjacent concern).

Session bound credential.

A credential valid only for the duration of one active session, role assumption tied to a broker's session, a
database credential minted for one connection, rather than reusable across sessions. It's what makes "who still
has access after they log out" a non question.

Short lived certificate.

A cryptographic credential (an SSH cert, a role assumption token) with a TTL measured in minutes to hours, issued
by a CA or broker after identity verification. It's the concrete mechanism that replaces static
authorized keys entries and long lived API keys across this whole guide.

Static key.

RED FLAG in general. Any fixed, non expiring credential, an SSH private key with no CA behind it, a cloud
access key pair, a hardcoded API token. Described bluntly in current guidance as the most widely used and least
managed credential class in infrastructure: easy to create, easy to forget about, and impossible to revoke
per person once it's been copied anywhere. The fix is moving to certificate/token issuance with a short TTL.

TTL (time to live).

The duration for which an issued credential or session remains valid before it automatically expires. It's the
single number that determines whether a leaked credential is a five minute problem or a permanent one. Shorter is
safer and less convenient; the right value is a deliberate tradeoff, not zero and not "forever."

Vault (HashiCorp Vault).

A secrets and dynamic credential broker: stores static secrets securely and, more relevantly here, issues
short lived dynamic credentials (SSH certs, database passwords, cloud role credentials) on request. Frequently
paired with Boundary, which brokers the session while Vault issues what the session authenticates with. Storing
secrets in Vault is secrets management territory; issuing ephemeral access
credentials from it is this guide's concern.

Elevation & Approval.

Activation window.

The bounded time period, set at approval, during which an elevated role is actually usable before it
auto expires, the practical unit JIT systems operate on (Entra PIM, AWS temporary elevated access). Shorter
windows shrink the blast radius of any single elevation.

Approval workflow.

An optional step in a JIT elevation flow requiring a second party to approve a request before it takes effect,
layered on top of MFA and written justification. It's for actions sensitive enough to want a second set of eyes,
not for every elevation, over applying approval gates to routine work is how JIT gets worked around instead of
used.

Auto expiry.

The property that an elevated privilege or credential reverts to inactive on its own, without anyone remembering
to revoke it. It's the thing that makes JIT and short lived credentials actually safe in practice, since manual
revocation is the step that reliably gets skipped.

Break glass account (procedure).

An identity and procedure reserved for when the normal access system itself is unavailable, the SSO provider is
down, the access broker is unreachable. Done right, it's independently credentialed (no SSO dependency), attached
to no routine workloads, and configured to alert loudly the instant it's used, with a mandatory after the fact
review. RED FLAG if a break glass account is quietly reused for convenience rather than genuine emergencies,
or if its use doesn't trigger an alert.

Eligible role.

A privileged role a person is entitled to activate but does not hold by default, the core idea behind Entra PIM
and AWS temporary elevated access. The person shows up in the system as "can become an admin," not "is an admin,"
until they explicitly activate it for a bounded window.

Entra Privileged Identity Management (PIM).

Microsoft Entra ID's JIT feature: administrative roles are assigned as "eligible," and a user activates one by
completing MFA, typing a justification, and optionally waiting on an approver, typically going live within
30 60 seconds and expiring automatically. Requires Entra ID P2 licensing, which is worth flagging honestly as a
real adoption blocker for smaller organizations rather than assuming it's free.

IAM Identity Center (AWS).

AWS's federated SSO layer for temporary, role based access to AWS accounts, positioned as the replacement for
long lived IAM users. Current guidance is direct: stop creating IAM users for human access, federate through
Identity Center instead, and reserve standalone IAM users for break glass or for tools that structurally require
static keys.

Just in time (JIT) access.

Granting elevated privilege only for a bounded window, requested with a written reason and (optionally) an
approver, then automatically expired, as opposed to holding standing privileged access at all times. The target
answer JIT is built to produce for "who currently has admin" is "nobody, until someone requests it." See
L06.

Justification (written reason).

The short, mandatory explanation a user provides when activating an eligible role or requesting elevated access.
It exists to make elevation events reviewable after the fact, a one line reason turns "someone had prod access
at 2am" into "someone had prod access at 2am to fix the outage in ticket number 482." Skipping this field or accepting
free text like "need access" defeats the point.

Privileged access management (PAM).

The general discipline and category of tooling (Teleport, Boundary, CyberArk, and others) covering identity based
brokered access, credential vaulting, JIT elevation, and session auditing together. It's the umbrella term for
most of what this guide teaches; individual products implement pieces of it differently.

Standing access.

RED FLAG. Privileged access held continuously, whether it's used today or not, a permanent admin role, an
always active production SSH key. It's the opposite of JIT: instead of "eligible, activate when needed," it's
"active by default, forever." Standing access is what a leaked credential or a compromised laptop actually gets to
exploit; the less of it exists, the smaller that exploit is.

Temporary elevated access.

AWS's general term (via Identity Center partner integrations) for a request/approve/auto revoke flow that grants
time bound elevated permissions in an AWS account. Functionally the AWS ecosystem instance of the JIT pattern
described generally above.

Network & Segmentation.

Bind to localhost / private interface.

Configuring a service (most importantly a database) to only accept connections from the local machine or a
private network interface, never from a public one. It's the single most concrete network hardening step an
individual engineer can take, see the worked example in
L07. RED FLAG: a production database with a public IP and an open
port, reachable from anywhere on the internet given the right credential.

Blast radius.

How much damage one compromised credential, host, or session can do. It's the central quantity this whole guide
is trying to shrink, every control in it (short TTLs, JIT, network segmentation) is really an argument about
reducing blast radius rather than an argument about any single tool. See
L01.

Closed port.

A network port with no listener reachable from outside, the state you want production's administrative ports
(22, database ports) to be in from the public internet, verified by actually trying to connect from outside, not
by assuming a firewall rule works.

Defense in depth.

Layering independent controls (network segmentation, identity checks, short lived credentials, monitoring) so that
a single failure, one leaked credential, one open port, isn't enough on its own to reach production. It's the
property that makes the difference between an incident and a catastrophe. The mistake is treating any one layer
(a VPN, an IAM policy) as sufficient on its own.

Egress control.

Restricting what a host or workload is allowed to call out to, not just what can call in. It's the question that
gets asked the night of an incident, "what could the compromised host reach outbound?", and is routinely skipped
during normal operation because it feels like it's beyond scope. See L07.

Lateral movement.

An attacker using access gained on one host or credential to reach further hosts or systems inside the same trust
zone. It's why "the VPN got you onto the network, and the network trusted everything on it" is dangerous, network
segmentation and per resource authorization exist specifically to block this path.

Network segmentation.

Dividing infrastructure into isolated zones so that reaching one part doesn't imply reaching another, a
compromised web server shouldn't have a network path to the production database. It's a companion control to
identity based access, not a replacement for it; see networking for the mechanics.

Private networking.

Running production resources (especially databases) on a network that has no route from the public internet at
all, reachable only through a private link, tunnel, or VPC peering. It's the precondition for "the database
should not be reachable from the internet, period" rather than "reachable but password protected."

Public IP exposure.

RED FLAG. A production resource, a database, an admin panel, an SSH daemon, assigned a public IP and
reachable directly from the internet. The credential in front of it may be strong; the exposure itself is the
mistake, because it puts every future credential leak or vulnerability one step from production instead of several.

Read replica.

A copy of a production database kept in sync for read only queries, used to route human ad hoc investigation and
analytics reads away from the primary. It's for protecting the primary's write path and reducing the blast radius
of a human running a slow or wrong query, not a substitute for authenticating and authorizing who gets to query
it. See L09.

Statement timeout.

A hard cap (commonly cited around 15 seconds for ad hoc read only investigation consoles) on how long a single
database query is allowed to run before it's killed. Paired with a read only, replica only console, it's a
concrete guardrail against a human's one off query taking down or degrading a production database.

Trust zone.

A boundary within which traffic or identities are treated as inherently trusted once inside it, the thing
classic VPN perimeters and, honestly, many "zero trust" rollouts still create even while claiming not to. Naming
where your trust zones actually are (not where the marketing says they aren't) is a precondition for defense in
depth actually working.

VPN perimeter.

RED FLAG as a sole control. The model where connecting to a VPN grants broad network access, after which
authorization is effectively "in or out." It's now considered obsolete as a primary access control, VPN
credentials are a common phishing and credential theft target, and once inside, lateral movement is often trivial.
The replacement is identity and device posture based per resource authorization (ZTNA), not a bigger VPN.

Zero trust.

See Zero trust network access (ZTNA) above.

Audit & Attribution.

Alerting on interactive login.

Firing a notification the moment someone opens an interactive session on a sensitive host or account, rather than
only reviewing logs after the fact. It's cheap to set up (even a webhook to a phone) and turns "we'll notice
eventually" into "we noticed in real time", see the break glass push notification pattern in
L06.

Auth log.

The system log recording every authentication event on a host, logins, sudo escalations, key usage. It's the
first place to check "was this attributable to a named person," and the thing worth verifying explicitly rather
than assuming: does sudo really land here under a real username, not just as anonymous root?

CloudTrail.

AWS's service level audit log of API calls and console actions across an account, including role assumptions and
break glass account usage. It's the evidence trail that makes AWS's break glass guidance ("no SSO dependency, but
alert loudly on any use") actually enforceable.

Command level logging.

Recording not just that a session happened but every command run inside it. It's a step beyond session recording
in searchability, you can grep command logs for "did anyone run " without replaying every terminal
session by hand. Teleport bundles this with session recording across SSH, Kubernetes, and database access.

EventBridge alert.

AWS's event routing service, commonly wired to fire on break glass account logins or sensitive role assumptions
picked up via CloudTrail. It's the concrete mechanism behind "alert loudly on any use" for AWS hosted break glass
accounts.

Immutable audit trail.

A log of privileged actions stored somewhere it cannot be edited or deleted by the same people whose actions it
records, typically shipped off box to a separate system. It's for surviving the scenario where the compromised or
misused account is the one that would otherwise have write access to its own log.

Off box logging.

Shipping authentication and command logs to a system separate from the host that generated them, so a compromised
or misbehaving host can't quietly erase its own evidence. It's a concrete, cheap step even at one engineer scale, see the droplet auth/sudo log shipping task in L08.

Periodic access review.

A recurring (commonly quarterly) exercise of actually looking at who holds what access and removing what's no
longer needed, not just generating a report that nobody acts on. The test of whether a review is real: does
anything actually get revoked as a result, or does the list just get re approved every quarter?

Session recording.

Capturing a full interactive session (terminal replay, or a graphical recording for RDP) for later playback,
supported natively by Teleport across protocols and by Azure Bastion Premium for RDP/SSH into Azure VMs. It answers
"what did they actually do" in a way a simple auth log line can't, at the cost of storage and, for some tools, a
separate recording pipeline to maintain.

Sudo log.

The specific log entries generated when a user escalates via sudo, ideally attributing the escalated command to
the real user who invoked it. Confirming this attribution actually works, rather than assuming it does, is
listed as a concrete practical step in L03.

Terminal replay.

A recorded interactive session played back exactly as it happened, keystroke by keystroke, the specific artifact
"session recording" produces for terminal based (SSH) sessions, as distinct from a video recording used for
graphical (RDP) sessions.

Operating Without Access.

Pipeline deploy.

Deploying to production exclusively through an automated pipeline that a human triggers or merges into, rather
than a human logging in and running deploy commands by hand. It's the concrete alternative to "I SSH in and pull
the latest code", the privileged action is encoded once in the pipeline instead of performed ad hoc by whoever's
on call. See cicd pipelines for the mechanics, and
L09 for converting a recurring SSH task into one.

RDS Proxy.

AWS's managed connection pooling proxy sitting in front of RDS databases, reducing the number of direct
connections (and therefore direct credentials) reaching the database instance itself. It's a service level
instance of the same principle behind read replicas and read only consoles for humans: fewer direct paths to the
primary.

Read only console.

An investigation tool (e.g., a psql console) deliberately pointed at a read replica, enforced read only, with a
short statement timeout, the standard safe pattern for letting a human actually look at production data without
giving them a raw credential to the writable primary. See Read replica and
Statement timeout.

Read/write split proxy.

An application or infrastructure level proxy that routes writes to a primary database and reads to a replica
automatically, often via environment variable detected endpoints. It's aimed more at services than at humans, but
rests on the same principle: no direct raw credential to the primary for anything that doesn't need to write.

Runbook.

A written, ideally scripted procedure for a specific operational task, designed so the privileged action it
encodes is correct and repeatable without requiring a human to freehand commands against production. It's what
lets "operate without standing access" actually work in practice, the runbook, not the engineer's memory, holds
the correct sequence.

Scripted operation.

A privileged action (a data fix, a config change) captured as a script that's reviewed once and then run through a
controlled path, rather than typed live against production. It converts a one off risky manual action into a
reviewable, repeatable artifact.

Support tooling (internal).

Purpose built internal tools that let support or ops staff accomplish a task (look up a user, reset a flag)
without needing raw production access at all. It's the highest rung of "operating without standing access", removing the reason to touch prod in the first place, rather than making touching it safer. See
L09.

Failure Modes & Red Flags.env with production values.

RED FLAG. A local file (or equivalent) on a developer's machine containing real production secrets, database URLs, API keys, usually there because it was copied once for convenience and never removed. It means a
laptop compromise is a production compromise. See secrets management for where
these values should live instead; this guide's concern is that they shouldn't be reachable from a personal machine
at all.

Bolted on session logging.

RED FLAG (anti pattern). Session logging added to a bastion after the fact via a wrapper script or shell
history capture, rather than built into the access path natively. It's fragile, easy to bypass, easy to forget
to maintain, which is exactly the gap identity aware proxies (Teleport's native recording, Azure Bastion
Premium) are built to close.

Direct SSH to prod.

RED FLAG. An engineer's laptop able to ssh straight into a production host, with no broker, no short lived
certificate, and no session recording in between. It's the single habit named most bluntly in this guide's source
teaching, "if you're SSH ing straight into prod, it's a red flag", because it collapses identity, network path,
and credential into one static, standing, unaudited hop. The fix is the whole access layer (see
L04), not a stricter SSH key policy.

Patching tax.

The ongoing maintenance burden of keeping a bastion host patched, since it's a single high value target that must
never fall behind. It's one of the "permanent tax" costs of the classic bastion pattern, alongside key rotation
and untested HA, a cost that doesn't exist in the same form once the bastion is replaced by a managed,
identity aware proxy.

Prod DB credentials on a laptop.

RED FLAG. A production database connection string or password stored in a developer's local config, shell
history, or notes app. Named explicitly in this guide's source teaching as a red flag on its own terms, the
credential doesn't need to be misused maliciously to be a problem; it only needs the laptop to be lost, stolen, or
compromised.

Undocumented workaround.

The predictable result of any access control that's slower than the task it's blocking: engineers route around it
quietly, and the workaround is neither logged nor reviewed. It's the reason the migration sequence in
L10 treats "arrives with a better way to work" as a requirement for
adoption, not a nice to have, a control that isn't adopted provides zero actual security regardless of how well
it's designed.

Unmonitored break glass account.

RED FLAG. A break glass account that exists but has no alerting wired to its use, or whose use is not
reviewed afterward. An unmonitored break glass path is functionally a second, quieter standing admin account, it defeats the entire point of keeping it separate. See
L06.

Untested HA (bastion).

RED FLAG. A bastion host whose failover or high availability setup has never actually been exercised, so
nobody knows whether losing it locks everyone out of production at the worst possible time. It's one of the
permanent costs the source teaching points at when it calls proper access layer hardening "the thing you do once
and benefit from for years", a bastion doesn't grant that benefit for free; it has to be kept working.
