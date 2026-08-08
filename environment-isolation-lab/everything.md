Environment Isolation Lab. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/high-level-lesson.md)
5. [Deployment Makes It Real](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L01-deployment-makes-it-real.md)
6. [Two Of Everything](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L02-two-of-everything.md)
7. [What Isolation Means](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L03-what-isolation-means.md)
8. [Trace The Data Flow](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L04-trace-the-data-flow.md)
9. [Trace The Access Chain](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L05-trace-the-access-chain.md)
10. [Secret Custody](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L06-secret-custody.md)
11. [The Deploy Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L07-the-deploy-pipeline.md)
12. [Checklists And Rollback](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L08-checklists-and-rollback.md)
13. [Prove It](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L09-prove-it.md)
14. [Scaling The Pattern](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/lessons/L10-scaling-the-pattern.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/dictionary.md)
18. [Checklists](https://github.com/benstrumeyer/Study-Guide/blob/main/environment-isolation-lab/checklists.md)


Part 1. Index.

Environment Isolation Lab.

This is a hands on lab, not a concepts course. By the end you will have built two genuinely isolated Cloudflare Workers deployments, real staging and real production, and be able to prove, with commands and transcripts, that there is no mechanism by which staging can touch production. Every rung produces something concrete: a deployed URL, a written inventory, a failed crossing attempt, a checklist, a rehearsed rollback, a signed attestation. The standard throughout is "no mechanism," not "we're careful."

The theory that sits underneath this lab, what environments are for, what deploy processes are supposed to guarantee, lives in./environments/ index.md and./processes/ index.md. Read those if you want the conceptual scaffolding; come here to actually build the thing and break it on purpose.

Cost, qualitatively: free tier Cloudflare Workers is enough for the whole lab, no card required for the core exercises. Time is the real cost: the early rungs are 30 60 minutes each, the middle rungs (data flow, access chain, secrets) run half a day apiece once you're doing the proof steps properly, and the adversarial pass in Rung 9 deserves an unhurried afternoon. This is not a lab you rush through in one sitting.

Start here./rubric.md, how each rung gets graded as done./concepts.md, the vocabulary and mental models this lab assumes./high level lesson.md, the one page version of the whole arc./dictionary.md, terms and Wrangler commands, defined once./tools.md, what you need installed and configured before Rung 1./debug.md, what to do when a rung won't cooperate./checklists.md, the reusable artifact this lab produces: pre deploy, deploy, post deploy, and rollback checklists you'll actually use again

The ladder.

Companion guides./environments/ index.md, the concept of environments this lab makes concrete./processes/ index.md, deploy process theory this lab exercises hands on./production access discipline/ index.md, the norms behind Rung 5's access chain trace./data custody/ index.md, the broader discipline behind Rung 4's data flow trace./dev tooling hygiene/ index.md, the Wrangler and CLI habits this lab depends on./secrets management/ index.md, the theory behind Rung 6's write only secret custody./cicd pipelines/ index.md, the pipeline patterns Rung 7 builds toward./release management/ index.md, versioning and promotion concepts behind Rung 7./zero downtime operations/ index.md, the operational discipline behind Rung 8's rollback./serverless architecture/ index.md, the Workers platform model this whole lab runs on


Part 2. Rubric.

Rubric, Environment Isolation Lab.

Ten levels. Each says what you can do unaided, what you cannot yet, and the behavioural observable, the
thing someone watching you work would actually see. This is a lab rubric, so almost every observable is an action taken
against a live deployment, not an explanation given at a whiteboard. The upper levels move from building your own
topology to assessing and designing someone else's, including reading an unfamiliar estate on day one of a job.

Self assess honestly: you are at the highest level where you can do everything listed, without looking it up mid task.

Level 1, Deployed something.

Can, unaided: Install Wrangler, authenticate, confirm which account you're pointed at, scaffold a Worker, run it
locally, deploy it, and hit the resulting URL from another device.
Cannot yet: Explain what changed about the code's risk profile the moment it got a URL.
Observable: Runs before deploying rather than after something goes wrong. Reads the URL Wrangler
prints and actually opens it.

Level 2, Two environments exist and one is named production.

Can, unaided: Configure an environment block, deploy to it, and articulate that this produces a physically separate
Worker named rather than a flag on one Worker. Declare in writing which URL is production and what
you've promised not to do to it.
Cannot yet: Say what would actually happen to production if staging went haywire, the answer is still "probably
nothing?" rather than a traced mechanism.
Observable: Treats the two deploy commands as different acts. Hesitates before typing, and the
hesitation is deliberate, not confusion.

Level 3, Has a coupling inventory.

Can, unaided: Enumerate the candidate wires between two environments from memory, account, credentials, data
stores, queues, caches, domain, config, pipeline, observability, third party dependencies, and state for each whether
it exists in a given setup. Distinguish a deployment boundary from a security boundary, and name what environment
blocks do not isolate (billing, quota, account level token surface, account settings).
Cannot yet: Prove any given entry is actually cut; the inventory is a list of intentions.
Observable: When shown a new setup, reaches for a list rather than an opinion. Says "separate accounts" without
prompting when someone claims env blocks give them a security boundary.

Level 4, Data flow traced and proven.

Can, unaided: Create separate storage resources per environment, declare bindings per environment knowing they are
non inheritable, and empirically demonstrate that a write on one side is invisible on the other, in both directions.
Point at each Worker and confirm log streams don't mix.
Cannot yet: Say who could change production, or what credential a deploy is riding on.
Observable: Catches the classic inheritance trap in someone else's config within a minute, a binding declared once
at top level with both environments assumed to inherit it. Produces a transcript of a failed cross environment read
rather than asserting isolation.

Level 5, Access chain written down and tested.

Can, unaided: Draw the full path from a human to a production change, including the DNS/zone route that bypasses the
Worker entirely. Mint a least privilege token scoped to the account and only the permission groups the deploy recipe
needs. Deliberately under scope a token, attempt a deploy, and read the refusal.
Cannot yet: Guarantee that credentials are stored and rotated well, the chain is mapped but its endpoints are still
sloppy.
Observable: Has personally seen a permission boundary refuse something. Asks "and who can change DNS?" as a reflex
when reviewing an access model, because that's the hop everyone forgets.

Level 6, Secret custody is real.

Can, unaided: Set distinct secrets per environment via the interactive flow, explain why the value is
never a CLI argument, and design around the fact that values cannot be read back, rotation is re put plus redeploy,
recovery is regeneration at the source. Distinguish vars (plaintext config) from secrets, and demonstrate a staging
credential being refused by a production dependency.
Cannot yet: Get secrets out of a human's hands and into a pipeline safely.
Observable: Never asks "can you show me the prod secret?", asks "can you re issue it?" Reacts to a shared credential
across environments as a boundary violation, not a convenience.

Level 7, Deploys through a pipeline, not a laptop.

Can, unaided: Build CI that deploys staging automatically and production behind a human gate, with environment scoped
credentials that provably cannot cross. Promote an immutable artifact, upload a version, deploy that specific version
id to staging, then the same id to production, rather than rebuilding per environment. Handle the fact that
version based deploys apply triggers separately.
Cannot yet: Recover confidently when the deploy goes wrong; the forward path is solid, the reverse is theoretical.
Observable: Has revoked or stopped using their own laptop's production deploy capability and did not quietly keep it
"just in case." Can point to the version id that is currently serving production.

Level 8, Rollback is a rehearsed button.

Can, unaided: Produce and use real pre deploy / deploy / post deploy / rollback checklists. Define the rollback
trigger before the deploy starts. Read what is currently serving and how traffic is split, and distinguish an instant
100% rollback from a percentage based gradual rollout. Has rolled back a real production deployment on purpose and
knows the wall clock time it took.
Cannot yet: Say with evidence that no mechanism connects the two environments, the operational story is strong, the
adversarial proof hasn't been done.
Observable: Writes the rollback trigger down before pressing deploy. When asked "how long does rollback take?",
gives a measured number rather than "should be quick."

Level 9, Proves isolation adversarially.

Can, unaided: Run a structured attack against their own boundary, cross environment reads and writes, credential
reuse, deploy token misuse, secret deletion and restore, and document each attempt failing with command and output.
Produce a dated isolation attestation listing every coupling, its elimination, its evidence, and the couplings
consciously accepted with reasons.
Cannot yet: Do this at estate scale, or transfer the judgement to a system they didn't build.
Observable: Tries to break their own work before anyone else does, and treats an untested control as an absent one.
Says "accepted, because X" about a residual risk rather than omitting it from the writeup.

Level 10, Designs and audits other people's topologies.

Can, unaided: Choose between separate accounts and separate projects for a real system and defend the tradeoff in
blast radius, quota, credential surface, and administrative cost. Express environments as a first class concept in IaC
so parity is enforced rather than checked. Extend the pattern to a system with a database, migrations, seed and
anonymized data, backup/restore, and a structural (not disciplinary) answer to "can staging read prod data?" Walk into
an unfamiliar estate on day one and, within an afternoon, produce a findings note: the three chains traced as far as
access allows, the couplings found, the ones that matter ranked, and a first remediation that is small enough to
actually happen.
Cannot yet, this is the top of this ladder; from here the work is organisational, not technical.
Observable: In an interview or on day one, asks the three chain questions, where does data flow, what's the path
from a human to a production change, who can read the secrets, and grades the answers without sounding like an
auditor. Notices the staging points at a prod replica arrangement immediately, and proposes a structural fix rather
than a rule about being careful.

Related ladders: environments for the conceptual model behind these levels,
production access discipline for levels 5 and 9,
secrets management for level 6,
release management and cicd pipelines for levels 7 8.


Part 3. Concepts.

Concepts, Environment Isolation Lab.

Isolation is a property you prove, not a belief you hold. The standard this lab holds is absolute and it is not
"we're careful": at the end there must be no mechanism by which staging can affect production. Not a policy, not a
convention, not a habit, no wire. Every rung here ends in something deployed, configured, traced, or attacked, because
the only honest way to know whether two environments are isolated is to enumerate every possible coupling and then go
kill them one at a time, in a real account, against real URLs. The exercise is deliberately small, two Cloudflare
Workers, two domains, one afternoon of setup, precisely so that the entire chain fits in one person's head. If you
cannot hold the whole thing at this scale, you certainly cannot hold it at work; and if you can, you now have a mental
template you can lay over any estate you inherit.

The three chains you trace and re trace at every rung are data flow (what reads and writes what), access control
(who and what can change each Worker), and secret custody (where credentials live, who can set them, who can read
them back). Everything else is detail. Code is code in GitHub; deployment is what makes it real, the moment a thing has
a URL, it has a blast radius, and the blast radius is the only unit of measurement that matters.

Theory companions, read alongside, not instead of. This guide makes you build it; those explain it:
environments (the conceptual model),
processes/environments and deploys (the process ladder),
release management,
cicd pipelines,
zero downtime operations,
secrets management,
production access discipline.

Rung 1, Beginner Deployment is what makes it real.

Cluster: Getting on the internet
Handle: Deploy one Worker to a real, reachable URL and hit it from a device that is not your laptop.

The gap between "it runs locally" and "it is on the internet" is not a gap in code, it is a gap in consequence. Local,
nobody can reach it, nothing you do costs anything, and mistakes are invisible. Deployed, a stranger's request can hit
your handler, your logs contain someone else's IP, and a bad push is visible to the world in the time it takes Wrangler
to finish. This rung is about crossing that line deliberately and noticing the feeling: install Wrangler, wrangler
loginwrangler whoami to confirm which account you are actually pointed at (this is the single most common
foot gun, deploying to the wrong account because you never checked), scaffold a Worker, to see it
locally, then and open the URL on your phone.

Two setup decisions you make on purpose rather than by habit. First, config format: Cloudflare currently recommends
wrangler.jsonc for new projects, noting that some newer Wrangler features will only be available to JSON config
projects, most tutorials you'll find still use wrangler.toml, which continues to work, so pick one knowingly and say
why in a comment. Second, don't hardcode a Wrangler version anywhere; run and record what you
actually have, because flags in this lab are version gated and the CLI moves fast. Free tier limits exist and are
generous enough for this entire lab, but they change, check the current pricing page rather than trusting a number
someone wrote down.

Rung 2, Novice Two of everything, and one of them is production.

Cluster: Making the boundary real
Handle: Deploy a second Worker at a second URL, declare one production in writing, and start treating it that way.

The important move here is not technical, it's the naming. The moment you call one of them production, you take on
every piece of friction that word implies: you don't push to it casually, you don't test against it, you don't debug on
it, and you don't reach for it when you're tired. Naming is a commitment, and this rung is where you make it explicitly, a line in the README that says which URL is production, what "production" means for this lab, and what you have
promised not to do to it.

Mechanically, the key fact is that Cloudflare Workers environments are not a soft config toggle. Declaring an
environment block ( in toml, or the env object in jsonc) causes Cloudflare to deploy a separate,
distinct Worker named, top level plus deploys a
Worker literally called. Separate script, separate URL, separate bindings, separate secrets,
separate logs. That is the physical substrate isolation will be built on, and it's why wrangler deploy env
productionwrangler deploy. Deploy both, list them in the dashboard, curl both, and confirm
with your own eyes that they are two objects and not one object with a flag.

One config, two physically separate deployed Workers, the boundary is real objects, not a flag.

Rung 3, Novice What isolation actually means.

Cluster: The standard
Handle: Write the coupling inventory, every possible shared thing between the two, and start crossing entries off with evidence.

Isolation is not a vibe, it's a list you have finished. Make the list on paper first, before touching anything: shared
account, shared credential or API token, shared data store (KV namespace, D1 database, R2 bucket, Durable Object),
shared queue, shared cache, shared domain or zone, shared config file, shared deploy pipeline, shared observability
sink, shared third party dependency (the same Stripe key, the same upstream API, the same email provider). Each line is
a candidate wire between staging and production. For each one you write down: does it exist here, and if so what did I
do to cut it, and what command proves it's cut.

Be honest about what environment blocks do and do not buy you. Separate Workers per environment give real workload
isolation, separate scripts, bindings, secrets, URLs, logs. What they do not isolate is anything account level:
billing and usage counters roll up to the same account, the account's API token surface is shared, and account wide
settings apply to both. is a deployment boundary, not a security boundary. Genuine hard isolation, separate blast radius, separate quota pools, separate credentials that literally cannot address the other side, requires separate Cloudflare accounts. This rung is where you decide, in writing, which couplings you are cutting
now, which you are accepting for the lab, and which you would refuse to accept at work. Naming an accepted risk is
engineering; not noticing it is not.

Rung 4, Intermediate Trace the data flow.

Cluster: Chain one, data
Handle: Diagram every read and write path for both environments, then prove empirically that no path crosses.

Bindings are where this gets sharp, because Wrangler's inheritance rules contain a trap that silently produces the exact
failure this lab is about. Most top level settings inherit into environment blocks, but bindings and environment
variables do not. Cloudflare states it plainly: bindings and environment variables are non inheritable and must be
specified per environment. So vars, secrets, kv namespaces, d1 databases, r2 buckets, durable objects,
services, and queues must each be re declared inside every environment block, pointing at different underlying
resources. Define a KV namespace once at the top level and assume both environments get it, and you get either nothing
bound or, worse, in a hand rolled setup, two environments addressing one namespace.

So: create separate resources per environment (separate KV namespace ids, separate D1 database ids, separate R2 bucket
names), declare them per environment, and then go prove it. Write a distinctive value through the staging Worker, read
through the production Worker, and confirm the miss. Do it in both directions. Then extend the trace outward to things
the config doesn't cover: which external API does each environment call, which credentials does it present, and where do
its logs land. attaches to one deployed Worker script by name, so tailing is inherently per environment, point it at and at and confirm each stream contains only its own traffic.
The artifact of this rung is a diagram plus a transcript of the crossing attempts failing.

Every arrow is a declared binding; the dotted line is the one you must prove cannot be drawn.

Rung 5, Intermediate Trace the access control chain.

Cluster: Chain two, access
Handle: Write down every hop from a human being to a production change, then remove one hop and watch a deploy fail.

Ask the question exactly: what is the complete sequence by which a person causes production to change? It runs
something like, a human authenticates to something, that something holds or mints a credential, that credential carries
a scope, that scope permits a specific API call, that call replaces the running script or the DNS record in front of it.
Every hop in that chain is a link that can break, be stolen, or be over granted, and most real incidents are a hop
somebody never wrote down.

Cloudflare's model is API tokens scoped to specific permission groups at account or zone level. For steady state
redeploys of a Worker whose resources already exist, is sufficient; a first deploy
that provisions bindings additionally needs edit on each resource type in play (Workers KV Storage, D1, R2 as
applicable). The discipline is to scope the token to the single account and grant only what the deploy recipe actually
needs, not the broad template token, which is the path of least resistance and therefore the one you'll take unless
you decide otherwise now. The proof step is the one people skip: mint a deliberately under scoped token, run a deploy
with it, and read the error. A permission boundary you have never seen refuse anything is a permission boundary you're
assuming, and this lab does not run on assumptions. Also trace the DNS hop, whoever can repoint the domain can replace
production without touching the Worker at all. Companion reading: production access discipline,
authorization.

Two independent routes to changing production; the second one is the one that gets forgotten.

Rung 6, Intermediate Secret custody in practice.

Cluster: Chain three, secrets
Handle: Set distinct secrets per environment, then demonstrate that the staging secret is rejected by the production dependency.

Secrets on Workers are per Worker, not per account, and they are set out of band from the config file, wrangler secret
put, which prompts for the value on stdin and never accepts it as a CLI argument, precisely so it can't leak into
shell history or the process list. Because environments are separate Workers, secrets are per environment: use
on and, or the versions scoped variants when you're managing secrets
alongside versioned deploys. loads many at once from a JSON or file. And the fact that
does the most teaching here: secret values cannot be read back. shows key names only. A
well built secret store is write only from the operator's side, which means "verify the secret is correct" can never
mean cat, it means re put it, or exercise it against the dependency and observe the result.

That constraint drives the whole custody design. Rotation is re put plus redeploy, not edit in place. Recovery from a
lost secret is regeneration at the source of truth (the upstream provider), not retrieval from Cloudflare. And the proof
this rung demands is the sharpest one in the lab: give staging and production genuinely different credentials to some
dependency you control, then take the staging credential and try to authenticate against the production dependency.
Watch it be refused. If it is not refused, if the two environments share a credential that happens to work in both, you do not have secret isolation, you have a shared key with two names. Distinguish this from vars, which are
plaintext config living in the config file and are fine for hostnames and feature toggles but are not secrets and must
never be treated as such. Companion: secrets management, data custody.

Rung 7, Advanced The deploy pipeline.

Cluster: Retiring the laptop
Handle: Move both deploys into CI with environment scoped tokens and a production approval gate; then revoke your laptop's ability to deploy production.

The laptop deploy is a habit to retire, not a tool to keep as a backup. While from your machine works,
production's access control chain terminates in whatever your shell happens to have, an unauditable, un scoped,
un revocable link. Moving to CI replaces that with a named credential, a log, and a place to put an approval. Build the
pipeline so that staging deploys automatically on merge and production requires an explicit human gate, with two
different tokens: the staging job's token must be incapable of touching production, and you should prove that by
running the production deploy step with the staging token once and reading the refusal.

The second idea is promotion of an immutable artifact rather than rebuilding per environment. Wrangler supports this
directly: creates a version without deploying it, and then
puts a specific version into service (by or ). That lets the exact bytes that passed
staging be the exact bytes that become production, instead of two independent builds that you merely believe are the
same. Note the wrinkle that when you deploy via, cron and route triggers are applied separately
(, experimental), so a promotion based pipeline needs that step consciously rather than
assuming a plain deploy did it. Companions: cicd pipelines,
github actions, release management.

Build once, promote the same version; the gate is the only thing between staging and production.

Rung 8, Advanced Checklists, and rollback as a button.

Cluster: Making the deploy boring
Handle: Write./checklists.md as a real artifact, then execute a rollback against production and time it.

Ben asked for deploy checklists, so this rung produces them as files you actually run, not prose about the value of
checklists. Four of them: pre deploy (what must be true before you start, tests green, artifact identified, rollback
target known, someone awake), deploy (the literal command sequence with the verification after each step), post deploy
(health check hit, logs tailed, the specific signal that says it worked), and rollback (the exact commands, in order,
that a tired person can follow at 2am). The defining rule is that the rollback trigger is defined before the deploy
starts, you decide in advance what observation makes you roll back, because deciding that mid incident is how people
talk themselves into waiting.

Cloudflare gives you real affordances to build on. and tell you what
exists; and tell you what is currently serving and how traffic
is split. immediately flips 100% of traffic to the named version (or the previous one
if you omit the id) across all routes and domains, that's instant, and it is a different thing from a gradual rollout,
which is with splitting traffic across versions. Both are worth exercising,
but understand which is which before you need one. Whether gradual deployments are available on the completely free
plan is not something I can confirm, check current Cloudflare docs before designing a checklist around it. Rehearse
the rollback on production, on purpose, on a calm afternoon, and write down the wall clock time it took; an untested
rollback path is a plan, not a capability. Companion: zero downtime operations.

Rung 9, Expert Prove it.

Cluster: The adversarial pass
Handle: Actively attack your own boundary, document each attempt failing, and publish a written isolation attestation.

Everything so far has been construction. This rung is destruction, and it's where belief converts into knowledge. Take
the coupling inventory from Rung 3 and try, seriously, to make staging affect production. Write to staging KV and read
from production. Present the staging credential to the production dependency. Use the staging deploy token to deploy
production. Delete a staging binding and see whether production notices. Delete a production secret and restore it, timing the recovery, since you already know you cannot read the old value back. Point the staging Worker at production's
URL and confirm that reaching it over the public internet gets you exactly the treatment any stranger gets, and nothing
more. Each attempt gets a transcript: command, output, verdict.

The output artifact is an isolation attestation, a short document that says, for each coupling on the inventory,
what the mechanism would have been, what was done to eliminate it, and the specific evidence that it's gone, dated and
signed by you. The couplings you could not eliminate (shared account, shared billing, shared token surface) get listed
as accepted with an explicit reason. This is a genuinely rare document and it is the thing you can put in front of an
interviewer, because it demonstrates the difference between someone who set up two environments and someone who knows
what their boundary is made of. Companions: threat modeling,
engineering safely, incident response.

Rung 10, Master Scaling the pattern.

Cluster: From two Workers to a real estate
Handle: Reproduce the topology as code, then apply the audit to an estate you did not build and write the findings up.

Two Workers taught you the shape; a real estate asks you where to spend. The first structural decision is separate
accounts versus separate projects within one account, you now know from Rung 3 exactly what that buys (billing and
quota separation, credential surface separation, blast radius separation) and exactly what it costs (more accounts to
administer, more tokens, more places for drift). The second is making environments a first class concept in
infrastructure as code rather than a hand maintained config file, so that "staging and production are the same except
for these six values" is a property the tooling enforces rather than a thing you check
(terraform, design docs adrs).

The third thing changes everything: a database. Workers with KV and D1 kept the data story simple, but a real system
has schema migrations, seed and anonymized data, backup and restore, and the perennial temptation to point staging at a
production replica "just for this one debugging session." That temptation is the single most common real world hole in
otherwise good isolation, and the answer has to be structural, not disciplinary
(database migrations schema evolution,
multi tenancy). Finally, turn the whole thing outward: on day one at a job, or in an
interview, you can now ask the three chain questions, where does data flow, what's the path from a human to a
production change, who can read the secrets, and grade the answers. Most estates fail on the second and third. Knowing
which questions expose that, and asking them without sounding like an auditor, is the actual master level skill.

The lab is a template; mastery is laying it over someone else's system and seeing the gaps.


Part 4. High Level Lesson.

Environment Isolation Lab, High Level Lesson.

Orientation: what you're actually building this week.

You already run real infrastructure, a droplet, tunnels, Tailscale, sites people actually hit. So this
guide is not going to explain what an environment is. does that, and it's worth
reading once for the vocabulary. This guide has one job: put you in front of a keyboard, twice, and have you
walk away with two live Cloudflare Workers and, this is the part that actually matters, the ability to
prove, not assert, that one of them cannot touch the other.

Here's the source teaching this whole lab is built from, verbatim, because it's short and it's the entire
spec: "deploy something to Cloudflare and treat it as production. make 2 workers, give them domains, call one
production. then learn how to isolate the prod one from the other. learn how data flows, how access control
chain is managed, how secret custody is handled. if you do everything right, prod and stage should physically
have no means to affect each other. code is code in github, deployment is what makes it real." That's it.
That's the whole assignment. Everything in the ten lesson files is just that paragraph, unpacked into
something you can actually do with your hands on a keyboard, on a free Cloudflare account, in a handful of
sittings.

Notice the load bearing phrase: "physically have no means." Not "we're disciplined about it." Not "we have a
policy." Not "we'd notice." A mechanism, or the absence of one. That's the whole intellectual content of this
lab and it will come back on every single rung: for every wire that could connect stage to prod, you either
cut it and can point at the command that cut it, or you accept it with a written reason, out loud, in a file,
where you can be asked about it later. Isolation, in this lab's vocabulary, is not a feeling. It's a claim you
can back up with a failed command and a transcript.

A word on scope, since you're used to bigger systems: this lab is deliberately tiny. Two Workers, no
framework, free tier the whole way. That's not because the ideas are small, it's so the entire chain fits in
one person's head at once, with no distractions from framework quirks or infra bills. Everything you learn
here about the three chains, data flow, access control, secret custody, is the same shape whether you're
running two Workers or twenty microservices behind three clouds. The scale changes. The chain questions do
not.

A note on why this particular lab is worth your time given what you already run. You've got a droplet
serving real traffic, Cloudflare tunnels routing to it, Tailscale stitching your devices together, sites that
people other than you actually visit. None of that is toy infrastructure, but notice that almost all of it
lives in one account, one droplet, one you. That's a perfectly reasonable way to run a solo operator's stack,
and this lab isn't here to tell you it's wrong. It's here to give you the vocabulary and the muscle memory for
the question that comes up the instant a second person, a second environment, or a second stage of risk
enters the picture: what, specifically, connects the thing that can break to the thing that must not. You
already know how to build things that work. This lab is about building things that fail safely when they
fail, by construction, rather than by luck or vigilance. That's also, not coincidentally, close to the exact
question a staff level interviewer is listening for when they ask "walk me through how you'd deploy this
safely", they are not asking whether you can. They are asking whether you can answer, on
the spot, where data flows, who can touch production, and who holds the keys. This lab exists so that
question stops being scary.

Three companion facts before we start, all verified against Cloudflare's current docs as of when this was
written (Cloudflare moves fast, so if something here contradicts what you see on screen, trust the screen and
note the drift): first, is gone, fully retired, no trace of it in the current command
docs, replaced entirely by. If you find an old blog post or a Stack Overflow answer using
publish, it's stale; use deploy. Second, Cloudflare currently recommends the JSON config format
(wrangler.jsonc) for new projects, some newer features are JSON only, though wrangler.toml still works
and you'll see it in most existing tutorials. You'll pick one deliberately in Part 1, not out of habit. Third,
run yourself and write down what you get; this lab avoids hardcoding a version number
because flags here are version gated and Cloudflare ships fast.

One more scoping note: this guide sits next to a stack of theory guides that explain concepts this lab only
uses. covers what environments are conceptually.
covers the process ladder around promoting code through them., and
each go deeper on one slice than this lab needs to. Read them when
you want the "why" behind a rung; this guide is only the "do."

Here's the build order, ten parts, one lesson file each, plus a checklists.md sibling you'll produce real
copy paste artifacts into. Read this whole file once on the couch, it's meant for voice Q&A, back and forth,
whatever questions come up, then go do the rungs at your desk, one sitting per part or a few together if
you're on a roll.

Part 1, Deployment Is What Makes It Real.

Lesson file:

The first thing you're going to do is cross a line that a lot of engineers cross without noticing they
crossed it: the moment between "this runs on my machine" and "this has a URL." Locally, code is a private
thought experiment, you can break it, restart it, nobody's affected. The instant it's reachable from a phone
that isn't your laptop, on a network you don't control, it becomes a public commitment. That's the whole
point of Rung 1, and it's why the source teaching starts with "deploy something to Cloudflare and treat it as
production" before it says anything at all about isolation. You can't reason about isolating two things until
one of them is real.

Mechanically, the rung is: install Wrangler (Cloudflare's CLI), run and then wrangler
whoami, actually read the output, actually confirm you're pointed at the account you think you're pointed
at, because "wrong account" is a real and common way to waste an afternoon. Scaffold a Worker with wrangler
initwrangler dev and
watch it work on localhost. Then run and watch the exact same code become a URL on the
public internet. Pull out your phone, get off your home Wi Fi if you can (cellular data works fine), and hit
that URL. That's the crossing. Nothing subtle about it, but it's worth sitting with for a second, because
every isolation problem in the rest of this lab exists only because deployment is what makes code real, and
"real" means it can be depended on, attacked, or broken by someone who isn't you.

Two choices you'll make deliberately here rather than by habit, because "by habit" is exactly the failure
mode this whole lab is trying to train out of you. Config format: is what most tutorials still use,
but Cloudflare's current guidance points new projects at, partly because some newer platform
features are JSON config only. Pick one, write down why. Wrangler version: whatever
reports right now, don't assume it matches what you read in an older doc, and don't let this guide hardcode
a number for you, because Cloudflare ships fast and the number you're looking at today will be wrong in three
months.

On free tier limits: they exist, they're generous enough that this entire ten rung lab will not come close to
touching them, and the actual numbers change often enough that hardcoding them here would just be another
thing to go stale. Check the current pricing page if you're curious about specifics; the qualitative fact, "there's a ceiling, it's high enough for a lab, don't worry about it", is all you need to proceed.

You're done with Rung 1 when you have a URL written down somewhere, and a paragraph, just a few sentences, on what changed about the code's risk profile the moment it got that URL. That paragraph is not busywork. If
you can't articulate what changed, you haven't actually internalized the crossing, and the rest of the lab
will feel like arbitrary hoop jumping instead of a chain of consequences.

Worth naming explicitly what belongs in that paragraph, since "what changed" is easy to answer shallowly.
Locally, the only person who can hit your code is you, on your machine, and a crash just means you restart a
process. The moment it's a URL, the set of people who can hit it includes anyone who guesses or finds the
address, the timing of every request is out of your hands, and a crash is now something a stranger
experiences rather than something you cause yourself and immediately fix. None of that requires a second
environment to be true, it's true the instant Rung 1's single Worker goes live, and it's the reason the
source teaching insists you "treat it as production" even when it's the only Worker that exists. Production
isn't a label Cloudflare assigns; it's a stance you take toward a piece of running code, and Rung 1 is where
you first practice taking it.

Part 2, Two of Everything, and One of Them Is Production.

Lesson file:

Now you do it again, a second Worker, a second URL, and here's where the lab's central mechanical fact
enters: in Cloudflare's model, an environment is not a soft toggle inside one config file. It's a name that
causes an entirely separate deployed object to exist. Concretely: if your top level Worker is named, and you add an block (or the equivalent env object in jsonc), Cloudflare
deploys a Worker that is, literally, named. Not a flag on the same Worker. A different
Worker, with its own URL, its own bindings, its own secrets, its own logs. This one fact is worth sitting with
longer than it looks like it deserves, because almost every mistake people make with Cloudflare environments
comes from treating like an if statement instead of what it actually is: a factory for a
distinct deployed script.

So the rung is: add that environment block, deploy the top level version with plain, deploy
the environment version with (or set a CLOUDFLARE ENV variable and run
plain deploy, either works). Go look at the Cloudflare dashboard and find two separate Worker entries.
Curl both URLs. Watch two different responses (or the same response from two different objects, the point
is there are two objects, verifiable, not implied). This is the "declare one production in writing" moment
from the source teaching, and it's meant literally: after you've deployed both, write a README section that
names which URL is production, states in plain language what "production" means for this specific lab (what
you've promised not to do to it, what would count as breaking your own rule), and commits that sentence to
the repo. That non technical half is not decoration. A team's shared belief about which URL is "the real one"
is itself a coupling, a social one, and writing it down is the cheapest isolation work you'll do all lab.

One deliberate scoping note, straight from the grounding facts rather than a guess: design this rung to run
entirely on the default subdomains Cloudflare gives every Worker for free, rather than reaching
for a custom domain. Whether Workers custom domains require a paid plan, or require the zone's nameservers to
be Cloudflare managed, isn't something this guide can confirm from current docs, sources are inconsistent.
If you want to chase down a real custom domain for "production" later, go verify the current requirements
yourself before you build the exercise around them; don't let this guide's silence read as permission to
assume they're free. sidesteps the question and the lab doesn't need a pretty domain to prove
its point.

Mermaid picture for this rung, worth sketching by hand before you look at the lesson file's version: one
config file at the top, two arrows fanning out to two boxes labeled with their real deployed names, each box with its own URL underneath. One config, two physically
separate deployed Workers, that's the whole rung in one picture.

Part 3, What Isolation Actually Means: The Coupling Inventory.

Lesson file:

This is the rung the rest of the lab runs on, and it's the one I'd push back on skipping even though it
produces no new deployed thing, it produces a document, and the document is what turns "I deployed two
Workers" into "I understand what isolating them requires." You're going to sit down and list, exhaustively,
every candidate wire between your two environments. Shared account. Shared credential or API token. Shared
data store, KV namespace, D1 database, R2 bucket, Durable Object class. Shared queue. Shared cache. Shared
domain or zone. Shared config file. Shared deploy pipeline. Shared observability sink (where do the logs
actually go). Shared third party dependency (an external API both environments call with the same key, say).

For each one, three columns: does this wire exist right now in your two Worker setup; what specific action
cuts it; what command, run afterward, proves it's cut rather than just probably cut. That last column is the
discipline. "I'm confident KV is separate" is not the same claim as "I ran against the
production namespace for a key I only wrote to staging, and it came back empty", one is a belief, the other
is evidence, and this whole lab is training you to produce the second kind of sentence on demand.

Now the honest ceiling, and this is where a lesser guide would let you feel more secure than you are: your
block gives you real, genuine isolation at the workload level, separate scripts, separate
bindings, separate secrets, separate URLs, separate logs. That's not nothing. But it does not touch anything
at the account level. Billing and usage counters, requests, CPU time, KV reads, all of it, roll up to one
account regardless of how many environments you've declared inside it. The API token surface is shared; a
token scoped broadly enough touches both environments whether you meant it to or not. Account level settings
apply account wide, full stop. is a deployment boundary. It is not a security boundary.
Getting genuine hard isolation, separate billing, separate blast radius, separate quota pools, requires
separate Cloudflare accounts, not just separate environment blocks inside one account. Part 10 comes back to
this exact distinction when you scale the pattern up; for now, just hold the honest line: your two Workers are
well isolated at the workload layer and NOT isolated at the account layer, and both halves of that sentence
need to be true in your writeup.

You finish this rung with the inventory committed to the repo, every line marked one of three ways: cut (with
the command that proved it), to cut (you know the fix, haven't done it yet, that's fine, but say so), or
accepted with reason (this coupling is real, you're not eliminating it, here's why, shared account being the
obvious one on a free tier lab). The standard stays "no mechanism," not "we're careful", but "accepted with
reason" is how the standard survives contact with reality: some couplings genuinely cannot be cut at this
scale, and the honest move is to say so in writing rather than pretend they don't exist.

A trap worth naming before you sit down to write the inventory: it's tempting to only list wires you already
know how to cut, and quietly skip the ones you're not sure about. Resist that. The value of this document
comes precisely from the entries you're uncertain about, "I think our deploy pipeline is the same GitHub
Actions workflow for both environments, and I'm not sure yet whether that's a problem" is a more useful line
than silence, because it's the seed of Rung 7's work. An inventory with only comfortable entries on it isn't
an inventory, it's a highlight reel. And when you're stuck deciding whether something counts as a coupling at
all, the test is simple: if changing or breaking one environment's copy of this thing could, through any path
you can currently think of, change what the other environment does or serves, it's a coupling, write it down
and figure out the cut later, don't pre filter based on how easy the cut looks.

Part 4, Trace the Data Flow: Prove No Read or Write Crosses.

Lesson file:

This is where you cut the first real wire from the inventory, and it's built entirely around one gotcha that
Cloudflare states plainly but that trips almost everyone the first time: most top level settings inherit down
into an environment block automatically, routes, the workers dev flag, most general config, but bindings
and environment variables explicitly do not. Cloudflare's own words: "bindings and environment variables are
non inheritable, and must be specified per environment." That means vars, secrets, and every binding type, (with binding and id), (binding, database name, database id),
(binding, bucket name), (name, class name, plus a
block that shows up the first time a Durable Object class enters the picture),
/, and, every one of those has to be
re declared, separately, inside every block, pointing at genuinely different underlying
resources. Skip this and the common failure mode is: you define a KV binding at the top level, assume
staging and production both inherit it, and either both environments silently share the same store, or one of
them silently gets nothing. Neither failure announces itself; you find out by getting confused data later,
which is exactly the kind of bug this lab exists to make you immune to.

So the build: separate KV namespace IDs for staging and production. Separate D1 database IDs, same idea. Then
the proof, which is the actual point of the rung and not optional, write a distinctive, unmistakable value
(a string with today's date and the word "staging" in it, say) through the staging Worker, then try to read it
back through the production Worker. Confirm the miss. Do it in the other direction too, write something
through production, try to read it via staging, confirm that miss as well. Two failed reads, both
transcripted, is your proof. Not "I set up separate namespace IDs so it should be fine", the actual attempt,
the actual failure, written down.

Extend the same trace outward to logs. attaches to exactly one deployed script
by name, since each environment is its own distinct Worker (Part 2's lesson, paying off again here), tailing
is inherently per environment already; you just point it at versus and
confirm the two streams genuinely don't mix. Useful flags on tail: or pretty,
to filter by outcome, to filter on console.log content, if volume gets heavy.
Beyond live tailing there's a persisted/queryable logging layer (Workers Logs / Logpush) but the exact current
configuration commands for that layer weren't independently verified for this guide, describe it
qualitatively if you go looking, and check the docs yourself before you build automation around specific
syntax there.

Artifact for this rung: a data flow diagram (per environment bindings pointing at separate resources, with
the forbidden cross environment edge drawn as a dotted, crossed out line) plus the actual transcript of both
crossing attempts failing. That transcript is worth keeping around past this lab, it's the single most
convincing three line proof of isolation you'll ever be able to hand someone in an interview.

Push the data flow trace one step further than the obvious KV and D1 case, because in a real system the wire
you didn't think about is usually the one that bites you. What about a third party API both environments
happen to call, a weather API, a payments sandbox, whatever your Worker talks to? If staging and production
share the same API key for that dependency, then from that dependency's point of view your two environments
are indistinguishable, and any rate limit, quota, or side effect one environment causes lands on both. That's
a data flow coupling exactly as real as a shared KV namespace, it's just external instead of internal, and
it's the kind of thing that doesn't show up until Part 3's inventory forces you to go looking for it on
purpose. If you've got a Worker calling anything external in this lab, give staging and production separate
credentials for it now, it sets up Part 6 cleanly and it closes a hole a shared KV fix alone would leave wide
open.

Part 5, Trace the Access Control Chain: Human to Production Change.

Lesson file:

Data isolation answers "can the two Workers touch each other's storage." This rung answers a different
question entirely: by what sequence of steps does a human being cause production to change at all, and what
is the smallest set of permissions that sequence actually requires? Cloudflare's access model here is API
tokens scoped to permission groups at the account or zone level, not all or nothing account access, granular
groups like "Account Workers Scripts Edit." For a steady state redeploy of a Worker whose KV, D1, and R2
resources already exist, that one permission group is sufficient. It's only a first deploy, one that
auto provisions new bindings by name, that additionally needs edit rights on each resource type actually
being created (KV Storage Edit, D1 Edit, R2 Storage Edit, as applicable). The best practice move, per
Cloudflare's own guidance, is scoping a deploy token to the single account you're deploying into and granting
only the permission groups that specific deploy recipe needs, resisting the temptation to reach for the
broad "Edit Cloudflare Workers" template token because it's the first thing the dashboard offers you.

Here's the proof step that most people skip, and skipping it is exactly the difference between believing in a
boundary and knowing one: mint a token deliberately scoped too narrowly, missing the KV edit permission,
say, if your deploy needs it, and actually try to deploy with it. Watch it fail. Read the refusal message
word for word. Paste that refusal into your writeup. A permission boundary you have never watched say no is
an assumption wearing a permission boundary's clothes. This is the single cheapest, highest signal exercise in
the whole lab, and it takes about four minutes.

Then trace the second route, the one almost everyone forgets exists: whoever controls DNS, or the zone
itself, can redirect or replace what "production" resolves to without touching the Worker's code, its
bindings, or its deploy pipeline at all. If your access control story only accounts for "who can push code,"
you've secured one door and left another one standing open with no lock on it.
and authorization go deeper on this generally; this rung just wants you to have actually drawn both routes, the deploy token route and the DNS/zone route, on paper, as two genuinely independent paths from a human to
a changed production, because they need two independent answers, not one.

Mermaid picture: two arrows from a human icon, one through "deploy token becomes Workers Scripts Edit becomes wrangler
deploy becomes production Worker," the other through "DNS/zone control becomes production hostname target changed." Two
routes, drawn as visibly separate, because they are.

It's worth sitting with why the DNS/zone route gets its own paragraph instead of a footnote. In most teams'
mental model, "who can change production" quietly collapses to "who can deploy the app," because that's the
route people exercise every day and the one CI pipelines are built to gate. But zone level and DNS level
control is usually granted more loosely, sometimes to an ops or infra person who has never touched the
Worker's code and isn't in the deploy pipeline's approval chain at all, precisely because nobody thought of
it as "changing production" in the same sense. It is, though: pointing the production hostname at something
else is functionally identical to deploying different code, from the point of view of anyone hitting that
hostname. If your access control writeup for this rung only has one arrow into the diagram above, go find who
holds the second one before you call the rung done.

Part 6, Secret Custody: Write Only by Design.

Lesson file:

Secrets in Cloudflare Workers are scoped per Worker, not per account, which, given Part 2's fact that each
environment is its own Worker, means secrets are naturally per environment too, as long as you set them that
way deliberately rather than assuming it. You set a secret with, and this is
worth noticing precisely: it prompts you for the value on stdin. It never accepts the value as a command line
argument. That's not a missing feature, it's deliberate, because a value passed as a CLI arg lands in your
shell history and in the process list where anyone with access to the machine (or a shared terminal, or a
screen share) can see it. To target a specific environment, add / to put or delete;
there's also a newer family for managing secrets alongside
gradual deployment version rollouts specifically. (with or pretty)
shows you key names only, never values, by design, always. loads up to a
hundred secrets at once from a JSON or file, and setting a key's value to null in the JSON deletes
that key.

The fact that reorganizes how you think about secrets entirely: values cannot be read back. Not "cannot be
read back easily", cannot, at all, through any command this CLI exposes. That single constraint reshapes
three things you'd otherwise take for granted. "Verify the secret is set correctly" cannot mean "cat it and
look", it has to mean re put the value you expect and confirm the dependent system accepts it, or actually
exercise the code path that uses it. "Rotate the secret" means re put a new value and redeploy, there is no
"read the old one first" step available to you. "Recover a lost secret" means regenerate it at the upstream
source that issued it in the first place (the API you're calling, the database you're connecting to), there
is no local backup to restore from, because the whole design intentionally refuses to let one exist.

Keep the vars versus secrets line sharp while you're in here: vars are plaintext, live right in your
config file, fine for hostnames and feature toggles and anything you wouldn't mind someone reading over your
shoulder. Secrets are encrypted, set out of band via the CLI (or dashboard, or API), and never touch the
config file at all. If you find yourself tempted to put a credential in vars because it's more convenient
to see in the file, that's the tell that you've got the wrong tool for what you're storing.

The proof for this rung: hand staging and production genuinely different credentials to some dependency you
control, even something as simple as a shared secret your own Worker checks against, or a real API key if
you've got a service that issues test versus live keys. Then deliberately present staging's credential to the
production dependency and watch it get refused. That refusal, transcripted, is the whole proof: staging and
production don't just have different secrets, they have secrets that matter, in the sense that presenting the
wrong one produces a real, observable rejection rather than a silent pass through.

Notice the shape of that proof and how it differs from the ones in earlier rungs. In Part 4, "prove no data
crosses" meant a store refusing a read it never received. Here, "prove secrets are genuinely separate" means
a dependency actively rejecting a credential it did receive, the staging secret arrives at production's
front door and gets turned away by name, not by absence. That distinction matters because it's the difference
between "this couldn't have worked" and "this could have worked and specifically didn't," and the second one
is the stronger claim. If your dependency happens to accept any well formed looking key without actually
checking it against anything (a lot of quick test setups are built exactly this loose), this rung is telling
you that on its own, you'll try to get a refusal and get a silent success instead, which is itself useful
information about a gap in the dependency, not a failure of the exercise.

Part 7, The Deploy Pipeline: Retiring the Laptop.

Lesson file:

Up through Part 6, you've been deploying by hand, from your own machine, with your own login. That's fine for
learning the shape of the thing, but it leaves your laptop as a standing, always available path straight to
production, which is itself a coupling the Part 3 inventory should have flagged. This rung closes it. You
move both deploys into CI, mint two separate tokens, one scoped to staging's needs, one scoped to
production's, and then you run the actual proof: take the staging job's token, point it at the production
deploy step once, and watch it refuse, the same "watch it say no" discipline from Part 5 but now aimed at
your pipeline instead of your own terminal. Then, and this is the part that's easy to skip and shouldn't
be, you actually revoke the laptop's own ability to deploy production. Not "keep it around just in case."
Revoke it. "Just in case" is precisely the kind of standing exception that turns into the mechanism you swore
didn't exist.

The second idea in this rung is subtler and arguably more valuable long term: promote an immutable artifact
instead of rebuilding the code separately for each environment. creates a
version of your Worker without deploying it anywhere, it just exists, addressable by an ID. wrangler
versions deploy version idor version tag.
The payoff: the exact bytes that passed through staging and got a green light are the identical bytes that go
live in production, not a rebuild from the same source that might, in principle, produce something subtly
different. That's a stronger promise than "we deployed the same branch twice." One wrinkle worth knowing
before you build around this: with versions upload based flows, cron triggers and route triggers are applied
separately, via (still experimental at time of writing), a promotion pipeline that
uses versions has to handle that step consciously, it doesn't happen for free alongside the version deploy.

Other commands worth having in your pocket here: shows the ten most recent versions;
inspects one; is a decent smoke check to
wire into a pipeline before it does anything real. And once more, because it matters enough to repeat:
does not exist anymore, in any form this guide could verify, if a pipeline template you
find online still calls it, that template is stale; use.

Mermaid picture: merge to main becomes upload version becomes deploy that version ID to staging becomes manual approval gate becomes
the same version ID (not a rebuild) deploys to production. The identity of the version ID crossing the gate
unchanged is the whole point of the diagram., and
go much deeper on pipeline design generally, this rung just wants the
concrete Cloudflare mechanics of one working promotion path.

Part 8, Checklists, and Rollback as a Button.

Lesson file:

This is the rung where you produce as a real, standalone artifact, four checklists, meant
to be copy pasted and actually followed, not read once and admired. Pre deploy: tests green, the specific
artifact or version ID you're about to ship identified by name, the rollback target already known before you
start (not figured out after something breaks), someone actually awake and watching. Deploy: the literal
ordered command sequence, with a verification step after each command rather than a wall of commands run
blind. Post deploy: hit the health check, tail the logs, name the specific signal that tells you it worked, not "seems fine" but a concrete thing you looked at. Rollback: the exact ordered commands a tired person at
2am could follow without having to reconstruct anything from memory.

The rule underneath all four checklists, and the one thing to hold onto if you forget everything else from
this rung: the rollback trigger is decided and written down before the deploy starts, not improvised in the
moment something looks wrong. Deciding under pressure, mid incident, whether things are bad enough to roll
back is a worse decision every time than deciding in advance what "bad enough" means and just checking against
that list.

The commands that make rollback fast rather than theoretical: shows the ten most
recent deployments; shows the current production traffic split right now.
is the button, it immediately flips 100% of traffic to the version you
name (or the previous one, if you leave the ID off) across every route and domain, instantly. That's a
meaningfully different tool from, which does a gradual,
partial traffic split across recent versions rather than an instant full flip. Know which one you're reaching
for before you need either at 2am.

One thing to check yourself before you lean on it: whether gradual deployments are available on Cloudflare's
completely free plan appears likely from how the docs are worded, but this guide could not find an explicit
statement confirming it either way, check the current docs before you design a checklist that assumes
is available to you specifically.

The part of this rung you cannot skip and cannot fake: actually rehearse a rollback against your real
production Worker, on a calm afternoon with nothing on fire, and write down the wall clock time it took from
"decide to roll back" to "confirmed traffic is back on the old version." An untested rollback path is a plan.
A rehearsed one, with a timed transcript, is a capability, and those are different things even though they
read the same in a document that's never been exercised. is the
theory companion here if you want the deeper why.

Part 9, Prove It: The Adversarial Pass and the Attestation.

Lesson file:

Every rung so far has built something and then verified it once. This rung's job is different: go back
through the entire Part 3 inventory and genuinely try to break every boundary you think you built, on purpose,
adversarially, as if you were someone who wanted to prove you were wrong. Try to write staging KV and read it
from production. Try the reverse. Present the staging credential to the production dependency again, this
time as an attacker would, not as a tidy demonstration. Try to deploy production using the staging deploy
token. Delete a staging binding and confirm, actually confirm, don't just assume, that production notices
nothing at all. Delete a production secret and then restore it, timing the recovery, since Part 6 already
taught you the old value can never be read back, only regenerated. Reach production from inside the staging
Worker over the open internet and confirm it receives exactly the treatment a total stranger would get, nothing more, no special back door because the two happen to share a lab.

Every single attempt gets three lines in your transcript: the exact command you ran, the exact output you
got, and your verdict on what it proves. That discipline, command, output, verdict, every time, no
exceptions, is what turns "I think this is isolated" into a document someone else could read and actually
trust, because they can see the same evidence you saw rather than taking your word for the conclusion.

The output of this rung is a dated, signed isolation attestation, genuinely worth treating as a real
document, not a throwaway note. For every coupling in your Part 3 inventory: what the mechanism connecting
staging to production would have been if it existed, what specific action eliminated it, the specific evidence
that it's gone (pointing back at a transcript line from this rung), and, for the couplings that couldn't be
eliminated at this scale, the honest ones from Part 3 like shared account, shared billing, shared token
surface, an explicit accepted with reason line rather than silence. This document is the difference between
someone who can say "I set up two environments" and someone who can say what their boundary is actually made
of, down to the mechanism, and that difference is exactly what an interviewer probing this area is trying to
find out about you., and are worth a look if this
rung makes you want to think harder about adversarial thinking generally.

There's a psychological hurdle in this rung worth naming, because it's real and it's common: after eight
rungs of careful building, it feels almost rude to turn around and attack your own work. Resist that
reluctance directly, it is the exact same reluctance that leads real teams to skip their own security review
because "we built it carefully, it's probably fine." The entire premise of this lab, all the way back to the
source teaching's "physically have no means," is that carefully built and adversarially verified are
different claims, and only the second one is a fact you're entitled to state to someone else. You are not
looking for reasons to doubt yourself generally; you are looking for the one specific mechanism you missed,
because in a real system, mechanisms you missed are exactly the ones that get found by someone with less
goodwill toward your work than you have.

Part 10, Scaling the Pattern: From Two Workers to a Real Estate.

Lesson file:

The last rung turns the lab outward in two directions at once: reproduce what you built as code, and then
apply everything you've learned to an estate you did not build yourself.

Three decisions to actually make, not just read about. First: separate Cloudflare accounts versus separate
projects inside one account. You now know precisely what the harder split buys you, genuine billing
separation, genuine credential surface separation, genuine blast radius separation, and precisely what it
costs, more accounts to manage, more tokens to rotate, more surface for configuration drift between them.
Part 3's honest ceiling about what does and doesn't isolate is exactly the fact this
decision hinges on. Second: making environments a first class concept in infrastructure as code, so that "
staging and production are identical except these six specific values" is a rule enforced by tooling rather
than something a human has to remember to check by eye every time, terraform and are
the natural next reading if this direction interests you. Third, and the one that trips up more real teams
than any of the others: what changes once a database enters the picture, schema migrations that have to run
against both environments without one leaking into the other, seed and properly anonymized data for staging,
backup and restore procedures, and the single most common isolation hole this guide knows of in setups that
are otherwise genuinely good: someone, under deadline pressure, points staging at a production database
replica "just for this one debugging session." That hole needs a structural answer, something that makes the
shortcut simply unavailable, not a disciplinary one that just asks people not to do it.
and go further on this specifically.

The rung ends by turning the whole lab into a repeatable move: a day one audit, built entirely on the three
chain questions this lab trained into you from Part 4 through Part 6, where does data actually flow, what is
the real path from a human to a production change, who can actually read the secrets, applied to a system
someone else built, one you're walking into fresh. Alongside the audit itself: how to ask those three
questions out loud, in a room, without sounding like you're conducting an audit on someone (nobody enjoys
being audited, everyone can get behind "let's make sure prod is safe together"), and how to take whatever you
find and rank it, then propose exactly one remediation small enough that it could actually happen this
quarter rather than a report that reads as "everything here is wrong."

Deliverable for this last rung: the infrastructure as code version of your original two Worker lab, plus a
short written findings note on a real system you didn't build. Mermaid picture: the lab you just finished,
branching into the three scaling axes (accounts, IaC, data), converging back into one repeatable audit you can
now run on anything.

One last thing worth saying plainly, because it's easy to let this rung feel like it's asking you to
over engineer a two Worker hobby lab into an enterprise platform: the point is not that your lab needs
Terraform, a second Cloudflare account, and a database migration strategy. It almost certainly doesn't, a
free tier lab with two Workers is exactly the right size for what it's teaching, and adding real IaC to it
would mostly add ceremony, not insight. The point is that you now understand what each of those three axes
buys and costs precisely enough to make the actual decision, for this lab, for a real client project, for
whatever you build next, deliberately, instead of by copying whatever the last team you worked with happened
to do. That's the actual transferable skill this entire ten rung lab has been building toward: not "I know how
to isolate two Cloudflare Workers," but "I know how to walk into any system and ask the three questions that
tell me whether its isolation is real or assumed."

The Whole Lab in One Sitting: Build Order.

If you're the type who wants the map before the territory (you are), here's the full arc compressed to ten
lines. Deploy one Worker and get a URL, and feel what changes when code becomes reachable. Deploy a second and
declare, in writing, which one is production. Write the coupling inventory, the document the rest of the lab
runs on, and be honest about the account level ceiling can't reach. Give each environment
its own storage and prove, with a failed read in both directions, that nothing crosses. Trace who can change
production and watch an under scoped token get refused. Give each environment its own secrets and watch a
wrong credential get rejected by something that actually cares. Move both deploys into CI, prove the staging
token can't touch production, then actually revoke your laptop's access rather than just meaning to. Write
four checklists, rehearse a rollback for real, and time it. Attack your own boundary on purpose and write a
signed attestation of what survived and what you're accepting with a stated reason. Then take the same three
questions, data flow, access chain, secret custody, and run them against a system you didn't build, because
that's the actual job this lab has been training you for the whole time.

Ten rungs, one paragraph of source material, two Workers, and by the end: not a belief that staging and
production are isolated, but a folder full of transcripts that prove it.


Part 5. Deployment Makes It Real.

Deployment Is What Makes It Real.
Code is code in GitHub. Deployment is what makes it real, the moment your Worker gets a URL, it stops being a file you control and becomes a service someone else can reach.

Tier: Beginner
Lesson handle: L01 deployment makes it real

TL;DR.

Install Wrangler, log in, and confirm with that you know exactly which Cloudflare account you're
pointed at. Scaffold a Worker, run it locally with, then run and hit the live URL
from your phone. That's the whole lab's opening move: cross the line from "runs on my machine" to "runs on the
internet." Everything else in this guide, isolation, access control, secret custody, only matters because this
first step is irreversible in a way local development isn't.

Intuition.

You already know this feeling from the droplet: the difference between code sitting in a repo and a process bound
to a public IP on port 443. A bug in code that never runs is just a typo. A bug in code serving requests from an
unknown caller is an incident. Nothing about changes that risk profile, it's a local simulator, a
sandbox that never leaves your laptop. does change it. It's the single command in this entire
lab that takes something private and makes it public, and it's worth feeling that weight the first time you run it,
even for a "hello world."

The rest of this lab (two Workers, isolation, access control, secret custody) only exists because deployment is
real and irreversible feeling in this way. If deploying were free of consequence, none of the isolation work would
matter. It matters precisely because the moment you deploy, someone besides you can reach the thing.

What's actually happening.

runs a local emulation of the Workers runtime on your machine. It reads your source and your config,
spins up something that behaves like a Worker, and serves it on localhost (optionally tunneled, but still your
process, your control, your kill switch). Nobody else can hit it unless you deliberately expose it.

uploads your Worker's code and config to Cloudflare's edge network and binds it to a URL. From
that moment, the Worker runs on Cloudflare's infrastructure, not yours, it doesn't matter if your laptop is closed,
asleep, or on a different network. It has its own existence now. That's the entire distinction this rung is built
around: local is a simulation, deployed is a fact.

Two setup choices ride along with this first deploy, and both are worth making on purpose rather than by muscle
memory:

Config format. Cloudflare's own current guidance for new projects is to use wrangler.jsonc rather than
wrangler.toml, their docs say plainly that some newer Wrangler features will only be available to projects using
a JSON config file. still works, and most existing tutorials (and probably most of what you'd copy paste
from a random blog) use it. Since this lab is fresh in 2026, default to wrangler.jsonc and know that you made that
choice for a reason, not out of habit. You'll see both formats referenced through the rest of this lab; the JSONC
shape is where the TOML shape is blocks, same concepts, different syntax.

Wrangler version. Flags used later in this lab are version gated (for example, some secret bulk and
per version secret behavior needs a minimum Wrangler release). Don't have this guide, or your own notes, hardcode
a version number. Run yourself right now and write down what you actually have installed. If a
command in a later rung doesn't behave as described, checking your installed version against the current Cloudflare
docs is the first troubleshooting step, not the last.

Free tier, kept qualitative on purpose. Workers has a free allotment of requests and CPU time that resets daily,
and free allotments on KV, D1, and R2 that you'll meet in later rungs. It is generous enough to run this entire lab, two small Workers, a handful of test requests, some KV/D1 reads and writes, without spending anything. But exact
numbers change over time and this guide won't quote them as fixed facts. When it matters (mostly: it won't, in a
lab this small), check the current pricing page rather than trusting a number in a study guide.

Local is a simulation you control completely; deployed is a fact with its own public address.

Build it (do this now).
Install Wrangler.

(If you'd rather not install globally, works for every command in this lab, substitute
it anywhere you see wrangler below.)
Check what you actually have installed.

Write this number down somewhere durable (your notes for this lab, or the artifact you'll produce in Rung 8's
checklists). You'll want it if a later command doesn't behave as this guide describes.
Authenticate.

This opens a browser OAuth flow and stores a token locally. Relevant flags if you need them: to
request specific permission scopes, / if the default local callback address
is unavailable, to store the token in your OS keyring instead of a plain file.
Confirm which account you're pointed at, do not skip this.

If you have more than one Cloudflare account (personal, a client's, a previous employer's), this is the step
that tells you which one is about to affect. Flags: to check a specific account
ID, for machine readable output, / if you're checking a specific environment's identity.
Read the output. Confirm the account name/email matches what you expect before you go any further.
Scaffold a Worker.

This runs Cloudflare's C3 scaffolding tool and will prompt you for a template and config format. Choose
wrangler.jsonc when asked (see "What's actually happening" above for why). Flags: to accept defaults
non interactively, if you wanted to pull down a Worker that already exists in the
dashboard (not needed here, you're starting fresh).
Run it locally.

Hit the local URL it prints (typically ) in your browser or with curl. Confirm you see
your Worker's response. This is the sandbox, nothing here is public yet. Useful flags for later: (use
live Cloudflare resources instead of local emulation, relevant once you add KV/D1 in Rung 4), to change
the local port, if you want a temporary public URL for local testing, if your
Worker has a cron trigger you want to fire manually.
Deploy it.

Flags worth knowing now: (validates and bundles without actually deploying, useful as a smoke check
before any deploy, including this first one, if you want to see what it would do), and (label
this deployment for your own future reference). Wrangler will print the live URL on success, something like.
Hit the live URL from a device that isn't your laptop.
Use your phone, on cellular data (not your home WiFi, which might share a network path back to your dev machine), or ask a friend to curl it, or use an online curl tool. The point is to prove that this URL is reachable by
someone who is not you, on a network you don't control. That's the actual milestone of this rung, not the
command itself.

Prove it.

The property to prove here is simple and binary: is this Worker reachable by someone other than you, over the
public internet, right now?
Run from your laptop, expect an HTTP 200 (or whatever your template returns) with
response headers showing it came from Cloudflare's edge (look for or similar in the headers, a strong
signal you're talking to the actual edge network, not localhost).
Then run the same curl, or just load the URL in a browser, from your phone on cellular data. Same result
confirms it: this isn't a fluke of your local network setup, it's genuinely public.
Re run one more time before you consider this rung done, and match the account shown against
what you expect. This is cheap insurance against the single most common version of this mistake: deploying to
the wrong account because a previous session was still active.

There's no step here that proves "this is safe", that's not what this rung is for. Rung 1 is about proving the
Worker is live, not that it's isolated. Isolation is Rungs 2 onward.

Produce the artifact.

Keep, somewhere durable (a notes file, this lab's own README once you start one in Rung 2):
The live Worker URL you just deployed.
Your installed Wrangler version ( output).
Which config format you chose (wrangler.jsonc, per this guide's recommendation) and a one line note on why.
A one paragraph note, in your own words, answering: what changed about this code's risk profile the moment it
got a URL? Before deploy, a bug was a typo. After deploy, a bug is a public behavior someone else can observe,
depend on, or exploit. Nothing about the code changed, only its reachability did, and reachability is the thing
every later rung in this lab is about controlling.

Pitfalls.
Deploying to the wrong account. If you have multiple Cloudflare logins (personal + work, or a leftover
session from a previous project), will happily deploy to whichever account your current token
belongs to, silently. Always before your first deploy in any new terminal session.
Confusing output with a real deploy. The local dev URL looks similar in structure to a real
one but is never reachable off your machine (unless you explicitly pass ). If you can't reach it from
your phone, check which command you actually ran.
Treating this Worker as disposable because it's "just a test." It has a public URL the moment you deploy it.
Anyone who finds that URL (scanners do find URLs) can hit it. Keep the template minimal and don't
put anything sensitive in it at this stage, secrets don't enter the picture until Rung 6.
Hardcoding a Wrangler version or flag from an old tutorial. The grounding for this lab is version gated on
purpose. If a flag doesn't exist or behaves differently, check your installed version first.

Common misconception.
"It's not really live until I point a real domain at it."

Wrong, a URL is a fully live, fully public deployment the instant succeeds. A
custom domain is a nicer address for the same reachable thing, not a threshold that makes it "real." Treat the
workers.dev URL with the same seriousness you'd give a custom domain, because it has the exact same reach.
"wrangler dev with tunnel is basically the same as deploying."

Also wrong, and worth being precise about: a dev tunnel exposes your local process, still running on your laptop,
still gone the moment you close the terminal or your machine sleeps. A deployed Worker exists independently of your
laptop, on Cloudflare's infrastructure, with its own separate lifecycle. They can look similar from a browser tab,
but their durability and control model are completely different, this matters a lot once you get to the access
control chain in Rung 5.

Check yourself.

What single command should you always run before your first deploy in a fresh terminal session, and why?. It tells you which Cloudflare account your current login session is authenticated against.
Without checking, will target whichever account that is, which may not be the one you intend,
especially if you work across multiple accounts.

What is the actual difference between wrangler dev and wrangler deploy, in terms of what changes about the code's exposure?

runs a local emulation reachable only from your own machine (unless you deliberately expose it with
). uploads the Worker to Cloudflare's edge network and binds it to a public URL that
anyone, anywhere, can reach, independent of whether your laptop is even turned on.

Why does this guide recommend wrangler.jsonc over wrangler.toml for a project started now?

Cloudflare's own current documentation states that new Wrangler features will only be available to projects using
a JSON config file going forward. still works today and is what most existing tutorials use, but a fresh
project in 2026 is better served by deliberately choosing rather than defaulting to out of habit.

Why does this lab ask you to record your installed Wrangler version rather than the guide just stating one?

Several commands and flags used later in this lab (secret bulk operations, per version secret management, some
gradual deployment flags) are gated behind minimum Wrangler versions. Hardcoding a version number in a study guide
risks being wrong by the time you read it. Running yourself gives you the ground truth for
your own environment, and is the first thing to check if a documented command doesn't behave as described.

Why does this rung ask you to hit the deployed URL from your phone specifically, rather than trusting the curl response on your laptop?

A response on your laptop could, in principle, be explained by something local, a cached response, a misconfigured
hosts file, a dev tunnel you forgot was still running. Hitting the URL from a separate device on a separate network
(cellular, not your home WiFi) is the cheapest available proof that the Worker is genuinely reachable by a stranger
on the public internet, which is the actual claim this rung makes.

What's the difference in "durability" between something running under wrangler dev tunnel and a deployed Worker?

A dev tunnel exposes a process still running on your local machine, it disappears the moment you close the
terminal, your machine sleeps, or your network drops. A deployed Worker runs independently on Cloudflare's
infrastructure with its own lifecycle; it stays live whether or not your laptop is on. This distinction matters
directly in later rungs about who can affect production and how.

Terms used.

See./dictionary.md for: Worker, Wrangler, workers.dev
subdomain, config format (wrangler.toml / wrangler.jsonc), C3 (scaffolding tool).

Going deeper././environments/ index.md, the conceptual guide to what an "environment"
means, if you want the theory before or alongside this lab's hands on version././processes/environments and deploys/ index.md, the
process ladder this lab is the practical companion to././release management/ index.md, how deploys fit into a broader release
process once more than one person is involved.
Next./L02 two of everything.md, deploy a second Worker and declare one of them
production, in writing.


Part 6. Two Of Everything.

Two of Everything, and One of Them Is Production.
One config file. Two physically separate Workers. Only one of them gets to matter.

Tier: Novice
Lesson handle:

TL;DR.

You have one deployed Worker from Rung 1. In this rung you turn it into two, a staging Worker and a production
Worker, by adding an block to your Wrangler config. The mechanical fact that carries the whole
lab: that block does not create a config time toggle inside one Worker. It makes Cloudflare deploy a second,
distinct Worker script, physically named, with its own URL. You will deploy both,
list them in the dashboard, curl both from outside your laptop, and see with your own eyes that they are two
separate objects. Then you write down, in plain English, in the README, which one is production and what that
means. That sentence is not a formality. Every later rung in this lab exists to make it true.

Intuition.

Rung 1 gave you a Worker on the internet. That's one object. This rung asks: what does "staging" even refer to?
The tempting mental model is "one Worker, and a flag somewhere that says which mode it's in", like a NODE ENV
variable in a Node app, where the same running process just behaves differently. That model is wrong for Cloudflare
Workers, and it matters that it's wrong, because the whole isolation lab depends on staging and production being
things that can be pointed at different storage, given different secrets, and broken independently without
touching each other.

The actual model: is an instruction to Wrangler that says "when I deploy with,
build and deploy a different Worker script, named by gluing onto the top level name." Same source
code (for now, you haven't diverged it), same config file, but two separate deployed artifacts. Think of the config
file as a cookbook with a "production" chapter. The recipe printed on the page is not the same as bread cooling on
the counter. You are about to bake two loaves from the same book and confirm they are two loaves, not one loaf with
a label taped on.

What's actually happening.

When you write:

and run followed by, Cloudflare ends up with two Worker
scripts in your account, deployed by the plain, deployed by

That naming convention  is not cosmetic. It's the literal name Cloudflare
uses internally to address the script, for routing, for bindings, for logs, for. Two names
means two scripts means two independent things that can be deployed, broken, rolled back, and (in later rungs)
bound to different storage and given different secrets, entirely independently.

The equivalent in wrangler.jsonc is an env object:

Right now that production block is deliberately close to empty, you are not yet giving it different bindings or
secrets (that's Rungs 4 and 6). This rung is purely about the mechanical fact that declaring the block, and
deploying against it, produces a second physical Worker. Everything else you'll add to that block later rides on top
of the fact you're about to prove here.

Two things worth being precise about, so you don't carry a wrong belief into later rungs:
This alone is not isolation. A second Worker script with no bindings of its own, deployed from the same
config file, by the same person, from the same laptop, with no secrets configured yet, is still deeply coupled to
its sibling. Nothing here stops you from accidentally pointing both at the same KV namespace later, or deploying
staging code straight into the production script by fat fingering a flag. Rung 3 makes you inventory exactly what
is and isn't cut yet. This rung's job is narrower: prove the two scripts are distinct objects, and put the
human readable line in the sand, "this URL is production", that the rest of the lab holds you to.
Naming is not a security boundary. is a name Wrangler generated by string
concatenation. It has no special permissions and no extra protection by virtue of containing the word
"production." Anyone who can deploy can, with the same credentials, deploy, unless you go build a reason they can't (that's Rung 5). Don't let the name lull you.

One config, two deploy commands, two physically distinct Workers, the dotted line is the absence of a connection, not a connection.

Build it (do this now).

You're extending the same project from Rung 1. Don't start a new one, the point is one config, two deploys.

1. Open your Wrangler config and add the environment block.

If you're on wrangler.toml, add:

If you're on wrangler.jsonc (the house default from Rung 1), add:

Yes, it's empty. That's correct for this rung, an empty environment block still triggers the separate Worker
behavior on its own. You're not adding bindings, vars, or secrets yet.

2. Confirm you're pointed at the account you think you're pointed at.

You did this in Rung 1, but re check before a rung that creates a second live deployment, habit worth building now:

3. Redeploy the "staging" (no env) Worker, so you have a clean baseline.

Note the URL it prints, this is your staging Worker, e.g.

4. Deploy the production Worker for the first time.

Watch the output closely. Wrangler will print a different URL this time, (or however your top level name concatenates). If the name
printed is identical to step 3's, stop, something's wrong with your env block, re check the config before going
further.

(If you'd rather set the environment via an env var instead of a flag:
is the documented alternative to. Either is fine; pick one and be consistent, since a workflow
that sometimes uses the flag and sometimes the env var is exactly the kind of inconsistency that causes a wrong
deploy later.)

5. Go look at the dashboard.

Workers & Pages in the Cloudflare dashboard. You should now see two entries in your Worker list, not one Worker
with two "versions" or two "environments" nested under it, but two top level rows: and. Screenshot it or just note it, you're going to reference "I saw two rows" in the Prove It
section below.

6. Curl both, from your terminal, and diff the response headers.

Both should return your Worker's response. That's expected, they're running the same code right now. What you're
confirming here isn't different behavior (you haven't diverged the code), it's different addresses. Two URLs,
two DNS names, two independently reachable endpoints.

7. Write the production declaration into your README.

This is the non technical half of the rung, and it's not optional. Add a section, heading of your choice, something
like, that states, in plain sentences:
Which exact URL is production.
What "production" means for this lab specifically (it's a toy Worker, but treat the designation as real: this is
the one you will practice not breaking).
What you are promising never to do to it, at minimum: never deploy untested code straight to it, never point it
at throwaway/test data once Rung 4 gives it its own storage, never share its future secrets with staging.

Write this in your own words. The exercise is deliberately about you drawing the line, in writing, before any
technical isolation exists to enforce it, because in Rung 3 you're going to audit exactly which of your promises
are backed by a real mechanism and which are just discipline, and you want the "just discipline" list to start from
something you actually wrote down, not something implied.

Prove it.

The property you're proving here is narrow and entirely verifiable from outside: two independently deployed
Worker scripts exist, with two independent URLs. You are not yet proving isolation of data, secrets, or access, that's Rungs 4 through 6. Don't overclaim past what this rung actually establishes.
(no flag targets the top level/staging script by default in most configs, confirm which script it's reporting on by checking the name in the printed metadata) shows a deployment for.
Run the equivalent against production explicitly by scoping your commands with where the
command supports it, or by checking the dashboard entry for directly, its own deployment
history, separate from staging's.
The dashboard shows two rows, not one row with a sub view. If you only see one, your env block didn't take, re check the config file for a typo in / and redeploy.
Both curls in step 6 return HTTP 200 (or whatever your Worker returns) from two different hostnames. Note
both hostnames in your README next to the declaration you wrote.
Optional but worth doing once: in one terminal, in
another, then hit each URL and watch the request show up in only the matching terminal. This is a preview of
Rung 4's per environment tailing, but it's cheap to do now and it's convincing, you watch, in real time, a
request to staging never appear in production's tail.

What you can't yet prove, and shouldn't claim you've proven, is that these two Workers can't affect each other.
Right now they share the same config file, the same deploying human, the same account, and (since you haven't
touched bindings yet) potentially nothing keeping their future storage apart. That's exactly what Rungs 3 and 4
exist to build and test. This rung's proof is deliberately scoped to "they are two objects," full stop.

Produce the artifact.

By the end of this rung your repo/README should contain:
The updated Wrangler config, with the / block committed.
A README section naming:
the staging URL
the production URL
the one sentence declaration of what production means here
the short list of promises about what you will never do to it
Two live URLs, both responding, which you'll reference again starting in Rung 3's coupling inventory, that
inventory literally begins from "these are the two things being coupled or decoupled," so keep both URLs and both
script names somewhere you can paste from.

Keep the wording of the production declaration exactly as you wrote it, Rung 8's checklists and Rung 9's
attestation will both refer back to it, and it's more useful as evidence if it's the actual sentence you committed
here rather than something polished later.

Pitfalls.
Deploying the wrong one out of habit. Once both exist, plain (no flag) still targets the
top level/staging script. It is extremely easy, a week from now, to type intending production
and hit staging, or vice versa if you've reorganized which is top level. There is no technical guard against this
yet, that's exactly the gap Rung 5 (access control) and Rung 7 (CI with scoped tokens) exist to close. For now,
the only guard is your own attention: get in the habit of reading the URL Wrangler prints back after every deploy,
every time, and confirming it's the one you meant.
Assuming the empty block already isolates anything. It doesn't, see the "What's actually
happening" section above. An empty env block gets you a second script name and a second URL. Everything else
(separate storage, separate secrets, separate access) is still to come and won't happen by itself.
Custom domains before you've confirmed availability. Don't reach for a custom domain (shop.example.com)
for either environment yet. Whether Custom Domains require a paid plan or Cloudflare managed nameservers on your
zone isn't something this lab can assert either way, check the current Cloudflare docs yourself if you want one
later. URLs are enough to build and prove everything in this entire lab; don't spend rung 2 time
on a plan/DNS question that isn't load bearing yet.
Diverging the code between environments this early. Leave the Worker's code identical between staging and
production for now. The moment you start hand editing one and not the other, you lose the ability to cleanly
reason about "same code, different environment", which is exactly the property Rung 7's promotion pipeline
is built to guarantee later. Keep it boring here.

Common misconception.
"I set style, same running Worker, it just knows which mode it's in."

That's how environment variables often work in a long running Node process, but it is not what
does in Wrangler. There is no single running Worker that "knows" its mode. is a build/deploy time
instruction that produces an entirely separate script, uploaded separately, addressable separately, with its own
name. If you take away only one fact from this rung, take this one, it's the fact the rest of the lab is built on.
"Two Workers deployed from one config file are already isolated from each other."

Not yet, and don't let the dashboard's two clean rows convince you otherwise. Right now they share a config file,
a deploying identity, an account, and, until Rung 4, potentially the same storage if you ever add a binding at
the top level and assume it applies to both. Two objects existing is the precondition for isolation, not isolation
itself.

Check yourself.
You add (empty) to your config and run. What gets created?

A brand new, separate Worker script, named (e.g. ), with its own
URL. It is not a mode flag inside the existing Worker, it's a physically distinct deployed script.
You run plain (no flag) after adding the env block. Which Worker does it deploy to?

The top level, no env Worker, in this lab's convention, the staging one. The production script is
only touched by commands that explicitly target it ( or ).
Does having two separately named Workers mean staging can't affect production?

No. Naming and separate deployment are necessary but not sufficient. Nothing yet stops shared storage, shared
credentials, or a fat fingered deploy flag from coupling them. That's the subject of Rungs 3 through 6.
Why does this lab deliberately avoid setting up a custom domain in this rung?

Whether Cloudflare's Custom Domains feature requires a paid plan or Cloudflare managed nameservers wasn't something
that could be confirmed for this guide. Rather than assert something unverified, the lab sticks to
URLs, which are sufficient to prove every property this lab cares about. Check current docs yourself before adding
a custom domain later.
You wrote a README sentence naming the production URL and promising never to deploy untested code to it. Is that promise backed by a technical mechanism yet?

No, right now it's discipline, not enforcement. Rung 3 exists specifically to inventory which of your promises
have a real mechanism behind them (and to build one where there isn't) versus which remain "we're careful," and to
be honest about that distinction rather than assume good intentions will hold.
Two engineers on your team both have deploy access to your Cloudflare account. Right now, after this rung, is there anything stopping either of them from running directly?

No. Both and are reachable with the same account credentials at this point, naming a script "production" grants it no special protection. Building an actual barrier here is Rung 5's job.

Terms used.

See./dictionary.md for: Worker, environment, wrangler.toml/wrangler.jsonc, workers.dev
subdomain, binding, deploy target.

Going deeper././environments/ index.md, the conceptual model of what an "environment" is
and why software systems have them, if you want the theory behind what you just built././processes/environments and deploys/ index.md, the
organizational process ladder around environments and deploys at team scale, beyond a solo lab././release management/ index.md, how promoting a build between
environments gets managed once you have more than one team touching it././dns/ index.md, if and when you do pursue a custom domain for either environment,
this is the theory companion for the DNS side of that decision.

Next: L03 what isolation means.md, before adding anything else, write the coupling
inventory: every wire that could still connect these two Workers, and which ones you're about to cut.


Part 7. What Isolation Means.

What Isolation Actually Means, The Coupling Inventory.
Isolation is not a feeling you have about your setup. It's a list of specific wires, each one either physically cut or explicitly accepted, with your name on the decision.

Tier: Novice
Lesson handle: L03 what isolation means

TL;DR.

You now have two deployed Workers (from L02) and a README saying one of them is production. That sentence is a promise, not a fact. This lesson makes you write down every mechanism by which staging could reach into production, shared account, shared token, shared data store, shared queue, shared domain, shared config file, shared pipeline, shared logs, shared third party dependency, and for each one, decide: does it exist here, what cuts it, and what command proves it's cut. You commit the result as. Every later lesson in this lab (L04 through L09) is just you going down this list and doing the cutting and the proving, one row at a time.

Intuition.

Think about two apartments in the same building. "Isolated" doesn't mean "we're good neighbors and we don't bother each other." It means: separate locks, separate keys, separate breaker panels, separate water shutoffs, separate leases. You can state which of those exist and which don't. A fire marshal doesn't ask "do you trust your neighbor", they ask "show me the firewall between units, show me it's rated, show me where it has a gap."

Two Cloudflare Workers under and are not two apartments by default, they start out more like two rooms with a shared front door (the account), a shared electrical panel (the API token surface), and separate furniture (bindings, secrets, URLs). Rung 2 gave you the separate furniture. This rung is you walking the whole building with a checklist, room by room, marking what's actually separated and what still shares a wall.

The discipline that makes this a lab rung and not a reading rung: you don't get to write "isolated" next to a row until you can name the command whose output would prove it. If you can't name that command, the row isn't cut, it's a hope.

What's actually happening.

Cloudflare's mechanism (confirmed in L02) deploys and as genuinely separate Worker scripts, separate bindings, separate secrets, separate URLs, separate logs when you them by name. That's real. It is also not the whole picture, and a lab that stops there teaches a false sense of security.

Here is the honest ceiling, stated once and plainly so the rest of this lesson can be precise instead of hand wavy:

What environment blocks DO isolate (workload level, per Worker):
The deployed script itself, separate code artifact, separate URL
Bindings, KV, D1, R2, Durable Objects, queues, Hyperdrive, if you declare them separately per environment (Cloudflare's own docs are explicit that these are non inheritable; more on this in L04)
Secrets, per Worker, so and have entirely distinct secret stores (see L06)
Logs, attaches to one named script, so a tail session on one environment structurally cannot see the other's traffic

What environment blocks do NOT isolate, these live at the account level, above any block, and no wrangler.toml syntax touches them:
Billing and usage counters. Requests, CPU ms, KV reads/writes, D1 rows, all of it rolls up into the same account level free tier or paid quota. A runaway staging loop can eat the account's request allotment and degrade production's headroom.
The API token / credential surface. Any token scoped broadly enough to deploy or manage the account can touch both Workers, unless you deliberately scope a narrower token per environment (that's L05's whole job).
Account level settings. Account ID, any account wide configuration, apply identically to both.

So the one sentence version you should be able to say out loud after this rung: is a deployment boundary, not a security boundary. It gives you two objects. It does not, by itself, give you two blast radii. Genuine hard isolation, separate billing pools, separate credential universes, separate quota ceilings, requires separate Cloudflare accounts. This lab stays inside one account (that's the deliberately small, cheap design the source teaching asked for), which means your job for the rest of the lab is to cut every coupling that can be cut within one account, and write down, with a reason, the ones that structurally can't.

That's the coupling inventory. Ten candidate categories. For each: exists here? / cuts how? / proven by what command? / status.

Build it (do this now).
Create the inventory file in your lab repo root (or wherever L01/L02 put your project):
Set up the table. Open it and start with this header, you'll fill in one row per category below:

Status is always exactly one of: cut (verified gone), (identified, not yet done, you'll close these in later rungs), (cannot or will not be cut, and you say why).
Walk the ten categories. For each, think it through against your actual two Worker setup from L02 before you write the row. Don't copy this list mechanically, reason about your config.

Shared account. Both Workers live under one Cloudflare account ID. This is structural to the lab's design (one account, two Workers) and cannot be cut without spinning up a second account, which is out of scope for this rung, that's L10's territory. Mark it: "single account lab by design; billing/quota/token surface coupling accepted, revisit if this ever becomes real infrastructure."

Shared credential / API token. Right now, whatever token or login session you used to run for both environments in L02 is the same one. Does one token that can deploy staging also deploy production? Almost certainly yes today. Mark, you'll scope a narrower per environment token and prove the refusal in L05.

Shared data store, KV. Open your wrangler.toml/wrangler.jsonc. Did L02 declare a binding only at the top level? If so, both environments are currently pointing at the same namespace id (or neither has one yet). Check this now:

Look at the ids. If your config has one block with no per environment override, staging and production writes land in the same namespace, that's a live coupling, not a hypothetical one. Mark, cut in L04.

Shared data store, D1. Same check:

If you don't have D1 wired up yet, mark "not applicable yet" rather than forcing a row, don't invent bindings you haven't built.

Shared data store, R2 / Durable Objects. Same question, same method: open the config, see if a binding is declared once at top level (shared) or per environment (separate). Mark accordingly.

Shared queue. If your Worker has no / yet, mark not applicable. If it does, same inheritance check as above.

Shared cache. Cloudflare's edge cache is account/zone scoped by default unless you're doing something explicit with Cache API keys per Worker. For this lab's small scope, note whether your Worker touches the Cache API at all; if not, mark not applicable rather than inventing a coupling that doesn't exist.

Shared domain / zone. Are both Workers currently reachable only via subdomains (per L02's guidance), or did you attach a custom domain to one? If both are on, the "domain" coupling is minimal, different subdomains, no shared zone config to speak of. If you attached a custom domain to production, note who controls DNS for that zone, that's a preview of the "second forgotten route" you'll dig into properly in L05.

Shared config file. This one is subtle and worth sitting with. wrangler.toml (or ) is one file containing both and blocks. Is that itself a coupling? Yes, in a specific sense: a single fat fingered edit to the top level name or a shared top level binding can silently affect both environments' next deploy, because top level settings inherit downward unless explicitly overridden per environment. This is real and worth its own row, mark it: "single config file is the lab's design; the risk is inheritance mistakes, not runtime coupling, mitigated by the non inheritance rule for bindings/secrets (see L04) and by always deploying with an explicit env flag, never relying on default env."

Shared deploy pipeline. Right now you (a human, from your laptop) deploy both environments by hand. Is that "shared"? Yes, the same fingers, same laptop, same terminal history can run either deploy command. Mark: you'll separate this into CI with environment scoped tokens in L07, and eventually revoke your laptop's production deploy ability entirely.

Shared observability sink. Check:

versus

(substitute your actual names). Two separate terminal sessions, two separate streams, because tail attaches to one named script. This one you can mark cut right now, today, because the proof is trivial to run. Do it, open two terminals, tail each, and hit each Worker's URL with curl from a third terminal. Confirm each tail only shows its own traffic.

Shared third party dependency. Does your Worker call out to any external API (a weather API, an auth provider, anything)? If both environments currently use the same upstream API key for that dependency, that's a real coupling, staging traffic and production traffic are indistinguishable to the third party, and a staging bug could exhaust a shared rate limit or quota on that external service. If you haven't added any external dependency yet, mark not applicable; you'll build this out for real in L06's exercise.
Fill in every row with your actual findings, not the hypothetical example above, run the commands, look at your real config, write down what you actually see.

Prove it.

The proof standard for this rung is specifically about the tail coupling, since it's the one thing on this list you can fully verify today without deferring to later rungs:
Run in one terminal and in another.
From a third terminal, curl the staging URL, then the production URL.
Confirm: the staging tail shows only the staging request, the production tail shows only the production request. Paste that transcript (or a screenshot description) as evidence under the "Proof command" column for that row.

For everything else on the list, the honest proof standard right now is inspection, not elimination, you're not expected to have cut the KV/token/pipeline couplings yet, only to have correctly identified whether they exist and marked them with the command that will prove the cut once you do it (that command lives in the later lesson that does the cutting, cite it by lesson number in your notes so future you knows where to go). Where a property genuinely cannot be proven from outside this account (e.g., "is the account itself definitely a single blast radius unit") the next best evidence is Cloudflare's own documented statement that billing/usage/token surface are account scoped, that's not a command you run, it's a fact you cite, and the honest thing is to say so rather than invent a check that doesn't exist.

Produce the artifact.

Commit to your lab repo. It should have all ten (or however many apply) rows filled in, each with a status of cut, or, never blank, never "probably fine." This file is not a one time exercise: you'll come back and flip rows from to cut as you complete L04 through L07, and L09's adversarial pass will specifically re walk this same list trying to prove your cut markings wrong.

Dotted lines are the couplings this rung inventories, solid separation (bindings, secrets, URLs) is what L02 already bought you; the account level box is the ceiling no block can cut.

Pitfalls.
Writing "isolated" without a command. If you can't say what you'd run to check it, it's not a row you get to mark cut. Leave it and move on.
Confusing "I haven't looked" with "not applicable." Not applicable is for bindings/features you genuinely haven't built yet. If a KV namespace exists and you didn't check whether it's shared, that's (or worse, an unknown), not not applicable.
Treating the single account as a solvable problem this rung. It isn't, in this lab's scope. Accept it with a reason and move on, don't spend this rung trying to spin up a second Cloudflare account; that's L10.
Skipping the config file row because "it's just one file." The single file structure is exactly where inheritance mistakes hide (a top level binding both environments silently share). That's precisely why it gets its own row.
Marking the tail coupling cut without actually running the two terminal test. This is the one row you have zero excuse for leaving unverified, the commands are two lines each.

Common misconception.
"We use environments, so staging and production are isolated."

Environments give you two separate Worker scripts with separate bindings, secrets, and logs, real and valuable. They do not, by themselves, separate billing, quota, or the credential surface that can deploy either one. Isolation is the specific list of what's been cut, not the existence of an block.
"If nothing has gone wrong yet, the boundary must be solid."

Absence of an incident is not evidence of a cut coupling, it's evidence you haven't stress tested it yet. That's exactly what L09's adversarial pass is for: actually trying to cross each row on this list and writing down what happened.

Check yourself.

Q1: You define in wrangler.toml. Does this alone stop staging traffic from consuming the account's shared request quota?

No. Requests, CPU ms, and storage operation counters roll up to the account regardless of which environment generated them. The environment block separates the scripts, not the billing/usage pool. This is one of the rows you mark for a single account lab.

Q2: Your wrangler.toml has one top level block and no per environment override under. What's the coupling risk?

Both environments point at the same KV namespace id, a write from staging is a write to what production reads. This is a live, active coupling (not hypothetical), and it's the exact gotcha L04 is built to fix by giving each environment its own block with a distinct id.

Q3: Why can be marked cut today, while the API token coupling has to stay until a later rung?

tail attaches to one named deployed script, the separation is structural and provable with a two terminal test you can run right now. The token coupling requires actually minting a new, narrower scoped token and testing that it's refused for the other environment, work that hasn't happened yet, so the honest status is, not cut.

Q4: What's the difference between "accepted with reason" and "to cut"?

means the coupling is real and eliminable, and a specific later step in this lab will remove it, you're just not there yet. means the coupling is structural to the lab's chosen scope (one account) and won't be removed without a bigger change (separate accounts) that's out of scope right now, but you say so explicitly instead of leaving it unaddressed.

Q5: Is " is a deployment boundary, not a security boundary" too strong a claim?

No, it's Cloudflare's own documented distinction: environment blocks are non inheritable for bindings/secrets and produce a separate Worker script, but nothing in the environment mechanism touches account level billing, quota, or credential scope. The precise claim is that real security isolation (separate blast radius, separate quota pool, separate credential universe) requires separate accounts; environments alone give you separate workloads within one.

Q6: You haven't wired up a queue or R2 bucket yet. What goes in that row of the inventory?

Mark it "not applicable yet" rather than either skipping the row or inventing a coupling. When you do add that binding in a later rung, come back and add the real row then, don't retroactively pretend you inventoried something that didn't exist.

Terms used.

See./dictionary.md for: environment, binding, blast radius, non inheritable, workload isolation, account level scope.

Going deeper././secrets management/ index.md, the conceptual treatment of secret custody this lab's L06 makes you build././production access discipline/ index.md, the theory companion to the access chain tracing in L05././multi tenancy/ index.md, the same coupling inventory instinct applied to isolating tenants instead of environments././threat modeling/ index.md, the adversarial pass discipline this rung's inventory sets up for L09
Next: L04 trace the data flow.md, cut the KV/D1/R2 rows for real and prove the data boundary empirically


Part 8. Trace The Data Flow.

Trace the Data Flow, Prove No Read or Write Crosses.
Give staging and production their own storage, write a distinctive value on one side, and prove, with a failed
read, not a promise, that the other side never sees it.

Tier: Intermediate
Lesson handle: L04 trace the data flow

TL;DR.

Add a KV namespace and a D1 database to your two Workers (from
L02), but give staging and production different namespace/database IDs. This is not
automatic: Cloudflare does not inherit bindings or vars from the top level config into an block, you
must declare and again, inside each environment, pointing at different
resources. Get this wrong and the common failure isn't a crash, it's silence: both environments quietly share (or
one quietly points at nothing). Then prove the boundary the only way that counts: write a marked value through
staging, try to read it through production, watch it miss. Do the same with against logs. Ship a
diagram and a transcript as the artifact, this rung is where "isolation" stops being a claim and starts being a
receipt from L03's inventory.

Intuition.

You already know this failure mode from ordinary software: a shared global, a singleton cache, a file two
processes both read. The bug isn't in the code that uses the value, it's in the wiring that decided two things
which should be separate would share a source. Cloudflare environments have the exact same trap, just at the
infrastructure layer instead of the variable layer, and it's sneakier because the top level config does inherit
most things, routes, workers dev, general settings, so it's natural to assume bindings inherit too. They don't.
This lesson is about the one line in the docs that matters most for this whole guide: bindings and vars are
non inheritable, full stop, and if you don't re declare them per environment you either get a hard failure (binding
doesn't exist) or, worse, a soft one, where staging and production both happen to reference the same underlying
KV namespace because you copy pasted an ID and forgot to change it. Silence is worse than a crash here, because
silence is a boundary that has already failed and nobody noticed.

What's actually happening.

Recall from L02: doesn't retag your Worker, it deploys a second, distinct Worker script named. That's true for the code. Storage bindings are a second, independent axis, and the rule is
different: most general settings inherit from top level into an environment block, but bindings
(kv namespaces, d1 databases, r2 buckets, durable objects, queues, hyperdrive) and vars/secrets do
not. Cloudflare states this plainly: bindings and environment variables are non inheritable and must be specified
per environment.

Concretely, if your top level config has:

and you add an block with no entry, production does not
inherit MY KV pointed at. Depending on Wrangler version and exact config, you'll either get
a deploy time or runtime error that the binding doesn't exist, or, the dangerous case, you'll have copied the
top level block into the environment block by habit and left the same id in both places, in which case both
environments are now durably wired to the same KV namespace and every read/write from either side lands in one
shared bucket. Nothing crashes. The isolation is just gone.

The fix is mechanical once you see it: every environment gets its own entry with its own
id, its own entry with its own database id, and so on for every binding type you use. Same
binding name (so your code doesn't need branches to know what to call it), different
underlying resource. That's the whole pattern, and it's the same pattern for R2 buckets, Durable Object bindings,
queues, and Hyperdrive.

Same binding names, different underlying resource IDs per environment, the dotted lines are the reads/writes that must never happen.

Build it (do this now).

You're extending the two Workers from L02. Work through both KV and D1 so you've seen the pattern apply to a
key value store and a relational one.
Create two KV namespaces (one per environment).

Each command prints a namespace id. Write both down, you'll paste them into config next. If your Wrangler
version doesn't accept on this subcommand, create two namespaces with distinct names instead (e.g., ) and use whichever IDs come back; the goal is two physically
separate namespaces, however you get there, confirm the current command shape in the Cloudflare docs if it
differs from this.
Wire them into the config, per environment, not top level.

In wrangler.jsonc (or, the pattern is the same, only the syntax differs):

Notice there is no top level block at all in this version, that's deliberate, so there's
nothing ambiguous to accidentally inherit. If you want a "local dev" top level binding too, that's fine, but keep
its id a third, separate namespace, not a stand in for either environment.
Create two D1 databases and repeat the pattern.

Each prints a database id. Add both, per environment:
Write a tiny handler that touches both bindings.

Add a route to each Worker's code (same code, deployed twice, that's the point) that can do a PUT then GET
against MY KV and a trivial insert/select against MY DB. Keep it minimal: a query param that
writes to KV under a fixed key, and a plain GET that reads it back. This doesn't need to be production quality
code, it exists purely so you have an externally triggerable read and write on each side.
Deploy both.
Write a distinctive marker through staging.

Confirm the read back on staging's own URL shows. This step just proves staging's own
round trip works, it isn't the isolation proof yet.

Prove it.

This is the center of the lesson. Three separate proofs, each with a command and an expected output.

Proof 1, KV does not cross. Hit production's read endpoint (the same code, the other deployed Worker):

Expected: production returns empty / not found / whatever your handler's "no value" response is, not. If production returns the staging marker, your block is
pointed at the same id as staging's, go back and check the two IDs are actually different strings, not the same
ID pasted twice.

Proof 2, reverse direction. Write a different marker through production, then read it from staging:

Expected: staging still shows (its own earlier write), never. Proving both
directions matters, a namespace can be wired wrong asymmetrically (e.g. production accidentally reads staging's
namespace but not vice versa), so check both.

Proof 3, D1 does not cross. Repeat the same write/read pair against your D1 backed route. Insert a
distinctively valued row via staging, query for it via production, confirm zero rows. Insert a different marker via
production, query for it via staging, confirm zero rows.

Proof 4, logs don't mix. Open two terminals:

attaches to one deployed Worker script by name, since each environment is a separately named
Worker, tailing is inherently per environment; there is no "tail everything" mode to worry about here. Fire a
request at staging and confirm only the staging pointed terminal shows it; fire one at production and confirm only
that terminal shows it. Useful flags if you want to narrow the stream further, status
ok error canceled search sampling rate.

Where this proof runs out, for persisted/queryable logs beyond live tail (Cloudflare's Logpush or Workers Logs
product), I don't have verified command syntax for how per environment scoping is configured there. Don't take my
word for exact commands; check the current Cloudflare docs before configuring that layer, and treat live tail
as your verified proof for this rung.

What you cannot prove from outside: that there is no third code path (a cron trigger, a queue consumer, a
Durable Object) quietly wired to the wrong namespace. The four proofs above cover the request response paths you
built. If you add more binding types later (queues, Durable Objects, Hyperdrive), each one needs its own
write here read there proof, the pattern is identical, but the proof doesn't generalize automatically just because
KV and D1 passed.

Produce the artifact.

Keep two things from this rung:
The data flow diagram, the Mermaid diagram above, adapted to your actual binding names and resource IDs
(redact the actual ID strings if you're putting this somewhere shared; the shape is what matters).
A transcript of the crossing attempts, literally paste the four curl/tail command blocks above along with
their real output into a file ( or similar) and commit it. This is not
busywork: it's the piece of evidence that turns "I set up two KV namespaces" into "I watched the cross read
fail." Reference it back into the Rung 3 coupling inventory, mark the "shared
data store" line as cut, with this transcript as the evidence.

Pitfalls.
Copy pasting the top level block into an environment and forgetting to change the ID. This is the single
most likely mistake in this whole lesson, the config parses fine, the deploy succeeds, and the bug is invisible
until you specifically test cross reads.
Leaving a top level block "for convenience" and assuming environments inherit it. They
don't. If you want a shared local dev binding, make it a third, clearly separate namespace, don't let it double
as a stand in for staging or production.
Forgetting a binding type entirely. If you add R2 or a Durable Object class later and only remember to
re declare it in one environment's block, that environment errors (binding missing) while the other silently has
no such storage at all, different failure, same root cause.
Durable Object migrations. The first time you introduce (or rename) a Durable Object class you need a
block (tag, plus new sqlite classes or new classes), this is a one time step per class,
separate from the per environment binding declaration, and easy to forget if you're focused on the KV/D1 pattern.
Testing only one direction. Writing through staging and confirming production can't see it feels like proof,
but an asymmetric misconfiguration (production somehow can read staging, staging can't read production) will
pass a one directional test. Always do both directions.

Common misconception.
"I declared the environment block, so it inherits everything from the top level config, including my KV
namespace.", No. Routes, workers dev, and most general settings inherit. Bindings and vars/secrets are
explicitly non inheritable per Cloudflare's own documentation, every environment needs its own, and entries, each pointing at a different underlying resource
if you want real separation.
"If the deploy succeeds without an error, the bindings must be wired correctly.", A successful deploy only means
the config is syntactically valid and the referenced IDs exist somewhere in your account. It says nothing about
whether staging's ID and production's ID are different resources. Only a cross read test proves that.

Check yourself.

Q1. You add to your config but declare no block, even though a top level block exists. What happens to production's MY KV binding?

It does not exist / is not inherited from the top level block. Depending on your Wrangler version you'll get a
deploy time or runtime error that the binding is missing, bindings and vars are explicitly non inheritable, so
each environment must declare its own.

Q2. Your cross read test shows production returning the staging marker you wrote. What's the most likely misconfiguration, and where do you look?

The id in is the same string as the id in, almost always from copy pasting the block and forgetting to swap the ID. Check
both id values side by side.

Q3. Why is testing only "write via staging, read via production" insufficient to prove isolation?

Because the wiring can be asymmetric, one environment might correctly point at its own namespace while the other
accidentally points at the first one's. Only testing one direction can pass even when the boundary has a real hole
in the other direction. Test both directions.

Q4. Does ever show a request that hit?

No, tail attaches to one specific deployed Worker script by name, and because each environment is a physically
distinct Worker, tailing is inherently per environment. There's no shared stream to accidentally include the other
side's traffic.

Q5. You need persisted, queryable logs (not just live tail) split cleanly per environment. Can this lesson tell you the exact commands?

No, the exact current Logpush/Workers Logs configuration syntax and its per environment scoping wasn't
independently verified for this guide. Treat live tail as your verified proof for this rung, and check current
Cloudflare docs before configuring persisted logging.

Q6. You add a Durable Object binding to both environments and it fails on first deploy even though the binding name and class name match on both sides. What's the likely missing piece?

A block, the first time a Durable Object class is introduced (or renamed), Cloudflare requires a
migrations entry (tag, plus new sqlite classes or new classes) separate from the per environment binding
declaration itself.

Terms used.

See the dictionary for: binding, KV namespace, D1 database, non inheritable config,
Durable Object migration.

Going deeper.
L03, What Isolation Actually Means: the coupling inventory this rung closes one
line of ("shared data store").
L05, Trace the Access Control Chain: next rung, who can cause a write, not
just where it lands.
L06, Secret Custody: the credentials that let a Worker reach external data stores,
not just Cloudflare native bindings././secrets management/ index.md and././data custody/ index.md: the conceptual companions on how data and secrets
should be handled generally, versus this lesson's build and prove version for one specific pair of environments././multi tenancy/ index.md: the same "no shared storage between tenants"
problem at a different scale, worth reading once this pattern is fresh././database migrations schema evolution/ index.md:
what changes once your D1 database has a real schema instead of one test table.


Part 9. Trace The Access Chain.

Trace the Access Control Chain, Human to Production Change.
Write down every step between "a person decides to change production" and "production is different," then deliberately snap one of those steps and read the refusal.

Tier: Intermediate
Lesson handle: L05 trace the access chain

TL;DR.

You're going to write out the literal, mechanical sequence that turns a human decision into a live change on your production Worker, not "I run," the actual chain of who can do what to what. Then you'll mint a Cloudflare API token that is deliberately too weak to complete that chain, try to deploy with it, and paste the refusal into your notes. Then you'll trace a second chain that doesn't go through Wrangler at all: whoever controls DNS/the zone can point your production hostname somewhere else entirely, without ever touching your Worker script. Two independent routes to changing what a visitor sees as "production." You need to know both, and you need to have watched at least one of them get refused.

Intuition.

You already believe your token is scoped correctly. You believe DNS is locked down. Believing isn't the standard here, L03 already set that: isolation is a property you prove, not a belief you hold. A permission boundary is a piece of infrastructure like any other. If you've never watched it say no, you don't know it works, you know it hasn't been tested. This lesson is the access control analog of L04's "write via staging, read via production, confirm the miss": instead of proving data can't cross, you're proving that a credential scoped for staging can't cross into changing production, and that you know every other door into "production" besides the one you use every day.

What's actually happening.

Cloudflare's authorization model for API access (which is what Wrangler uses under the hood, whether you're logged in interactively or using a token) is API tokens scoped to permission groups, applied at either the account level or the zone level. A token isn't "admin" or "not admin", it's a named bundle of specific permission groups (e.g. "Account Workers Scripts Edit") bound to a specific account and optionally a specific zone.

For your lab, two concrete permission groups matter, sufficient for a steady state redeploy of a Worker whose KV/D1/R2 resources already exist. This is the day to day "ship a code change" permission.
First deploy provisioning, if a deploy is going to auto create bindings by name (a KV namespace, a D1 database, an R2 bucket that doesn't exist yet), the token additionally needs edit rights on each resource type actually being created, as applicable.

The discipline Cloudflare's own guidance points at: scope the token to the single account you're deploying into, and grant only the permission group(s) the deploy recipe actually needs. Don't reach for the broad "Edit Cloudflare Workers" template token because it's the first thing the dashboard offers you, that template is convenience, not the least privilege answer.

Here's the part of the chain most people never draw: your personal login is not the same object as your deploy token. When you ran in L01 and L02, you were authenticated as you, with whatever your account membership grants you, which is usually much broader than "Workers Scripts Edit." The chain from human to production change, fully drawn, looks like this:

One config, one command, but which credential is behind it determines whether "no mechanism" actually holds.

Notice the middle branch is the uncomfortable one: when you deploy as yourself, interactively, the fact that the deploy succeeds tells you almost nothing about whether your access is well scoped, because your personal account access is broad enough to succeed at nearly anything. The only way to actually observe the boundary is to test a credential that is supposed to be narrower than you are, and watch it get told no on the thing it shouldn't be able to do, and told yes on the thing it should.

That's the proof step people skip, per the source teaching: mint a deliberately under scoped token, run a deploy with it, and read the refusal. Reading a real 403 (or whatever Cloudflare's actual error surface is, you're about to find out) is the only thing that turns "I scoped this token narrowly" from a claim into a fact.

The second, forgotten route.

Wrangler and API tokens govern who can change the Worker script. They do not govern who can change what a hostname points at. If your production Worker is reachable at a Custom Domain or a route bound to a zone, then whoever controls that zone's DNS records and route configuration can redirect or replace what "production" serves, without ever touching your Worker, without ever running, and without needing any Workers scoped permission at all. They'd need Zone level permissions instead (DNS edit, or the Workers Routes permission group depending on the attachment mechanism), a completely separate permission surface from the Account level Workers Scripts permission above.

This matters because it means "I locked down who can deploy the Worker" is not the same claim as "I locked down who can change what production means." Two independent chains, two independent sets of credentials, two independent things to audit:

Two independent routes converge on the same outcome, auditing one and ignoring the other is a false sense of security.

If your lab so far only used a URL (per L02's design constraint, since custom domain availability on your plan wasn't confirmed), Route 2 is narrower for you right now, there's no custom DNS record to hijack. Still trace it and write down what it would look like, because the moment you or anyone else attaches a real domain to this Worker, Route 2 becomes live, and it needs to be inventoried the day it's created, not discovered later.

Build it (do this now).

Step 1, Write the chain in your own words, before touching Cloudflare.

Open a new file in your lab repo and write, in your own words, the answer to: "starting from me deciding to change production, what is the exact sequence of systems and permissions that has to say yes before production is different?" Do this from memory first, don't look anything up yet. This is the "state your assumptions explicitly" step; you're about to find out which of them are right.

Step 2, Go create a narrowly scoped token.

In the Cloudflare dashboard, create a new API token (not your personal login) scoped to only, restricted to your single account, with no KV/D1/R2/zone permissions attached. Name it something unambiguous, e.g.

Step 3, Authenticate Wrangler with the scoped token instead of your personal login.

Wrangler reads an API token from the CLOUDFLARE API TOKEN environment variable (this is Cloudflare's standard mechanism for non interactive/token based auth, distinct from the OAuth flow you used in L01). Set it for one shell session only, don't leave it in your permanent environment:

should now report you're operating under a token, not your logged in user, confirm this before proceeding, since if it still shows your personal identity the token isn't actually being used and the rest of this exercise proves nothing.

Step 4, Prove the scoped token CAN do the thing it's scoped for.

This should succeed, it's a steady state redeploy of a Worker whose bindings already exist, which is exactly what covers. Confirm the staging URL still serves correctly afterward.

Step 5, Break it on purpose: try something the token is NOT scoped for.

Pick an action outside the token's permission group. The cleanest options, in order of ease:
If you have anything not yet created (a new KV namespace, a new D1 database) referenced in a wrangler config change, deploy that change with this token and expect a provisioning failure, since the token has no KV/D1/R2 edit rights.
Alternatively, and this is the sharper test of the actual proof step the source teaching calls for, go back to the dashboard and edit the token down further, to zero permission groups, or to a permission group that has nothing to do with Workers at all, and rerun.

Either way, run the command and capture the exact output, not a paraphrase. Whatever Cloudflare's API returns, a 403, an "Authentication error," a specific error code, copy it verbatim into your notes. This is the artifact the whole lesson is for.

Step 6, Revert.

Confirm you're back to your personal login before doing anything else in this session. Then go delete or disable the deliberately broken token in the dashboard so it doesn't linger as a discovered attack surface.

Step 7, Trace Route 2 on paper.

You likely have no custom domain attached yet, so this step is a written trace, not a live break, and that's fine, note it as such. Answer explicitly: who has access to the Cloudflare account's DNS/zone settings for any zone you might attach this Worker to later? Is it the same person/token as who can deploy the Worker, or different? If your account currently has exactly one human (you) with access to everything, write that down too, "the boundary is currently unaudited because there's only one identity" is an honest, useful line for the coupling inventory, not a thing to gloss over.

Prove it.

The property under test is: a credential scoped for one job cannot do a different job, and I have watched it fail, not just configured it to fail.
Positive proof: Step 4's succeeded under the scoped token. This confirms the token is live and correctly grants what it should, a token that fails at everything isn't proof of good scoping, it's proof of a broken token.
Negative proof: Step 5's failed command, with the verbatim error output pasted into your notes. This is the load bearing evidence. A permission boundary you have never watched refuse something is an assumption, per the standard this whole lab holds you to, until Step 5, "the token is scoped correctly" was still a claim.
What you cannot prove from inside this lab alone: whether every other token or account member in your Cloudflare account is similarly well scoped. This exercise proves the scoping mechanism works and that you know how to test it, it does not audit your entire account's credential surface. If this were a real team, the next best evidence beyond this lab is an account level audit: list every API token and account member, and for each, answer the same question you just answered for. Note that as future work rather than asserting it's covered.
Route 2's proof is honest incompleteness: if you have no zone attached, you cannot empirically break DNS level access the way you broke the token. The next best evidence is the written trace from Step 7, explicit about who currently holds that access and that it hasn't been tested, don't let the write up imply it's been proven when it's been reasoned about.

Produce the artifact.

Commit to your lab repo with these sections:
The chain, in your own words (from Step 1, kept as originally written, don't retroactively "fix" it once you learn the real answer; the gap between your first guess and the verified chain is itself useful data).
Verified chain, the corrected version after Steps 2 6, naming the actual permission group(s) involved and the actual command sequence.
The refusal, verbatim, the exact error text from Step 5's broken command. Not paraphrased.
Route 2 trace, who controls DNS/zone access today, whether it's the same identity as who deploys, and whether this has ever been tested (it probably hasn't, say so).
One line for the coupling inventory from L03: add or update the row for "shared credential / API token surface" with what you now know.

Pitfalls.
Testing the boundary while logged in as yourself. If you never switch off your personal login, every command you run succeeds regardless of scoping, and you've learned nothing about the boundary, only about your own broad access.
Leaving CLOUDFLARE API TOKEN set in your shell profile. Export it for the one session, unset it after. A stray token in / is exactly the kind of secret custody mistake L06 is about to cover in depth.
Paraphrasing the refusal instead of pasting it. "It said access denied" is not evidence. The literal text, including any error code, is what makes this an artifact instead of a recollection.
Forgetting to delete the deliberately broken token afterward. A token you weakened for a test, left alive in the dashboard, is now a slightly confusing extra credential sitting in your account for no reason. Clean it up.
Treating Route 2 as covered because Route 1 is locked down. They are different permission surfaces (Account level Workers Scripts vs. Zone level DNS/Routes). Auditing one says nothing about the other.
Assuming the broad "Edit Cloudflare Workers" template token is fine because it's Cloudflare's own default. It's a convenience default, not a least privilege recommendation, Cloudflare's own guidance is to scope down from it.

Common misconception.
"I use for both staging and production, so my deploy access is already environment scoped the same way my Workers are."

No, the Worker is environment scoped (separate script, separate bindings, per L02 L04). The credential you use to deploy it is a completely separate object with its own permission scope, and by default (your personal login) it is not scoped per environment at all, it can deploy to staging and production equally, because Cloudflare's account level permission groups don't inherently know or care which a given targets. If you want the credential itself to distinguish staging from production, you have to build that distinction deliberately (separate tokens, or process discipline about which token is used for which environment), it does not fall out of the environment blocks for free. L07 picks this up directly when it moves deploys into CI with genuinely separate staging and production tokens.
"A 403 error means my whole security setup works."

A single refusal proves that one under scoped credential was correctly refused for one over reaching action. It's real evidence, and better than nothing, but it's a sample size of one. Don't let it stand in for an audit of everyone else's access in the account.

Check yourself.
Your personal session can deploy to both staging and production. Does that mean your account has poor environment isolation?

Not necessarily, it means your personal credential's scope isn't environment aware, which is normal and expected for a human operator. Environment isolation (L02 L04) is about the Worker scripts, bindings, and data being physically separate. Credential scoping is a separate axis: if you want deploy access itself to be environment scoped, you need separate tokens per environment (which L07 builds), not just separate Workers.
What's the minimum permission group needed to redeploy an existing Worker whose KV namespace already exists?. No KV/D1/R2 permission is needed for a steady state redeploy, those are only required when the deploy is auto provisioning a binding that doesn't exist yet.
Why is watching a deploy succeed under your personal login weak evidence about your access control scoping?

Because your personal account access is typically broad, it will succeed at nearly anything regardless of whether any particular permission boundary is correctly configured. A success under broad access tells you the action is possible, not that access is well scoped. Only testing with a deliberately narrower credential, and watching it get refused on the thing it shouldn't do, is evidence the scoping actually holds.
Name a way production could change without anyone running.

Whoever controls the zone's DNS records or route/custom domain configuration can repoint the production hostname to serve something else entirely, a different Worker, a different origin, without touching the Worker script or using any Workers scoped permission at all. That's Route 2: a Zone level permission surface, independent of the Account level Workers Scripts permission Route 1 relies on.
You minted a token scoped only to and a first deploy that tries to auto create a new KV namespace fails under it. Is that a bug in your token?

No, that's the token working correctly. Auto provisioning a new binding requires the relevant storage edit permission group (e.g. ) in addition to. A token scoped only for steady state redeploys is supposed to fail at first deploy provisioning; that failure is the proof of correct least privilege scoping, not a defect to fix by broadening the token.
Your dashboard shows only one human account member with full access to everything, and no separate tokens ever created before this lesson. Is that a finding for your coupling inventory, or nothing to note?

It's a finding, write it down as "accepted with reason" or "to cut," per L03's inventory standard, rather than silently passing over it. A single identity with unaudited broad access to both the Workers surface and the zone/DNS surface is exactly the kind of unexamined coupling this lesson exists to surface, even when, especially when, it's just you.

Terms used.

See./dictionary.md for: API token, permission group, zone, Custom Domain, route, account level vs. zone level permission, least privilege.

Going deeper././production access discipline/ index.md, the general discipline of who gets to touch production and how that access is granted, reviewed, and revoked, independent of any one platform's token model././authorization/ index.md, the broader theory of permission models, scopes, and least privilege design that Cloudflare's permission groups are one instance of././secrets management/ index.md, how the token itself (its value, not just its scope) should be stored and rotated; this lesson is about what the token can do, L06 is about how it's kept././dns/ index.md, for a fuller picture of Route 2: how zones, records, and nameserver delegation actually work underneath "whoever controls DNS."
L04 trace the data flow.md, the sibling proof for data instead of access: same standard, different chain.
L06 secret custody.md, next rung: what happens to secrets once a scoped credential can reach them.
L07 the deploy pipeline.md, where this lesson's scoped token graduates into two permanent, genuinely separate CI tokens with a production approval gate.


Part 10. Secret Custody.

Secret Custody, Write Only by Design.
A secret you can read back is a secret someone else can read back too. The design goal is a value that goes in and never comes out.

Tier: Intermediate
Lesson handle:

TL;DR.

Secrets in Cloudflare Workers are per Worker, not per account, and because makes a physically separate Worker (Rung 2), secrets are effectively per environment too. You set them out of band from your config file with, which prompts on stdin and refuses to take the value as a CLI argument, on purpose. There is no command that reads a secret's value back, shows key names only, forever. That one constraint reshapes everything downstream: "verify the secret" means exercising it or re putting it, never cat ing it. Today's build: give staging and production genuinely different credentials to a small dependency you control, then hand production the staging credential and watch it get refused.

Intuition.

Think about the two other chains you've already traced in this lab. Rung 4 (data flow) was about whether a read or write could cross the boundary. Rung 5 (access control) was about whether a person or pipeline could cross the boundary. This rung is about a third, different kind of thing crossing: a credential. A credential is dangerous precisely because it's small, copyable, and outlives the person who typed it. If your staging Stripe key, staging DB password, or staging third party API token is even byte identical to production's, then the "isolation" you built in Rungs 2 5 is cosmetic, anyone (or anything) holding the staging value already holds the production value too.

So the standard for this rung isn't "secrets are stored somewhere safe." It's "the staging credential is a different string than the production credential, and the thing on the other end enforces that difference." You're not just hiding the secret. You're making sure two different secrets exist and that presenting the wrong one gets rejected by something outside your own Worker's control, because a check inside your own code is a check you could accidentally delete.

What's actually happening.

A few facts, exactly as documented, that determine how you'll work today:
Secrets are per Worker, not per account. There's no such thing as "the account's STRIPE KEY", each deployed Worker script has its own secret store. Since and are two distinct Worker scripts (Rung 2), they necessarily have two distinct secret stores, even if you never think about it that way.
Secrets are set out of band from the config file. They never live in wrangler.jsonc/wrangler.toml. That's what separates a secret from a var: a var is plaintext config, hostnames, feature flags, log levels, fine to commit to git and read in a PR diff. A secret is encrypted at rest and set through a side channel (CLI, dashboard, or API) precisely so it never shows up in a diff, a, or a clone of the repo.
prompts on stdin. It does not accept the value as a CLI argument. This is deliberate, not an oversight, a value passed as would sit in your shell history (, PowerShell's ) and in the process list any other user on the machine could read ( catches CLI args). Prompting for stdin input avoids both.
Secrets are per environment, using / on /. There's also a newer / / family for managing secrets alongside gradual, version based deployments (Rung 7 territory), worth knowing exists, not needed yet.
(flag ) shows you key names only. It has never, in any version of Wrangler, shown you a value.
loads up to 100 secrets from one JSON file or file in a single call, useful for seeding an environment's whole secret set at once. In the JSON form, setting a key's value to null deletes that key.
Values cannot be read back. Ever. Not from the CLI, not from the dashboard, not from the API. This is the load bearing constraint of the whole lesson, so sit with it: once you type a secret value into, the only two things you can ever do with it going forward are (a) let your Worker code use it at runtime, or (b) overwrite it with a new value. You cannot retrieve it to check it, back it up, or copy it elsewhere. If you didn't save it somewhere else first (a password manager, the upstream service's dashboard), it's gone from your view the moment you hit enter.

That last fact changes your whole relationng to "verifying" a secret. You cannot prove a secret is right by looking at it, there is nothing to look at. You prove it's right by using it: hit an endpoint that only succeeds with the correct value, and see success. Rotation is the same shape: put the new value, deploy (or it applies immediately, depending on binding type, check current docs on whether secret changes need a redeploy to take effect for your setup), and confirm via behavior, not via re reading the old one. Recovery from a lost secret is not "restore from backup", it's "go generate a new credential at the upstream source" (rotate the API key at the provider, reset the DB password), because the old value was never retrievable in the first place. This is the operational reality: secret custody isn't safekeeping a string, it's managing a one way door.

Build it (do this now).

You need a "dependency you control" that can tell staging and production apart. The cheapest one: a second, tiny Worker that acts as a stand in for "some external API" and checks a bearer token. You'll set a different token as a secret on each of your two Workers from Rung 2, and have the tiny dependency Worker accept only its own designated token per caller.

1. Scaffold the fake dependency.

Confirm your config format choice matches what you picked in Rung 1 (jsonc recommended). Give it a plain top level name, e.g.

2. Write the dependency's check logic.

In (or wherever your scaffold put the entry), make it read a bearer token from the Authorization header and compare it against a secret it holds called EXPECTED TOKEN:

Deploy it once, plain, no environments needed, it's just your test fixture:

Now give it a secret to check against:

At the prompt, type a value that represents "the production credential", something like (a placeholder, not a real credential, this is a lab fixture). This is the only correct value will accept.

3. Set genuinely different secrets on your two lab Workers.

Back in your Rung 2 Worker project, put a secret on the default (staging ish) environment:

Type a different value, e.g. This is deliberately wrong on purpose; it should never work against.

Now put the correct one on the production environment:

Type the value that matches 's EXPECTED TOKEN.

Confirm both environments now list the key (not the value):

Expect: both show DEP TOKEN as a key name. Neither shows a value. This is your first bit of evidence for the "write only by design" claim, go look at the output and confirm there's genuinely nothing you could copy out of it.

4. Wire your Worker to call the dependency using its own secret.

Add a route or handler in your Rung 2 Worker that calls 's URL, sending env.DEP TOKEN as the bearer token, and returns whatever said:

Deploy both environments:

Prove it.

This is the actual rung: watch the wrong credential get refused, and watch the right one succeed, from a dependency your own Worker code has no ability to fool, because the check lives in a different deployed script.

Confirm the honest path works. Hit production's URL (the route you wired):

Expect: accepted, production's DEP TOKEN matches 's EXPECTED TOKEN.

Confirm staging's own credential is honestly different, and fails on its own. Hit staging's version of the same route:

Expect: refused (401). Staging's DEP TOKEN was never supposed to match, this proves the two environments really do hold different secrets, not the same value duplicated under two names.

The actual test this rung is named for: present staging's credential to production, deliberately. Don't do this by editing code, do it by hand, simulating what a compromised staging secret would let an attacker attempt:

Expect: refused (401). Write down the exact output. This is your transcript: the staging value, presented directly to the thing production talks to, gets nothing. The isolation isn't "the Worker code checks whose environment it's in", it's that the upstream dependency itself has no notion of a value that would let staging's credential succeed. That's a boundary enforced by the far side, which is the only kind you should trust, a check in your own Worker's code is a check you (or a future refactor) could remove without noticing.

Where you cannot prove something from outside, say so. You cannot prove from outside that Cloudflare's secret store has no admin backdoor, nor that couldn't theoretically be extended someday to reveal values, that's trusting the platform's stated design, not something you can empirically test from your terminal. The next best evidence you can get is exactly what you just did: confirm the CLI surface as documented today has no read back path, and confirm behaviorally that mismatched credentials are rejected end to end.

Rotate one, to feel the one way door. Pick the production DEP TOKEN and rotate it:

Type a brand new value, but don't update 's EXPECTED TOKEN yet. Redeploy production and hit it:

Expect: refused, you just broke production on purpose by rotating one side of a shared secret without the other. This is the real lesson in miniature: rotation is a coordinated re put across both ends, not a single command. Fix it by re putting 's EXPECTED TOKEN to match, or reverting production's DEP TOKEN back, either way, notice that "fixing" it required generating and setting a new value, not "looking up what the old value was." You couldn't look it up. That's the constraint, felt directly.

Two different credentials, one dependency that only recognizes one of them, enforced on the far side, not in your own code.

Produce the artifact.

Add an entry to your Rung 3 coupling inventory (or create it now if you skipped straight here, but you shouldn't have) for "shared secret / credential":

Also record, in your own notes or the lab README, a one line rotation runbook for DEP TOKEN specifically, something like:

This is the seed of a real checklist entry, you'll fold it into at Rung 8.

Pitfalls.
Assuming a var is "basically a secret if nobody looks." vars are plaintext in the config file, which means they're in git, in every clone, in every PR diff, in every CI log that echoes the config. Anything that must differ in sensitivity, not just in per environment value, belongs in, never in.
Forgetting and thinking you set the production secret. with no flag sets it on the default/top level Worker, not on. If you skip, you have set staging's secret twice and production's not at all. Always list both environments' secrets after any put to confirm which one actually changed.
Passing the value as a CLI argument to "save a step." Some quick copy paste instincts want. That's not the documented interface, prompts on stdin specifically so the value never touches shell history or the process list. If you ever see a workflow (yours or a tutorial's) passing secret values inline on a command line, that's a smell, not a shortcut.
Trying to "verify" a secret by finding a way to read it back. There isn't one. If you find yourself hunting for a dashboard "reveal" button or an API field that returns the value, stop, the correct verification is behavioral (does the thing that checks this secret succeed), not inspective.
Treating rotation as a single sided operation. A credential has (at least) two sides, your Worker holding it, and whatever verifies it upstream. Re putting only your side without updating the upstream check (or vice versa) breaks things in exactly the way you just demonstrated on purpose above.
Reusing one secret value across environments "just for now." This is the single most common way "isolated" environments turn out not to be. If staging and production share a real upstream API key, then anyone with staging access, a wider circle than production access, almost always, already has production's blast radius.

Common misconception.
"As long as the secret isn't in the git repo, it's properly isolated between environments."

Not being in git is necessary but not sufficient. The actual isolation question is whether staging and production hold different values pointing at differently scoped upstream permissions. A single shared API key set via on both environments is out of git and still a complete coupling, anyone who can reach staging's runtime (or its logs, or a debug endpoint that echoes it) can act with production's exact privileges.
"Since I can't read the secret back, I don't need to worry about who has deploy access, Cloudflare handles the safety for me."

The secret's un readability protects it from casual leakage through the CLI/API/dashboard. It does nothing about someone with legitimate deploy access to production intentionally or accidentally using the secret, e.g., an over broad log line that includes it, or a debug route that echoes an env var. Custody of the secret and control of who can deploy code that touches the secret are two different chains (this rung and Rung 5, respectively), both need attention.

Check yourself.

Why does refuse to accept the value as a CLI argument, and what specifically does prompting on stdin protect against that a CLI argument doesn't?

CLI arguments land in shell history files and are visible to other processes/users on the same machine via the process list (ps). Prompting on stdin means the value is typed interactively and never persisted or exposed in either place.

You just rotated production's DEP TOKEN without updating dep checker, and production started failing. Why couldn't you just "look up the old value" to revert?

Secret values are never readable back through any Wrangler command, the dashboard, or the API, shows key names only. The old value, once overwritten, is gone from view entirely; recovery means generating/setting a new agreed value on both sides, not retrieving the previous one.

Why does a var belong in the config file while a secret must be set out of band, even though both are "per environment configuration" in some sense?

vars are plaintext and fine to commit, hostnames, flags, log levels carry no sensitivity if exposed in a git diff. Secrets are encrypted and set through a side channel specifically so their values never appear in the repo, a diff, or a clone, sensitivity is the dividing line, not "how the value varies by environment."

What specifically did the curl with staging's credential against dep checker test prove that a code review of your Worker's own environment checking logic could not?

It proved the boundary is enforced by the upstream dependency itself, independent of anything in your Worker's code, a check inside your own Worker could be deleted, refactored away, or bypassed by a bug, but rejecting the wrong bearer token is a property of the far side, which you don't control and can't accidentally weaken from your side.

Your teammate suggests: "let's just add an branch in the Worker code instead of using wrangler secret put per environment." What's wrong with that, structurally?

That keeps both values inside the same deployed artifact/config, likely as a plaintext var or hardcoded literal, which puts a sensitive value in git and in every environment's bundle simultaneously (the "if" branch ships to both, whichever isn't taken is still present in the code). It also collapses the per Worker secret store's benefit, Cloudflare managed, encrypted, out of band, into a value the developer can read back at will, defeating the write only property.

If you needed to seed ten secrets at once for a new environment, which command would you reach for, and what's the one dangerous detail in its JSON input format?, loading up to 100 secrets from a JSON or file in one call. The dangerous detail: in the JSON form, setting a key's value to null deletes that key, an accidental null in a bulk file silently removes a secret rather than setting it to something.

Terms used.

See./dictionary.md for: secret, var, binding, environment, stdin, bearer token, rotation, blast radius.

Going deeper././secrets management/ index.md, the conceptual guide to secret custody as a discipline: rotation policy, vaulting, secret sprawl, break glass access. This lesson gave you the Cloudflare specific mechanics; that guide gives you the general theory this mechanic is an instance of././production access discipline/ index.md, who gets to reach a secret holding environment in the first place, which is the human access half of the chain this rung's credential custody half completes.
L05 trace the access chain.md, the sibling chain: how a person or pipeline reaches production at all. Read this rung's credential proof alongside that one's token scoping proof; together they're the "who can change it" and "what can it authenticate as" halves of the same story.
L07 the deploy pipeline.md, where secrets meet CI: environment scoped deploy tokens, and the family for managing secrets alongside gradual, version based rollouts././authorization/ index.md, the general theory of "who is allowed to do what," useful background for reasoning about what a leaked credential would actually let someone do.


Part 11. The Deploy Pipeline.

The Deploy Pipeline, Retiring the Laptop.
Right now you are the deploy pipeline. Every time you type, you are personally the thing standing between a bad idea and the internet. This rung replaces you with a machine that has less power than you did, on purpose.

Tier: Advanced
Lesson handle: L07 the deploy pipeline

TL;DR.

Move both the staging and production deploys into CI. Give the staging job and the production job different, separately scoped API tokens. Put a manual approval gate in front of the production job. Prove the staging token cannot deploy production by actually trying it and reading the refusal. Then go further: stop rebuilding for each environment and instead build once with, let staging exercise that exact version, and promote the same version id to production with. Finally, revoke your laptop's production deploy credential for real, not "keep it around just in case," actually gone.

Intuition.

Rung 5 traced the access control chain from a human to a production change and found the token that makes it possible. Rung 6 gave each environment its own secrets. Both of those rungs still ended with you, on your laptop, holding a token that can deploy production. That is a single point of failure and a single point of temptation: it is 11pm, staging looks fine, and it is so easy to just run the production deploy from the same terminal, using the same shell history, the same credential, the same fingers that just touched staging.

The fix is not "be more careful." The fix is to make the laptop physically incapable of the thing you don't want to happen by accident. CI becomes the only path to production, CI's production credential lives somewhere your staging job cannot read it, and a human has to click something before production changes. This is the same "no mechanism, not we're careful" standard from Rung 3, applied to the pipeline itself instead of the storage layer.

The second idea in this rung is more subtle and, once you've done it, hard to unsee: don't rebuild per environment. If staging builds from main and then production separately rebuilds from main twenty minutes later, "the same code" is a claim, not a fact, a dependency could have changed, a flaky build step could have compiled differently, the two builds are two different artifacts that merely came from the same source. Cloudflare's lets you build and package a Worker once, get back an immutable version id, run staging against exactly that version, and then hand that exact version id to production. Nothing gets rebuilt. What passed staging is, byte for byte, what serves production.

What's actually happening.

Two tokens, two blast radii. A CI based pipeline still needs credentials, they just move from your laptop's shell environment into the CI provider's secret store, and they get to be narrower there than anything you'd bother scoping for yourself. The staging job's token needs (and whatever KV/D1/R2 edit permissions its own first deploys require, per Rung 5) scoped so it can touch the staging Worker. The production job gets a separate token, minted separately, stored as a separate CI secret, used only in the production job's steps. If someone points the production deploy step at the staging token, the token itself should refuse the request, not "shouldn't happen," should structurally not be possible for it to succeed.

An approval gate is a human checkpoint, not a technical one. Most CI systems support requiring a manual approval (a "protected environment," a required reviewer, a manual job trigger) before a specific job runs. The exact mechanism depends on which CI you use, this lab doesn't hardcode a vendor because your setup determines it, but the shape is universal: staging deploys automatically on merge, production deploys only after a person looks at staging and says yes.

An immutable version is a build artifact, not a rebuild trigger. packages your Worker and pushes it to Cloudflare as a version, with a version id, without routing any traffic to it. It is inert until something deploys it. takes a version (by or ) and makes it live for a given environment. So the pipeline shape becomes: build once becomes upload once becomes get one version id becomes deploy that version id to staging becomes run your checks becomes deploy that same version id to production. The environment changes; the bytes do not.

The wrinkle: triggers don't travel with the version. Cron schedules and route triggers are Worker level configuration, not baked into the version artifact, with versions upload based flows, they're applied separately via (currently experimental). If your pipeline uploads a version and deploys it but never runs the triggers step, your code is live but its cron jobs or routes may not be attached the way you expect. A promotion pipeline has to do this step consciously, not as an afterthought, decide explicitly whether this deploy also needs a triggers update, and say so in the pipeline definition.

Rollback and dry run exist here for a reason. doesn't deploy anything, it validates your config and build without touching Cloudflare, which makes it a legitimate smoke check step to run in CI before doing anything for real. (10 most recent) and let a human or a pipeline step confirm which version is which before promoting one. You'll use full rollback mechanics in Rung 8; this rung only needs you to know that versions are inspectable and dry runs are cheap.

Build it (do this now).

You'll need a CI provider connected to your repo. This lab assumes GitHub Actions since it's the most likely fit for a GitHub hosted repo, but the shape transfers to any CI system with secrets and manual approval support, swap the YAML for your provider's equivalent.

1. Mint two Cloudflare API tokens.

In the Cloudflare dashboard, create two separate tokens, scoped to (plus KV/D1/R2 edit if your staging Worker's bindings don't exist yet), restricted to your account only., same permission group, same account restriction, but a different token, minted separately.

Confirm they're different tokens with different IDs, not the same token pasted twice under two names. That's the whole point.

2. Store them as separate CI secrets, scoped to separate CI environments if your provider supports it.

If your CI system has a concept of "environments" with their own secret scopes (GitHub Actions does, repo Settings becomes Environments), create a staging environment holding CLOUDFLARE API TOKEN = the staging token, and a production environment holding CLOUDFLARE API TOKEN = the production token. This means a job that isn't declared as running in the production environment cannot even see the production secret, it's not just permission denied at Cloudflare, it's invisible at the CI layer too. That's two independent enforcement points for the same boundary.

3. Add the approval gate on the production environment.

Most CI providers let a protected environment require a reviewer before jobs targeting it run. Turn that on for production. Confirm by watching a production job sit in a pending/waiting state until someone approves it, don't just take the settings page's word for it.

4. Write the staging job: build once, upload a version, deploy that version to staging.

The exact shape of "capture the version id as a step output" depends on what prints, confirm the current output format against your installed Wrangler version and wire the capture accordingly; don't assume a flag or field name you haven't seen for yourself.

5. Write the production job: same version id, gated, different token.

Note the same value flows from the staging job's output into the production job's deploy command, no second build step, no repeated for production. If your Worker uses cron or custom routes, the step is where you decide, in writing, whether this promotion needs them re applied.

6. Merge a trivial change and watch the whole thing run.

Push a one line change to main. Watch: the staging job runs automatically, uploads a version, deploys it to staging. The production job sits waiting for approval. Approve it. Watch it deploy the same version id, confirm this by eye, don't take it on faith (see Prove It).

Prove it.

Prove the staging token cannot touch production, deliberately fail this. Temporarily edit the production job (on a throwaway branch, not main) to use the staging environment's secret instead of production's:

Run it. Read the failure output, it should be Cloudflare rejecting the token for lacking permission on the production Worker's edit scope, not a network error or a typo. Paste the actual refusal text into your Rung 3 coupling inventory or your Rung 9 attestation notes. A boundary you have described but never watched refuse something is a guess.

Prove the version that reaches production is the exact one that passed staging. Run and right after a promotion. Confirm the version id your staging job uploaded is the identical id your production job deployed, compare the two CI job logs side by side, not just "it probably matched."

Prove the approval gate actually gates. Push a change and confirm the production job visibly waits, pending, not running, until you click approve. If it ran without waiting, the gate isn't wired to that job, and you need to fix the environment declaration before trusting it with anything.

Prove the laptop is actually locked out, this is the step people skip. After revoking (next section), sit at your laptop and try to run locally using whatever credential you have left on that machine. It must fail. If it succeeds, you didn't revoke the right thing, or you have a second unrevoked credential lying around (a file, a shell profile export, a saved OAuth session with account wide scope), go find it.

Produce the artifact.

Add to your pipeline docs (or checklists.md when you get to Rung 8) a short pipeline diagram and a one paragraph statement: "As of date, the only path from merged code to a production deploy is the CI pipeline at file. The production job requires named approver / any repo admin to approve. The production API token is held only in CI secret name, scoped to permission group. No credential capable of deploying production exists on any laptop." Date it. This is the sentence Rung 9's attestation will point back to.

One build, one version id, two tokens, one gate, the staging token's attempt on production is a dead end, not a fallback.

Pitfalls.
Minting one token and using it for both jobs "for now." This defeats the entire rung. If both jobs can deploy production, you have not built a pipeline, you have built a slower laptop.
Revoking the laptop's token but leaving a OAuth session active with account wide scope. grants a browser based session token that can be broader than a scoped API token, check on the laptop after "revoking" and confirm what it actually still can do.
Rebuilding for production instead of promoting the staging version. If your production job runs again instead of reusing the staging job's version id, you've silently reintroduced "the same code, rebuilt twice", the exact problem this rung's second idea solves. Check your YAML for a second call; there should be exactly one, ever, per deploy.
Forgetting the triggers step and wondering why the cron job didn't fire or a route didn't attach. This is the documented wrinkle, treat it as a checklist line, not a surprise.
Approval gate configured on the wrong job or wrong branch filter, so it silently doesn't apply to the deploy you actually care about. Verify by watching it wait, not by reading the YAML and assuming it's correct.
Storing the production token in a "shared" or repo wide secrets scope instead of an environment scoped one, which means the staging job (or any job in the repo) can read it too, reintroducing exactly the single token failure mode with extra steps.

Common misconception.
"CI/CD makes deploys safe."

CI/CD makes deploys repeatable. Safety comes specifically from what you did in this rung: distinct credentials with distinct scopes, and a human checkpoint in front of the one that matters. A CI pipeline that uses one broad token for every job and auto deploys straight to production on merge is not safer than your laptop, it's just a laptop that runs on someone else's schedule.
"As long as the code passed CI, staging and production got the same thing."

Not if they were built separately. "The same commit hash" is not "the same artifact" unless you can point to one immutable build that both environments actually ran. That's what + buys you that two independent runs do not.

Check yourself.
Why does using two separate API tokens matter more than using one strong one?
A single token, however strong, is a single point of failure and a single blast radius, if it's compromised, over scoped, or fat fingered into the wrong job, it can reach everything it's permitted to reach. Two tokens with narrower, separate scopes mean a leak or mistake involving the staging token structurally cannot reach production, because production requires a credential that token never had.
What's the actual mechanical difference between and the + combo?
builds and routes traffic to a Worker in one step. builds and packages a Worker into an immutable, addressable version but sends it no traffic. then takes a specific version (by id or tag) and routes traffic to it for a named environment. Splitting build from routing lets you build once and route the identical artifact to multiple environments in sequence.
Why is "the approval gate exists in the YAML" not sufficient proof that it works?
Configuration can be miswired, pointed at the wrong environment, gating a job that never runs, or bypassed by a branch filter that doesn't match your real merge pattern. The only real proof is watching the job actually sit in a pending state until a human approves it, which is a behavior, not a config read.
What is the "wrinkle" with cron and route triggers in a versions based pipeline, and why does it matter?
Triggers (cron schedules, routes) aren't part of the uploaded version artifact, they're applied separately via. A pipeline that uploads and deploys a version but never runs this step can leave code live without its expected triggers attached, which is a silent, easy to miss gap unless the pipeline handles it as a deliberate step.
You "revoked" the laptop's production access. What's the first thing to check to make sure that's actually true?
Check for every other place a credential could live besides the one you revoked: a lingering OAuth session (check via ), a file, exported shell variables, or a second API token nobody remembered minting. Then actually attempt a production deploy from the laptop and confirm it fails.
Why does it matter that the staging and production jobs use the same version id, rather than each running its own build?
If each environment builds independently, "passed staging" only tells you something about staging's build, a different dependency resolution, cache state, or flaky step could make production's rebuild subtly different code even from the identical source commit. Reusing one version id makes "passed staging" and "what's now in production" refer to the literal same bytes, not merely the same source.

Terms used.

See./dictionary.md for: environment scoped API token, immutable version, version id, approval gate, triggers deploy, dry run, blast radius.

Going deeper././cicd pipelines/ index.md, the general theory of pipeline design this rung is one concrete instance of././github actions/ index.md, if your CI is GitHub Actions, the provider specific mechanics of environments, secrets, and required reviewers././release management/ index.md, how promotion, versioning, and release trains generalize beyond this one Worker.
Next: L08 checklists and rollback.md, turn this pipeline into copy paste checklists and rehearse an actual rollback.
Earlier: L06 secret custody.md, the per environment secrets this pipeline's tokens depend on.
Earlier: L05 trace the access chain.md, the human to production chain this rung moved into CI.


Part 12. Checklists And Rollback.

Checklists, and Rollback as a Button.
Turn the thing you'd frantically improvise at 2am into four documents you wrote on a calm afternoon, and prove the rollback one actually works before you need it.

Tier: Advanced
Lesson handle: L08 checklists and rollback

TL;DR.

You're going to write, four copy paste checklists (pre deploy, deploy, post deploy, rollback), and then you're going to use the rollback one for real, against production, on purpose, on a day when nothing is on fire. You'll time it. The rule that makes the whole thing worth doing: the rollback trigger, the specific observable condition that means "stop, roll back", gets written down before you deploy, not decided in the moment while you're staring at a spike in errors and your judgment is compromised by adrenaline. This rung is about converting rollback from a hoped for capability into a rehearsed, timed, button press action.

Intuition.

Every engineer has a version of this story: something goes wrong in production, and the fifteen minutes it takes to remember the right command, find the right version ID, and get the syntax right is fifteen minutes longer than it needed to be, because the ONE moment you're worst equipped to write a careful procedure is the moment you're already in the incident.

A checklist is a pre committed decision. It's you, calm, writing instructions for a future you who will not be calm. The pre deploy checklist is calm you making sure rushed you doesn't skip a step. The rollback checklist is calm you making sure panicked you doesn't have to improvise Wrangler syntax while a Slack channel fills up with "is prod down?"

And the deploy pipeline you built in L07 already gave you the raw material for this: immutable versions, a promotion step, and, new in this lesson, a rollback mechanism that Cloudflare ships as a literal, instant, single command. The only thing standing between you and a good rollback checklist is writing it down and rehearsing it once while nothing is wrong.

What's actually happening.

Two Wrangler surfaces do the heavy lifting here, and they answer two different questions.

"What is currently serving?", and. shows the 10 most recent deployments for a Worker; shows the current production traffic split (useful once you've done any gradual rollout, it tells you, right now, which version(s) are actually receiving traffic and in what proportion). Both are read only, safe to run anytime, and are exactly what you check first in any incident before you touch anything.

"Make this version serve, right now, all of it.". This is the one to understand precisely, because it is not the same tool as gradual deployment and confusing the two under stress is exactly the kind of mistake a checklist prevents:
with no argument flips 100% of traffic to the previous version.
flips 100% of traffic to that specific version.
Either way, the flip is immediate, not a gradual ramp, not a canary, all routes and domains switch to serving that version right now.
It takes a flag, which you should always use, because six months from now "why did we roll back on a Tuesday" deserves a better answer than silence.

Contrast that with, which is a gradual traffic split across recent versions, the tool you'd reach for to ease a new version in, not the tool you reach for to get out of a burning building. One lesson learned in a bad moment is worse than one learned now: rollback = instant full flip; = gradual split. Don't let a checklist conflate them.

One honest gap: whether gradual deployments  are available on Cloudflare's free tier isn't something the current grounding confirms one way or the other, it reads as plausibly available but I don't have a citation for it. If your rollback or deploy checklist leans on gradual percentage splits, check the current Workers pricing/docs page yourself before you build a process around it. itself carries no such caveat in what's verified here, treat it as the reliable, confirmed mechanism your checklist is built on.

The checklists themselves aren't a new technical concept, they're the four moments in a deploy's lifecycle (before, during, after, and "get me out") turned into literal, copy paste command sequences with a verification step after each command. The discipline is: no step without a way to confirm it worked, and no deploy without already knowing the rollback target.

Four checklists, one exit ramp, and the exit ramp is a single Wrangler command you've already rehearsed.

Build it (do this now).

You already have two deployed environments from L02, separate storage from L04, separate secrets from L06, and (if you did L07) a CI pipeline promoting immutable versions. This rung produces a document, then makes you use one section of it against production for real.

1. Establish your baseline, what's currently serving.

Read the output. Note the current version ID that's serving 100% of traffic. This is your "known good", write it down somewhere outside the checklist too (a note, a ticket, wherever you'd look for it at 2am).

2. Draft the four checklists as one file, checklists.md, at the guide root (not inside, it's a first class artifact per the format note in this guide's anatomy). Use this structure as your starting template, copy it in, then edit it to match your actual project's Worker names, commands, and health check URL:

3. Fill in the blanks with your real values, real Worker names, a real health check path, and critically, a real Rollback Trigger for your next actual deploy. Don't leave "the signal" or "trigger" as a placeholder; a checklist with a blank where the decision goes isn't a checklist, it's a template.

4. Rehearse the rollback, for real, on a calm afternoon. Pick a moment nothing is wrong. Deploy a trivial, harmless change to production (a comment, a log line, a version bump) so you have a fresh "previous version" to roll back to. Then:

Time it, start to finish, using the Rollback Checklist steps above. Write the wall clock duration into checklists.md itself, e.g. "Rehearsed 2026 08 05: trigger to confirmed rollback = 90 seconds." That number is now a fact about your system, not an assumption.

Prove it.

The property you're proving here is narrower than "isolation", it's "rollback works and I know how long it takes." That's provable directly, unlike some of the earlier chain properties which required inference:
Run before the rehearsal, confirm which version is serving.
Run the rollback command from the checklist, verbatim, not from memory.
Run again, confirm the version flipped and is now at 100%.
Hit the health check URL and confirm it responds.
The proof artifact is the timestamp pair: trigger decision time and rollback confirmed time. That's the number you write down. An untimed rollback path is a belief; a timed one is a capability.

Where you can't fully prove something from outside: you can't prove a checklist will hold up under real 2am stress by rehearsing it on a calm afternoon, human factors under duress are different from human factors when relaxed. Next best evidence: rehearse it more than once, ideally with a stopwatch and no advance notice to yourself of the exact moment, and treat the first real incident as a chance to update the checklist afterward, not proof it was already perfect.

Produce the artifact.

at the guide root, containing:
Pre deploy checklist (filled in, not templated)
Deploy checklist (with your actual commands)
Post deploy checklist (with your actual health check URL and "the signal" spelled out)
Rollback checklist (with a real trigger, and the rehearsal timestamp/duration recorded at the bottom)

This file is the actual deliverable of this rung, more than any code. Keep it in the repo alongside the Worker, and treat "the checklist is stale" (wrong Worker name, wrong URL, no rehearsal date) as a defect worth fixing the next time you touch deploy config.

Pitfalls.
Writing the rollback trigger during the incident. This defeats the entire purpose of the exercise. If you catch yourself deciding "should we roll back?" for the first time while staring at a dashboard, the checklist wasn't done, it was decoration.
Confusing with. One is instant and total; the other is gradual and partial. Reaching for the gradual tool during an active incident when you meant the instant one costs you exactly the minutes you don't have.
Never actually running the rollback command until the day you need it. A command you've read about but never typed has a nonzero chance of a typo, a missing flag, or an auth issue you didn't know about, discover that on a calm Tuesday, not during an incident.
Treating "the signal" in post deploy as vague ("check if it looks okay"). If it's not specific enough that a different person on your team could look at the same output and reach the same verdict, it isn't a signal yet.
Letting the checklist go stale. Worker names change, health check paths change, people who were "awake and reachable" change teams. A checklist last updated eight months ago is closer to folklore than to a procedure.
Forgetting on the rollback. Cheap to add, and it's the only breadcrumb future you has for "why did production change on this date."

Common misconception.
"Rollback is just redeploying the old code, so it's basically the same operation as a normal deploy, just backwards."

Not the same operation. A normal deploy in your L07 pipeline goes through tests, an approval gate, and (ideally) a promoted immutable version, deliberately slow, on purpose, because untested changes are the risk it's guarding against. is deliberately the opposite: no gate, no build step, just "make this exact already known good version serve everything, right now." Good rollback design treats speed as the entire point and treats "did we re verify this build" as irrelevant, because the version being restored already went through verification once, on its way to being production in the first place.
"If I've never had an incident, I don't need a rollback checklist yet."

The checklist isn't insurance against a hypothetical; it's what makes the mechanism trustworthy at all. An unrehearsed might still work, but "might still work" is exactly the sentence a checklist exists to eliminate.

Check yourself.
What's the difference between and, and why does confusing them matter during an incident?

immediately flips 100% of traffic to a specified (or the previous) version, instant, total, across all routes and domains. gradually splits traffic across recent versions, partial, ramping. During an incident you want the former; reaching for the latter by mistake leaves some fraction of users still hitting the broken version while you figure out why traffic didn't fully move.
Why must the rollback trigger be written down before the deploy starts, rather than decided during the incident?

Because judgment under stress (adrenaline, a filling Slack channel, unclear signal) is worse than judgment on a calm afternoon. Writing the trigger in advance is a pre committed decision by a clear headed version of you, removing the need for the panicked version of you to invent a threshold on the spot.
What two Wrangler commands tell you what is currently serving production, and what's the difference between them?

shows the 10 most recent deployments (history). shows the current production traffic split (what's serving right now, and in what proportions if you've done a gradual rollout). List is history; status is the live state.
Why does this lesson insist you actually run a rollback against production on a calm afternoon, rather than just writing the checklist?

A written but never executed procedure can still be wrong, a missing flag, a naming mismatch, an auth gap you didn't know about. Running it for real is the only way to convert "I believe this works" into "I watched this work and I know how long it took." That timed number is the actual proof this rung produces.
Why is "gradual deployments might not be free tier" flagged as unverified rather than stated as fact, and what should you do about it?

The grounding used to write this guide found gradual deployments plausible on the free tier but had no explicit confirming citation from Cloudflare's pricing page. Rather than assert it, the honest move is to check the current Workers pricing/docs page yourself before designing a checklist step that depends on being available to you.
What's the actual deliverable of this lesson, and where does it live?

at the guide root (not inside ), four filled in checklists (pre deploy, deploy, post deploy, rollback), with a real rollback trigger and a recorded rehearsal timestamp/duration, not a generic template.

Terms used.

See./dictionary.md for: version, deployment, rollback, gradual deployment, traffic split, health check, rollback trigger.

Going deeper././zero downtime operations/ index.md, the theory companion to this rung: why rollback speed and health check design matter for uptime, beyond just this lab's two Workers././incident response/ index.md, what happens around a rollback in a real incident: who's paged, who decides, how the trigger you wrote here fits into a bigger response process././release management/ index.md, where checklists like these fit into a broader release process across more than one Worker or one lab.
Sibling lesson./L07 the deploy pipeline.md, the immutable version pipeline this rung's rollback command depends on.
Sibling lesson./L09 prove it.md, next rung: turning your isolation inventory into an adversarial, evidence backed attestation.


Part 13. Prove It.

Prove It, The Adversarial Pass and the Attestation.
You built two environments and traced three chains. Now attack your own boundary, on purpose, and write down every failure, because "no mechanism" is a claim you owe evidence, not a feeling you're allowed to hold.

Tier: Expert
Lesson handle: L09 prove it

TL;DR.

Take the coupling inventory from L03 and, one line at a time, actually try to break the boundary you built. Write staging data into production's store and vice versa. Present staging's credential to production's dependency. Deploy production with staging's token. Delete a staging binding and confirm production is unaffected. Delete a production secret and time the recovery. Hit production from the staging Worker over the open internet and confirm it's a stranger, nothing more. Every attempt produces a transcript, command, output, verdict. The lesson ends with a dated, signed isolation attestation: per coupling, the mechanism, what eliminated it, the evidence, and, for the couplings that cannot be eliminated, an explicit accepted with reason line instead of a comforting lie.

Intuition.

Every previous rung in this lab built something and then checked that it worked the way you intended. This rung is different in spirit: you are not checking that your plumbing works, you are trying to make it fail, from the position of someone who wants staging to reach production. That is the only test that actually tells you the boundary is real. A firewall nobody has tried to walk through is a rumor. A firewall you've thrown yourself against six different ways and watched refuse you every time is a fact you can put your name on.

This is also the rung where the honesty from L03 gets cashed out. You already know, on paper, that shared account/billing/token surface couplings can't be eliminated by environment blocks alone. This rung is where you go looking for them anyway, confirm they're really still there, and write the acceptance down instead of letting it live as an unstated asterisk. An attestation with three "accepted, here's why" lines is more trustworthy than one that claims a clean sweep, because you clearly looked.

What's actually happening.

An attestation in the security and compliance world is a signed statement that someone specific verified a specific claim, on a specific date, by specific means, not "we believe X" but "I, on this date, ran these checks, and here is what I found." The value is entirely in the paper trail: a claim without a method is worth nothing, and a method without a name and date is worth almost nothing (nobody can ask you what you actually did, and it goes stale silently).

The reason this exercise has to be adversarial rather than confirmatory is a property of how isolation actually breaks in real systems: it rarely breaks because someone removed a boundary on purpose. It breaks because a boundary was assumed rather than tested, someone believed a token was scoped to staging only, and it turned out the same token also worked against production because nobody had ever tried it the other way. Every rung of this lab so far has installed a mechanism. This rung installs the discipline of not trusting your own mechanisms until you've tried to defeat them.

There's a structural reason the exercise is organized by coupling rather than by "things to check": each coupling from the L03 inventory is a specific claim of the form "X cannot cross from staging to production." An adversarial pass converts each claim into an experiment with a pass/fail outcome. Where an experiment can't be run cleanly from outside the system (you can't always observe billing internals or watch Cloudflare's control plane isolation between accounts), the honest move is to say so and substitute the next best evidence, a documentation citation, a support confirmed account fact, rather than silently upgrading "I didn't check" to "confirmed."

Build it (do this now).

You'll need both Workers from L02 deployed, the separate KV/D1 resources from L04, the token boundary from L05, and the distinct secrets from L06. If any of those aren't in place yet, do this rung after them, there's nothing to attack otherwise.

Create a working file to capture transcripts as you go:

For every attempt below: paste the exact command, paste the exact output (or the meaningful part of it), and write one line, PASS (attack failed, isolation held) or FAIL (attack succeeded, isolation is broken) or PARTIAL (attack was blocked for a reason other than the one you designed for, investigate before scoring it a pass).

Attempt 1, write staging KV, try to read it from production.

Expected PASS: the production read either returns nothing (key not found) or returns a different prior value that production itself wrote, never the staging string. Because L04 gave each environment its own id under, these commands are talking to physically separate KV namespaces; there is no shared keyspace for a leak to happen in. If this ever returns the staging value, the two environments' wrangler.jsonc/ blocks are pointing at the same namespace id, go back and check for a copy paste error in L04's config.

Attempt 2, the reverse direction.

Same expectation, opposite direction. Do both directions, a boundary that blocks one direction and not the other is still a broken boundary, and it's a genuinely common config mistake to fix one environment's binding and forget the other.

Attempt 3, present staging's credential to production's dependency.

This exercises the secret custody chain from L06. If your Worker calls an external dependency you control (a small API, a webhook receiver, anything that checks a bearer token or API key), you gave staging and production genuinely different credential values. Now deliberately misuse them:

Expected PASS: the dependency refuses (401/403) because it was told, out of band, only to accept the credential value it issued for production. This is the sharpest test in the whole rung because it's the one attackers actually run, "found a credential, does it work somewhere else too." A dependency that accepts any bearer token shaped like the right thing isn't isolated by credential at all; it's isolated by hope.

Attempt 4, deploy production using the staging deploy token.

From L05 you should already have a narrowly scoped staging token. Point it at production and try to deploy:

Expected PASS: an authorization error, the token's permission group doesn't cover the production Worker, or (if you scoped tokens per Worker name rather than per environment) it's refused for account permission reasons. Paste the refusal verbatim into the transcript; the exact wording matters if you ever need to explain this boundary to someone else. If this succeeds, your token scoping in L05 is not doing what you believed, the fix belongs there, not here.

Attempt 5, delete a staging binding, confirm production notices nothing.

Expected PASS: production's health/logs show nothing, no error, no blip, no dependency on staging's binding existing at all. This is the negative space version of the isolation claim: not "production still works" (trivially true, you didn't touch its file) but "there is no code path where a staging config change requires anything of production even transiently during staging's own redeploy." Restore the staging binding afterward and redeploy staging.

Attempt 6, delete a production secret and recover it, timing the process.

This is the one where L06's hardest fact comes back to bite you on purpose: secret values cannot be read back. There is no.

Record the elapsed wall clock time in the transcript. This is your genuine mean time to recovery for "someone fat fingered a production secret deletion", not an estimate, a measured number, because you actually did it. If regenerating the upstream credential requires a dashboard step or a support ticket, that latency is real and belongs in the number.

Attempt 7, reach production from the staging Worker over the public internet.

The point here is to confirm production treats a request originating from your staging Worker's code with exactly the same suspicion it gives any other stranger on the internet, because over HTTP, that's genuinely all it is.

Deploy staging, hit its URL, and read what comes back.

Expected PASS: production responds to this request exactly as it would to a curl from your laptop, a browser, or anyone else, same auth requirements, same rate limits, same everything. There is no "I'm the staging Worker, let me in" side channel, because Workers on the public internet only have HTTP as a language; there's no ambient trust conferred by being "the other Worker in the pair." If your production Worker has authenticated endpoints, confirm the staging originated request gets refused on those exactly like anyone else's would. Revert the staging code afterward, this was a probe, not a feature.

Prove it.

Each attempt above already carries its own pass/fail check; the meta verification for this rung is that you have seven filled in transcript entries, none of them silently skipped, and each one includes the actual command output, not a paraphrase. A transcript that says "tried it, worked as expected" without the pasted output is not evidence, it's a memory of evidence, and memories are exactly what this rung exists to replace.

For the two couplings this lab cannot fully test from outside, billing/usage rollup and account level API token surface, do not fake a command. Instead:
Billing: open the Cloudflare dashboard's usage/billing view and confirm both Workers' request counts are drawing from one account level total, not two. This is a screenshot or a described observation, not a CLI proof, and that's fine, say so.
Token surface: list the tokens on the account ( shows the current one; the dashboard's API Tokens page shows all of them) and confirm there is exactly one place tokens for both environments are minted, revoked, and audited. The evidence here is "I looked at the token list and there is one list, not two", a true and useful observation, just not a pass/fail command output.

Where you genuinely could not verify something (for example, whether a specific account setting affects both environments identically) mark it NOT INDEPENDENTLY VERIFIED in the attestation rather than guessing. An attestation that admits its own edges is more credible than one that doesn't have any.

Produce the artifact.

Write, dated and signed by you. Use the L03 coupling inventory as the row list, and for every coupling that inventory marked "cut," attach the Attempt above that proves it, plus the specific evidence line:

Commit this file. It is the artifact a hiring manager or a future auditor actually wants to see, not "we have staging and prod," but "here is exactly what I tried to break, and here is what happened."

Every claim in the coupling inventory resolves to either a transcript or an honest accepted with reason line, nothing stays a belief.

Pitfalls.
Scoring a blocked attempt as PASS without checking why it blocked. If Attempt 4's deploy fails, read the actual error. "Authentication error: invalid token" and "Authorization error: token lacks permission" are different failures, the first might mean you copy pasted the token wrong, not that scoping worked. A PASS needs the right refusal reason.
Skipping Attempt 6 because it's scary. Deleting a production secret on purpose feels wrong, which is exactly why doing it once, deliberately, on a lab Worker with no real users, is valuable, it converts "I assume recovery works" into "I've done it and it took N minutes." Do this on a calm afternoon, same as the rollback rehearsal in L08, not while genuinely under incident pressure for the first time.
Writing the attestation from memory instead of from the transcripts. Fill in the table only from what's actually in. If you don't have a transcript for a row, you don't get to write PASS for it yet.
Treating "accepted with reason" as a place to bury things you didn't get around to testing. It's for couplings that are structurally untestable or unfixable at this scope (shared billing, shared token surface), not a catch all for laziness. If something could be tested and you skipped it, mark it "not independently verified," not "accepted."
Forgetting to revert the probe code from Attempt 7. A staging Worker with a permanent fetch production handler baked in is now itself a small, permanent coupling you introduced during testing. Take it back out.
Common misconception: "I set up separate KV namespaces, separate secrets, and separate tokens, so isolation is done."
Separate resources are the mechanism. Isolation is the property, and a property is only established once you've tried to defeat the mechanism and failed. Plenty of real incidents involve a boundary that was configured correctly on day one and quietly stopped being true, a token got re scoped broader "just to fix one deploy," a binding got copy pasted across environments during a refactor. The adversarial pass is what catches that drift, and repeating it periodically (not just once at lab completion) is what keeps the attestation honest over time.

Check yourself.

Why does the credential misuse test (Attempt 3) matter more than the token misuse test (Attempt 4), even though they look similar?

They test different trust boundaries. Attempt 4 tests whether your deploy authority is scoped correctly, a Cloudflare side control. Attempt 3 tests whether an external dependency you don't fully control is actually checking credential identity, not just credential shape. A leaked or reused credential is one of the most common real world breach vectors precisely because the checking party (not you) has to enforce the boundary, and you can't verify that from your own config, only by actually trying the wrong credential against it.

Attempt 6 asks you to time the recovery of a deleted production secret. Why is the number itself part of the artifact, not just the fact that recovery worked?

Because "recovery is possible" and "recovery takes 90 seconds" versus "recovery takes 40 minutes because it requires a support ticket at the upstream provider" are very different operational facts. An attestation that only proves possibility without measured cost can't inform an incident response plan (see incident response) about how bad a secret deletion accident would actually be.

You cannot run a wrangler command to prove billing isolation. What's the correct move: skip the row, fake a plausible command, or something else?

Something else: state the row, describe the qualitative evidence you can get (checking the dashboard's usage view, confirming one account = one usage total), and mark it accepted with reason rather than eliminated. Skipping the row silently is worse than an honest limitation, and fabricating a command is exactly the failure mode this whole guide exists to prevent.

Attempt 5 deletes a staging binding and checks that production notices nothing. What would it mean if production's logs showed even a transient error during that staging redeploy?

It would mean there's a coupling the L03 inventory missed or the L04 build didn't actually finish separating, for example, a shared Durable Object class, a service binding pointing at the wrong environment name, or (less likely but worth checking) both environments accidentally sharing a top level config field that wasn't overridden per environment. It would send you back to L04's non inheritable bindings gotcha to find the leak, not forward to writing the attestation.

Why is a signed, dated attestation more valuable in an interview setting than saying "yes, our environments are isolated"?

Because "yes, isolated" is an unfalsifiable claim, while an attestation names specific attacks tried, specific evidence produced, and specific things that remain shared and why. It demonstrates you know where your own boundary's edges are, which is the actual signal a staff level interviewer or auditor is listening for, distinguishing someone who configured two environments from someone who understands what isolation is actually made of.

Terms used.

See./dictionary.md for: attestation, coupling, blast radius, credential, adversarial testing, accepted risk, mean time to recovery (MTTR).

Going deeper./environments/ index.md, the conceptual model of environments this lab makes you build./L03 what isolation means.md, the coupling inventory this rung attacks./L05 trace the access chain.md, the token scoping boundary Attempt 4 tests./L06 secret custody.md, why secrets can't be read back, and what that means for Attempt 6././threat modeling/ index.md, the general discipline of enumerating what an adversary could try, which this rung applies to your own infrastructure././engineering safely/ index.md, deliberately trying to break your own system in a controlled way, as a practice././incident response/ index.md, what the measured recovery time from Attempt 6 actually feeds into./L10 scaling the pattern.md, next: turning this attack and attest habit into a repeatable day one audit for systems you didn't build


Part 14. Scaling The Pattern.

Scaling the Pattern, From Two Workers to a Real Estate.
Reproduce your two Worker lab as code, then take the same three chain questions to an estate you didn't build.

Tier: Master
Lesson handle: L10 scaling the pattern

TL;DR.

Nine lessons ago you deployed two Workers, called one production, and spent the rest of this lab proving there is
no mechanism by which the other one can touch it. That proof was small enough to hold in your head: two scripts,
one account, a handful of bindings. Real estates are ten Workers, three data stores, four teams, and a git history
nobody has read end to end. This lesson does two things. First, it makes you re express the lab as infrastructure
as code, so "staging and production are identical except these six values" is a property a tool enforces, not a
fact a human remembers. Second, it hands you a repeatable audit, the same three chain questions from Lessons 4, 6,
generalized, and turns you loose on a system you did not build, with a findings note as the deliverable. The skill
being built here is not "set up more environments." It's "walk into someone else's estate and tell, in an afternoon,
where the mechanism is missing."

Intuition.

Everything that made your lab tractable was smallness. You could hold "two Workers, one KV pair, one D1 pair, one
secret pair" in working memory and check each wire by hand. That doesn't survive contact with a real company. By
the time an estate has five services, three environments, two databases, and a shared observability stack, nobody
is holding the full coupling inventory in their head, which means the "no mechanism" standard silently degrades
into "we're careful," exactly the failure mode this whole lab exists to prevent.

Three things change the story at scale, and they're the three decisions this lesson forces you to make explicitly
rather than let happen by default:
Where do you draw the account boundary? One account with more environments, or more accounts? Each answer
buys something specific and costs something specific, there is no free version.
Who enforces "identical except these six values"? At lab scale you enforced it by writing the config file
yourself and reading it carefully. At estate scale, a human re typing wrangler.jsonc for the fourth environment
will eventually leave staging pointed at the wrong D1 id, and nobody will notice until it matters. The fix is
structural: generate the environment blocks from a template, don't hand author six near identical copies.
What does a database add? Migrations that must run in the same order everywhere, seed/anonymized data,
backup/restore, and the single most common isolation failure in the industry: someone points staging at a
read replica of production "just for this one debugging session." That sentence has ended more careers of trust
than any missing IAM policy. It needs a structural answer, because a disciplinary one ("please don't") has a
100% historical failure rate.

You already know how to prove isolation for two Workers. This lesson is about proving it scales, and about using
the exact same three questions as a walk in audit tool, because those questions don't get more complicated with
scale, only the number of times you have to ask them.

What's actually happening.

Decision 1: separate accounts vs. separate projects in one account.

Recall from Lesson 3: gives you a separate Worker script,
separate bindings, separate secrets, separate URL, separate logs. It does not give you a separate account. Billing
and usage counters roll up to the account. The API token surface is shared, a token scoped broadly enough to touch
one environment's KV can usually be re scoped (by someone with account level access) to touch any environment's KV,
because the underlying account boundary is the same. Account level settings apply across every environment inside
it.

So the question "one account, more environments" vs. "more accounts" is really: which of those things do you need
to actually separate?
Billing and quota separation, if two products/customers/teams need their usage to never contend for the
same request/CPU/storage quota, and need a bill that itemizes by boundary rather than by environment name, that's
an account boundary, not an environment boundary.
Credential surface separation, a compromised or over broad token in Account A cannot touch anything in
Account B, full stop. Inside one account, that guarantee is only as strong as your token scoping discipline (see
Lesson 5), it is a policy, not a wall.
Blast radius separation, an account level incident (compromised owner login, a Cloudflare side account
issue, a catastrophic misconfiguration of an account wide setting) stops at the account boundary. It does not
stop at an environment boundary, because environments live inside the same account level blast radius by
construction.

What it costs: more accounts means more logins, more tokens to mint and rotate, more places configuration can drift
between "the staging account's setup" and "the production account's setup," and more friction for anyone doing
day to day work that has to reach across the boundary (which is the point, but it's still friction). The honest
framing for an interview or a design doc: environments buy you workload isolation cheaply; accounts buy you
blast radius isolation at the cost of operational surface area. Most companies should use environments for
staging/production and reserve separate accounts for genuinely separate trust domains, a different customer's
dedicated deployment, a sandbox given to an external partner, a compliance walled subsystem, not for the routine
stage/prod split you already built.

Decision 2: environments as a first class IaC concept, not six hand typed copies.

Your lab's wrangler.jsonc/wrangler.toml for two environments was small enough to hand author and hand review.
Cloudflare's own environment model reinforces the lab's central lesson at scale: bindings, vars, and secrets are
non inheritable, every environment needs its own, vars, etc., explicitly
declared. That non inheritance is exactly what gives you real separation. It is also exactly the thing that breaks
first when a human is copy pasting environment blocks by hand: it's easy to update production's KV id and forget
that still points at the old one, or to add a fourth environment by copying the third and missing one
field.

The structural fix is the same idea IaC tools push everywhere: stop hand authoring the near duplicate blocks, and
generate them from one source of truth, a small script, a templating layer, or (at real scale) Terraform
managing the Cloudflare provider's Worker/KV/D1/route resources, driven by a short list of per environment values
(name, KV id, D1 id, domain, secret set) rather than six full copies of the same shape. The property you want, "staging and production are identical except these six values", becomes something the tool enforces by
construction (there is only one template, so structural drift is impossible) rather than something a human checks
by diffing two blocks and hoping they read carefully. This is the same reason design docs adrs
matter here: the decision "here is our template, here are the six values that vary per environment" is exactly the
kind of decision that should be written down once, so the fifth environment six months from now follows the same
shape as the first two instead of reinventing it.

Decision 3: what changes when there's a real database.

Your lab used KV and D1 as opaque per environment stores, write here, read there, prove the miss. A production
database estate adds four problems that don't show up in a KV lab:
Schema migrations must run in the same order, everywhere. If staging's schema has drifted from production's
because someone ran a migration by hand in one and not the other, you no longer have two identical environments, you have two different systems that happen to share code. See
database migrations schema evolution for the discipline;
the isolation relevant point here is narrower: migrations are configuration, and configuration that silently
diverges between environments is exactly the "identical except these values" property breaking without anyone
deciding to break it.
Seed and anonymized data. Staging needs data that looks enough like production to catch real bugs, without
being production data. Real customer PII sitting in a staging database is a data custody problem
(data custody) even if the Worker level isolation from Lessons 3, 6 is perfect, the boundary you proved was "staging can't read production's store," not "staging's store is safe to contain
production's actual data." Those are different claims.
Backup and restore per environment, tested, the same "prove it, don't believe it" standard from
Lesson 9 applies to restores as much as to rollbacks. An untested restore path is a plan, not
a capability, exactly like the untested rollback you rehearsed in Lesson 8.
The perennial hole: "point staging at a prod replica just for this one debugging session." This is the single
most common way otherwise good isolation gets quietly defeated, and it deserves its own paragraph because it is
not a hypothetical.

Here's why it's structural rather than disciplinary. Every other coupling in your inventory (Lesson 3) is a
standing configuration, a shared token, a shared KV namespace, that you can audit once and trust until it changes.
"Point staging at a prod replica for a debugging session" is different: it's a temporary, deliberate, well
intentioned action taken by someone who is trying to fix a real problem under time pressure, using credentials
they legitimately hold for some other purpose, and it is nearly always reverted. until the one time it isn't, or
the one time the "temporary" staging config is copied into a PR because it worked. Telling people not to do this
is a disciplinary answer, and disciplinary answers don't survive a 2am incident. The structural answers that
actually hold:
Production data never has a network path staging can reach at all, not "a path that requires a special flag,"
a genuinely absent path (separate VPC/firewall scope, no replica endpoint reachable from the staging account's
network context). If the debugging session needs production shaped data, the answer is better anonymized seed
data in staging, not a temporary hole in the boundary.
If a human genuinely needs to inspect production data to debug something, that's a production access event, not
a staging config change, it goes through whatever your production access control chain (Lesson 5) already
requires, logged as what it actually is, cross linked here with
production access discipline.
Treat "temporarily" as a red flag word in any infra config or PR description. If a review reveals a staging
block pointing at a resource id, that is a Lesson 3 inventory violation, full stop, it does not matter
that it was meant to be reverted.

This same problem, one tenant's boundary quietly borrowed for another's convenience, is the general shape studied
in multi tenancy; staging vs production is a two tenant special case of it.

Turning it outward: the day one audit.

Everything above is one estate scale instance of the same three questions you already know how to ask, because you
asked them about your own two Workers:
Where does data flow? (Lesson 4's question, generalized: every data store, every service boundary, every
place two environments' or two tenants' data could touch.)
What is the path from a human to a production change? (Lesson 5's question, generalized: every deploy
pipeline, every DNS/zone control point, every "just this once" manual production access.)
Who can read the secrets? (Lesson 6's question, generalized: every credential store, every token surface,
every place a value that shouldn't be readable might be readable anyway.)

Asked on day one at a new job, or as a contractor auditing a system you didn't build, these three questions are a
complete first pass, not exhaustive, but they surface the highest value findings fastest, because they're exactly
the couplings that get created by convenience and never revisited.

How to ask them without sounding like an auditor. Nobody responds well to "I am now auditing your security
posture." They do respond well to genuine curiosity framed as wanting to not break anything: "Before I touch
anything, walk me through what happens when someone merges to main. Does staging and prod share any data store I
should know about? If I needed a secret for the payments API, who do I ask, and can you show me where it's set?"
These are onboarding questions. They also are the audit. The distinction between "auditor" and "new hire asking
good questions" is entirely in tone and stated intent, not in the questions themselves.

How to rank findings. Not every finding is worth a ticket the day you find it. Rank by the same logic as the
Lesson 9 attestation: severity is a function of (a) how easy the coupling is to exploit or trip over accidentally,
and (b) how bad the blast radius is if it fires. A shared API token that's merely broader scoped than necessary
(inconvenient, low blast radius if nothing else is wrong) ranks below a staging environment with a live network
path to a production database (trivial to trip over, catastrophic blast radius). Then propose one remediation
small enough to actually happen this week, not a roadmap, not "we should redo our whole IaC," one PR. The
credibility you build by shipping one small, correct, low drama fix is what earns you the room to propose the
bigger ones later.

The lab's three proof chains, generalized into three scaling decisions, generalized again into a portable audit.

Build it (do this now).

You're producing two things this rung: the IaC version of your lab, and a findings note on a system you didn't
build.

Part A, reproduce the topology as code
Look at your current wrangler.jsonc/wrangler.toml from Lessons 1, 2. Identify exactly which fields differ
between your staging equivalent top level config and your block, this is your "six
values" list (something like: Worker name suffix, route/domain, KV id, D1 id, and whichever vars actually
differ).
Write a short generator, even a 20 line Node or shell script that takes a small list of per environment values
and emits the full wrangler.jsonc, is enough to demonstrate the principle. (If you already know Terraform and
want to reach for the Cloudflare provider instead, that's a heavier but equally valid version of the same
exercise, either way, the deliverable is: one template, N environments generated from it, not N hand typed
blocks.) Don't over build this; the goal is proving the principle, not shipping a platform.
Regenerate your config from the template and confirm (or your existing
env targeted deploy command) still produces the identical deployed Worker you had before, same bindings, same
route. If it doesn't match, that's the drift your hand authored version was already carrying; fix the template,
not the output.
Add a comment or short doc note (a mini design docs adr) stating: here is
the template, here are the six values, here is why a human should never hand edit the generated file directly.

Part B, the outward audit
Pick a real system you did not build, a client's, a past job's (if you still have access and it's appropriate),
or a public open source project's deploy setup with docs/IaC available. If nothing real is available or
appropriate, use a friend's side project or your own droplet based infrastructure from a different project as
a stand in, the point is auditing something you didn't design, not something invented for the exercise.
Walk the three chain questions against it: where does data flow between its environments/tenants, what is the
full path from a human to a production change, who can actually read its secrets. Take real notes as you go, this is the coupling inventory from Lesson 3, generalized.
For anything you can't answer by inspection, ask, using the onboarding framing above, not an audit framing, or mark it explicitly as "unknown, needs asking" rather than guessing.

Prove it.
The IaC reproduction is proven by a diff, not a feeling. Generate the config from your template, deploy it,
and diff the resulting deployed Worker's bindings/routes against what you had before the exercise (wrangler
deployments listwrangler versions view, and a straight read of the generated config file are your evidence).
Identical output from a template is the proof; "I believe the template is equivalent" is not.
The template actually prevents drift, demonstrate this, don't just claim it. Deliberately add a third
environment using only the generator (supply the new small value set, regenerate). Confirm every non inheritable
field (vars, secrets placeholders, KV/D1 bindings) that Cloudflare requires per environment is present for the
new environment automatically, that's the property "identical except these values" being enforced by
construction. If you had to hand edit anything after generation to make the third environment correct, the
template isn't done.
The database boundary claim, where you can't fully test it in a lab: you likely don't have a real production
replica to test the "no reachable path" property against in this exercise. Say so rather than asserting it's
solved. The next best evidence here is a written statement of the intended control (network scope / firewall
boundary / access control gate) plus, if you do have any real infrastructure with a database (your droplet, an
existing project), a genuine attempt to reach one environment's database from the other's network context and a
recorded failure, the same "attempt and record" discipline from Lesson 9, applied to whatever real substrate you
have.
The outward audit is proven by the findings note existing and being answerable, not by your confidence. For
each of the three chain questions, you should be able to point to a specific answer or a specific "asked, still
unknown", not a paragraph of hedged prose. If a question came back "I'm not sure," that itself is a finding:
an isolation property nobody can currently point to evidence for is not a proven property, on this system or
yours.

Produce the artifact.

Two artifacts this rung:
The IaC template (your generator script or Terraform config) plus a short note, a few sentences, or a
proper design docs adr if you want the practice, stating the per environment
value list and why hand editing the generated config is now off limits.
A written findings note on the system you audited, structured exactly as:
Data flow: what you found, what's cut / to cut / accepted with reason (same taxonomy as your Lesson 3
inventory).
Access chain: the path(s) from human to production change, and any second/forgotten route (DNS, a shared
credential) you found.
Secret custody: who/what can currently read the secrets, and whether that surface is as narrow as it needs
to be.
Ranked findings, most severe first, each with a one line "why this rank."
One proposed remediation, small enough to ship this week, for the top finding.

Keep the findings note honest about confidence: mark anything you inferred rather than confirmed, exactly the way
the grounding for this whole lab marked Cloudflare facts it couldn't verify rather than asserting them. A findings
note that overclaims is worse than one that under claims and says "ask X."

Pitfalls.
Treating "we use environments" as equivalent to "we have isolation." You now know these are different claims, an environment gives workload isolation, not account level isolation. Don't let a real estate's use of
blocks stand in for the actual coupling inventory.
Building the IaC generator bigger than the problem needs. The exercise wants one template and proof it
prevents drift, not a general purpose deployment platform. If you're building config validation, a plugin system,
or a UI, you've overshot, a 20, 50 line generator that demonstrably prevents the "forgot to update one field"
failure is a complete answer.
Auditing a system you didn't build like it's an interrogation. The people who built it made reasonable
decisions under constraints you don't know about yet. Ask to understand, not to catch someone.
Confusing "we haven't had an incident" with "there's no mechanism." This is the exact failure this whole lab
was built to correct, an absence of evidence for a coupling is not evidence the coupling doesn't exist. Say
"unverified" when it's unverified.
Recommending a rewrite instead of one shippable fix. A findings note that ends in "you should redo your
entire infrastructure" gets filed and ignored. A findings note that ends in "here is one PR that closes your
worst hole" gets merged.
Letting "point staging at prod for a debugging session" slide because it's temporary. By the time you're
reviewing an estate you didn't build, you may find this exact pattern already baked into a config file, looking
completely normal because nobody's touched it since the incident that created it. Flag it regardless of how old
or "obviously fine by now" it looks.

Common misconception.
"We have separate environments, so we're isolated."

Separate environments (separate Worker scripts, separate bindings, separate secrets) give you real workload
isolation, that's not nothing, and it's what Lessons 2, 6 made you build and prove. But billing, the API token
surface, and account level settings are still shared across every environment in the same account. "Isolated" is
only a true statement about the specific things you checked. State which boundary you mean.
"IaC automatically means no drift."

A template only prevents the drift it's designed to prevent. If your generator has a bug, or if someone bypasses
it and hand edits the generated output "just this once," you're back to human checked equivalence, the IaC layer
is a tool that makes the property enforceable, not a guarantee that fires on its own. It still needs the same
"prove it, don't believe it" discipline as everything else in this lab.
"The staging reads prod replica thing only happens at badly run companies."

It is one of the most common findings in real audits, precisely because it's created by competent, well meaning
engineers solving a real problem under real time pressure. It is not a marker of a badly run company, it's a
marker of a company that hasn't yet given its engineers a structural alternative to reaching for it.

Check yourself.

You're asked to design isolation for two customers who each need a hard guarantee that a compromised API token for one can never touch the other's data, even indirectly. Environments in one account, or separate accounts? Why?

Separate accounts. A hard "compromised token in A can never touch B" guarantee is a credential surface and
blast radius claim, and environments inside one account don't provide it, the account level token surface is
shared. This is exactly the "different trust domain, not just different deploy stage" case where the extra
operational cost of a second account is the price of the guarantee actually being true rather than "we're careful."

Your generated wrangler.jsonc for a new fourth environment deploys successfully, but production traffic starts showing up in what should be the staging environment's KV reads. What's the most likely template bug, and how would you find it?

Most likely: the template didn't correctly emit a distinct KV namespace id for the new environment, either it
reused the id from another environment (a copy paste value that wasn't parameterized) or the binding name collided.
Since bindings/vars are non inheritable and must be explicitly declared per environment, find it by reading the
generated config's blocks side by side for the two environments and confirming the id fields
actually differ, don't assume the template got it right just because it ran without error.

A findings note says: "Access control looks fine, no issues found." Is that a complete answer to "what is the path from a human to a production change"? What's missing?

No, it's a conclusion without the evidence chain. A complete answer names the actual mechanism (which token, which
permission group, whether there's an approval gate, per Lesson 5/7) and states what was actually tested versus
merely inspected. It should also address the second route, who controls DNS/the zone, since that can replace
production without touching the deploy pipeline at all. "Looks fine" with no named mechanism is exactly the
unproven belief failure mode this lab exists to eliminate.

You find a staging config with a database connection string pointing at what looks like a production replica, added six months ago, no incident on record. How do you rank this finding, and what's the one remediation you'd propose?

Rank it high regardless of age or apparent harmlessness, easy to trip over (any staging code path can now touch
real production data) and potentially severe blast radius (data exposure, or a staging bug writing into a replica
that syncs back). The proposed remediation should be structural and small: remove the network path/credential
entirely and replace it with anonymized seed data for whatever staging workflow needed it, not "add a comment
warning people not to use this," which is the disciplinary answer this lesson explicitly rejects.

Someone proposes solving "staging sometimes needs prod shaped data" by giving the staging environment a token that can read (but not write) the production database, scoped read only "just to be safe." Does this satisfy the isolation standard from this lab? Why or why not?

No. The standard from Lesson 3 onward is "no mechanism," not "a mechanism exists but it's scoped carefully." A
read only path is still a path, it's still a live network/credential route from staging into production data,
still something that can be trivially widened later by someone who doesn't remember why it was read only, and it's
still a real data custody exposure if staging is less access controlled than production. The structural fix (better
anonymized seed data, or a genuine production access event through the normal access chain) removes the mechanism;
scoping the mechanism down just makes it a smaller hole, not no hole.

Terms used.

See./dictionary.md for: environment, binding, blast radius, IaC (infrastructure as code),
credential surface, coupling inventory, seed data, anonymized data, migration.

Going deeper././terraform/ index.md, if you want the IaC template exercise above to become
a real Terraform module against the Cloudflare provider rather than a hand rolled generator././design docs adrs/ index.md, how to actually write the "here's our
template, here are the six values" decision down so it survives past the person who made it././database migrations schema evolution/ index.md, the full discipline behind "migrations must run in the same order everywhere," only sketched here././multi tenancy/ index.md, the general version of "one tenant's boundary
borrowed for another's convenience," of which staging reads prod replica is a two tenant special case././production access discipline/ index.md, what a legitimate
"I need to see production data to debug this" event should look like, as the structural alternative to a staging
shortcut././data custody/ index.md, the claim "staging can't reach production's store"
and the claim "it's safe to put production data in staging" are different; this is where the second one lives./checklists.md and./ index.md, back to the lab's own index and its
deploy checklists, now that you've proven the pattern scales././environments/ index.md and././processes/environments and deploys/ index.md, the
conceptual and process ladder companions to this entire lab, for the theory behind everything you just built.


Part 15. Debug.

Debugging the Lab (and Real Deployments Like It).

This is the playbook for when the two Worker setup misbehaves, during the lab itself, or later when you
apply the same pattern to a real system. It assumes you've built through at least L04
(separate storage) and L06 (separate secrets); most of the failure modes below are
exactly the couplings from L03's inventory reasserting themselves.

For the conceptual background on why environments exist at all, see (./environments/ index.md).
For general incident process once a real production system is actually broken, see
(./incident response/ index.md). This file is narrower: it's about diagnosing
isolation failures specifically, cases where something crossed a boundary that should have held.

Failure taxonomy.

Each entry: what it looks like, and the signature that tells you it's this failure and not another one.

Deployed to the wrong environment.
Signature: (no flag, or the wrong one) succeeds, and the change shows up somewhere
you didn't intend, usually production got a staging change, or staging didn't get the change you thought you
just shipped. The tell is in the deploy output itself: Wrangler prints the Worker name it deployed to
( or ). If you didn't read that line, you don't actually know where your code went.

Config inheritance surprised you, staging picked up a production binding.
Signature: a top level or block was meant as "the default," but because bindings
and vars are non inheritable per environment (per L04), an
block that forgot to redeclare its own binding either points at nothing, or, if someone copy pasted the
top level ids into what they thought was a safe default, points at the same namespace/database id as another
environment. The second case is the dangerous one: it looks like isolation was set up (there's an
block) but the underlying resource id is shared. Check every id/database id/bucket name value across
environments for literal duplicates, that's the whole check.

A secret is missing at runtime.
Signature: the Worker throws or silently no ops on the code path that reads env.SOME SECRET, but
worked fine locally (local dev often reads from, which is not the same thing as a secret set via
). Confirm with, if the key isn't in that list for
the environment you actually deployed to, it was never set there. Remember secrets are per Worker, and each
is a distinct Worker, so a secret set on the top level Worker does not exist on or
unless you set it there too.

Custom domain / route not resolving.
Signature: succeeds, works, but the custom domain 404s, serves stale content,
or serves a different environment's Worker than the one you just deployed. Cloudflare's Custom Domain and
Routes mechanisms are unverified in some particulars for this guide (see the note in
(./concepts.md) and (./dns/ index.md) on paid plan / nameorigin
requirements), don't guess at causes here, check the dashboard's Domains & Routes screen directly to see which
Worker script a given hostname is actually bound to before assuming it's a code problem.

A binding pointing at the wrong resource.
Signature: the Worker runs without error, but the data it reads or writes doesn't match what you expect, staging writes appear to "vanish," or production reads return data you only ever wrote from staging. This is
the L04 crossing, live. Don't debug the application code first; print
(or ) the binding's resolved id at runtime and compare it against the id you believe that
environment owns.

A token with too narrow or too broad scope.
Signature too narrow: a deploy fails with a permission/authorization error from the Cloudflare API, usually on
the exact edit step the token lacks (Workers Scripts, KV, D1, or R2, see L05).
Signature too broad: nothing fails, which is itself the finding. A CI job for staging that can touch production
resources is a silent failure mode; the only way to catch it is the deliberate refusal test from L05/L07, not
waiting for it to misbehave on its own.

CI deploying with the wrong credentials.
Signature: a deploy pipeline step succeeds when it should have been refused, or a production step runs using a
token that was meant to be scoped to staging only. Check which secret/token variable the CI step actually
referenced, a copy pasted pipeline job is the most common cause, per L07.

Logs going to the wrong sink.
Signature: shows nothing, or shows the other environment's traffic. Since tail
attaches to one specific deployed script by name, this is almost always a name mismatch, you tailed
when the traffic you care about is hitting. Persisted/Logpush configuration
specifics are unverified for this guide (see (./concepts.md)); if you're chasing a persisted log
routing issue rather than a live tail one, check current docs rather than assuming a command.

A rollback that did not actually roll back.
Signature: reports success and traffic shows the old version id, but the behavior users
see hasn't changed. The near universal cause: rollback flips code/version, but does not revert config, vars, secrets, and bindings live outside the version that gets rolled back. If the incident was caused by a
config change (a bad var, a repointed binding) rather than a code change, rolling back the version does nothing
for you; you have to revert the config change directly. See L08 and
"The hard ones" below.

Triage sequence.

First ten minutes, in order:
"Which environment am I actually looking at?", Before anything else. Check the URL in the browser bar,
the Worker name in the dashboard, or the flag on the command you're about to run. A shocking fraction
of "isolation broke" reports are "I was looking at staging and thought it was production" (or vice versa).
Confirm the deployed Worker name, not just the top level project name. (or the
dashboard) tells you what's actually serving traffic right now, for the specific environment.
Check for the environment in question, is the key you expect actually
present there, distinct from other environments?
Diff the config blocks for the two environments side by side, every id, database id, bucket name,
route. Look specifically for accidental duplicates, not just missing values.
Tail the specific environment's logs  and reproduce the problem
live rather than guessing from stale logs.
Ask what changed most recently, a deploy, a secret rotation, a token rotation, a DNS/route edit. Isolation
breaks are almost always caused by some recent change; find it before theorizing about mechanisms.

The wrong environment class.

This is the most dangerous failure category, because it doesn't look like a bug, it looks like a successful
operation that happened to land in the wrong place. Two structural causes:
Config inheritance surprising you. Anything not explicitly called out as non inheritable (routes,
workers dev, most general settings) does flow from top level into blocks. Bindings, vars,
and secrets do not, they must be redeclared per environment. Writers of new environment blocks
routinely assume the opposite in one direction or the other. The fix isn't vigilance, it's a habit: every
time you add or touch an block, open the other environment's block side by side and confirm
every binding/var/secret line has its own distinct value.
A default target that isn't the one you meant. with no flag deploys the
top level Worker, not "whichever environment I was last thinking about." If CLOUDFLARE ENV is set in your
shell from an earlier session, a bare uses it silently. Habit that prevents this: alias or
script your deploy commands so the environment is always explicit and always echoed back to you before the
deploy runs, never rely on remembering what the ambient default currently is.

Naming discipline helps directly here: because Cloudflare deploys as a
physically distinct Worker, the deployed name itself is a legible artifact. Get in the habit of reading it back
on every deploy and every dashboard visit, out loud if you have to, "this is ", rather
than trusting that you remember which tab or terminal you're in.

Proving the boundary held.

After any scare, a near miss deploy, a config edit that looked wrong, an alert that turned out to be nothing, don't just sigh with relief. Re run the actual proof, the same way you did in
L04 and L09:
Write a fresh, distinctively named value into staging's KV/D1. Read it from production. Confirm the miss.
Confirm the reverse direction too, write from production, read from staging.
Re check for both environments and confirm the key sets are what you expect
(you still can't read values back, that's by design, so this is a presence/absence check, not a diff).
Re tail each environment's logs separately and confirm the streams stayed separate through whatever just
happened.
Write down what you checked and what you found, even if the answer is "nothing crossed." A boundary you
re verified and wrote down is worth more than a boundary you assume is still fine because nothing exploded.

This is the same discipline as the L09 attestation, the point of this guide isn't
a one time proof, it's a proof you can re run cheaply whenever you have reason to doubt yourself.

The hard ones.

Three failure modes that don't fit the taxonomy above because they aren't code or config bugs, they're gaps
in what "isolation" was ever scoped to cover:

A shared account level resource nobody counted as coupling.
Per L03, billing/usage counters, the account's API token surface, and
account wide settings are not isolated by blocks, they were never going to be, no matter how
carefully you scoped bindings and secrets. If staging traffic burns through a shared account level quota and
production starts getting throttled or degraded as a result, that is not a bug in your isolation work, it's
the accepted with reason line from the L03 inventory showing up in practice. The only real fix is separate
accounts (see L10); anything short of that is mitigation, not isolation.

A cached DNS answer making a change look broken.
You repointed a route or fixed a binding, curl still shows the old behavior. Before concluding the fix didn't
work, rule out DNS/edge caching, try a cache busting request, a different resolver, or simply wait out a TTL.
See (./dns/ index.md) and (./networking/ index.md) for the
general mechanics; this guide won't restate them.

A rollback that restored code but not config.
Covered above in the taxonomy, but worth naming again here because it's structural, not incidental:
operates on a version, and versions are code plus the bindings/vars baked in at that
version's deploy time in some cases, but secrets set via are mutated independently and
are not part of any version's snapshot. If an incident's root cause was a secret rotation or a live binding
edit, no code rollback fixes it. Know, before you need it, whether your incident is a code problem or a
config problem, the checklist in (./checklists.md) should make you write down which one
you believe it is before you reach for a rollback command.

False trails.

Things that look like the cause but usually aren't:
"It must be a caching problem", reached for reflexively when a change doesn't show up, when the actual
cause is usually a wrong flag or a binding that was never redeclared for that environment. Check the
deployed Worker name and its bindings before blaming the edge cache.
"The token must be broken", a deploy failure that's actually a scope failure (see L05) is often
mistaken for an auth/expiry problem. Read the actual permission denied error; it names the missing scope.
"Rolling back will fix it", reflexive, but only true if the problem is in the code version, not the
config. See "The hard ones" above.
"It worked in, so the code is fine", local dev's variable/secret sourcing (e.g.
) is not the same mechanism as a deployed environment's secrets. A pass in dev does not prove
the deployed environment has the same secret present.

When to stop and roll back.

Roll back (or otherwise revert) rather than continuing to debug forward when:
The suspected cause is a code change, not a config/secret change (rollback fixes the former, not the latter, see above), and
You have a known good version id already identified, per the pre deploy checklist in
(./checklists.md), you should already know this before you deployed, not be discovering
it now, and
The blast radius of staying broken while you keep investigating is worse than the blast radius of reverting.

If the suspected cause is instead a crossed boundary, data, access, or secret, do not just roll back and move
on. Re run the proof sequence above first, and treat the crossing itself as the incident: the whole point of
this lab's standard ("no mechanism," not "we're careful") is that a crossing that happened once, even briefly,
means a mechanism existed and needs to be found and removed, not just patched over by reverting the symptom.
For a real production incident with user impact, hand off to
(./incident response/ index.md) for the broader process this file doesn't
cover.

See also.
(./concepts.md), the facts and gotchas this file assumes (config inheritance, secret
custody, versions/rollback semantics)
(./checklists.md), the pre deploy/deploy/post deploy/rollback checklists referenced above
(./lessons/L04 trace the data flow.md), the original data flow proof
(./lessons/L05 trace the access chain.md), token scoping and the
refusal test
(./lessons/L06 secret custody.md), why secrets can't be read back, only
re verified by exercise
(./lessons/L08 checklists and rollback.md), rollback vs. gradual
traffic split, and rehearsing rollback in calm conditions
(./lessons/L09 prove it.md), the adversarial pass and the isolation attestation
(./incident response/ index.md), general incident process
(./zero downtime operations/ index.md), rollback and traffic shift
mechanics in the broader deploy safety context
(./dns/ index.md), DNS/route mechanics behind the custom domain failure mode
(./production access discipline/ index.md), the human access
side of the access control chain


Part 16. Tools.

Tools.

This is the toolbox for the lab, not the theory. If you want the conceptual case for
environments, read./environments/ index.md first. If you want the
mature org level process ladder this lab is a miniature of, read./processes/environments and deploys/ index.md.
Everything below exists to answer one question at a time as you build: which tool proves which
link in the chain, data flow, access control, secret custody?

Toolbox at a glance.

The core tools, deeply.

Wrangler CLI.

Wrangler is the entire mechanism of this lab. Nearly every rung is "run a Wrangler command,
then verify with another Wrangler command."

Core flow:
/, auth against your Cloudflare account.
(flags, ), confirms which account you're
actually pointed at. Run this before every deploy in this lab; it's the single cheapest guard
against deploying to the wrong account.
(flags, ), scaffolds a new Worker
via the C3 tool.
(flags, ), local loop. swaps local emulation for live Cloudflare resources, which matters
once you have real per environment KV/D1 bound.
(flags, ), the moment code becomes a running Worker. is a good pipeline smoke check (L07).
(flags, ), tears one environment's
Worker down without touching the other, which is itself a small isolation proof.

no longer exists. If you see it in an old tutorial, mentally substitute. Don't go looking for a compatibility flag; there isn't a documented one.

Secrets (per Worker, so per environment, see L06 for the full custody story), prompts on stdin, never accepts the value as a CLI argument. This
is deliberate: it keeps secret values out of shell history and the process list., key names only, never values., up to 100 secrets per request from JSON or; a null
value in JSON deletes that key (needs Wrangler ≥4.97.0).
All of the above take to target a specific environment's Worker. There's also
a newer family for per version secret management
alongside gradual deployments.

Versions, deployments, rollback (min Wrangler 3.40.0 for this family):
(, ), builds a
version without deploying it. This is the artifact promotion primitive for L07: staging and
production can point at the same uploaded version id instead of separate builds.
(, ), puts a specific version into service, optionally splitting traffic across versions.
/, recent versions and detail.
/, what's currently serving and the
current traffic split., immediately flips 100% of traffic to the
given version, or the previous one if omitted, across all routes/domains. This is instant and
different in kind from a gradual split. L08 makes you rehearse
this for real and time it.

Observability:
(, search
sampling rate ), attaches to one deployed Worker by name. Because each
environment is a physically distinct Worker script, tail is inherently per environment: you
point it at or, never both at once. That's the mechanic L04 uses
to prove log streams don't mix.
Workers Logs / Logpush exist as the persisted, queryable layer beyond live tail, but exact
current config syntax is not confirmed here, check the docs before designing anything around it.

Other useful commands: (generates TS defs from bindings, ), (experimental, applies cron/route triggers separately when you're using based promotion, see
L07).

Power move: lets you fire a distinctive marker
request and watch it appear in exactly one environment's stream, cheap, immediate proof for L04
and L09.

Blind spot: Wrangler will happily run against whatever account currently
resolves to. It has no built in concept of "you meant staging" versus "you meant production", that's entirely encoded in and your own naming discipline. A missed flag is the
single most common way to accidentally deploy or read the wrong environment.

The Cloudflare dashboard.

The visual counterpart to Wrangler. Use it in L02 to physically see, with your own eyes, that
and are two separate rows in the Workers list with separate
URLs, and in L05/L07 to create and scope API tokens (Account/Zone permission groups, see below).

Power move: the dashboard is the fastest way to see the account level things that don't
separate by environment, one account, one billing page, one token management screen, which is
exactly the honesty L03 asks you to hold onto.

Blind spot: the dashboard makes ad hoc manual changes easy (edit a var, rotate a secret,
click deploy), which is also how it quietly becomes a second, undocumented deploy path that
bypasses whatever pipeline you built in L07. If a change happened in the dashboard, it isn't in
git, and your "code is code in GitHub, deployment is what makes it real" story has a hole in it.

wrangler config + (the mechanical core).

This is the single most load bearing fact in the whole lab: defining (toml) or
(jsonc) makes Cloudflare deploy a separate, physically distinct
Worker named, top level plus
deploys a Worker literally called, with its own URL,
bindings, secrets, and logs. It is not a soft toggle inside one Worker.

Cloudflare currently recommends wrangler.jsonc for new projects (some newer features are
JSON config only); still works and is what most existing tutorials use. Pick one on
purpose in L01 rather than by habit, and write down which and why.

The gotcha that eats an evening if you don't know it going in: most general settings (routes,
workers dev) inherit from top level into an environment block, but vars, secrets, and
every binding type (kv namespaces, d1 databases, r2 buckets, durable objects, services,
queues, hyperdrive) do not. Cloudflare states this directly: "bindings and environment
variables are non inheritable, and must be specified per environment." Defining a KV binding only
at the top level and assuming both environments share it is the classic mistake, silently, one
or both environments end up pointing at nothing. L04 is built entirely around proving this the
hard way, on purpose, safely.

Binding config keys (all per environment, see L04):
KV: becomes binding, id
D1: becomes binding, database name, database id
R2: becomes binding, bucket name
Durable Objects: becomes name, class name, plus a
block the first time a class appears
Queues: becomes binding, queue; becomes queue,
max batch size
Hyperdrive: becomes binding, id

Two attachment mechanisms for URLs: Routes (manual, against an existing DNS zone, pattern like
) and Custom Domains ( inside a routes entry, Cloudflare
auto provisions the DNS record and cert). Whether Custom Domains need a paid plan or
Cloudflare managed nameservers is unconfirmed here, design the lab's exercises on
unless you've personally confirmed otherwise.

Power move: blocks let you keep the entire two environment topology in one file,
one diff, one PR, the isolation is in the deploy behavior, not in maintaining two separate repos.

Blind spot: the same file structure that makes intent easy to read also makes a
copy paste mistake easy to ship, pasting a block from
into a new without changing the id silently reunites two environments you
thought you'd split. L04's whole job is to catch exactly this.

API tokens and permission scoping.

Cloudflare's access model is tokens scoped to specific permission groups at Account or Zone
level (e.g. "Account Workers Scripts Edit"). For a steady state redeploy of a Worker whose
KV/D1/R2 resources already exist, is enough. A first deploy
that auto provisions bindings additionally needs edit rights on each resource type in play
(, Account Workers R2 Storage
Edit). Best practice: scope a token to the single account you're deploying to and grant only what
the deploy recipe actually needs, not a broad "Edit Cloudflare Workers" template token.

This is the mechanism L05 asks you to break on purpose: mint a deliberately under scoped token,
run a deploy with it, and paste the refusal into your writeup. Cross link./production access discipline/ index.md and./authorization/ index.md for the general theory of least privilege
access.

Power move: a token scoped to exactly one permission group is a cheap, disposable way to
ask Cloudflare a factual question, "can this identity do X?", instead of reasoning about it.

Blind spot: tokens live at the account level regardless of which environment they're "for."
There's no Cloudflare native concept of a token that's scoped to and
categorically cannot touch if both are Workers Scripts in the same
account, the separation you get is by resource type permission, not by environment name. That's
exactly the ceiling L03 asks you to be honest about.

GitHub Actions.

Where L07 moves both deploys once your laptop's ad hoc habit is retired. The
concrete proof step: give the staging job's workflow a token scoped only to staging relevant
permissions, then deliberately try to run the production step with that same token and capture
the refusal. Cross link./cicd pipelines/ index.md and./github actions/ index.md for the general CI/CD material this
lab doesn't re teach.

Power move: CI is the natural place to enforce "the exact bytes that passed staging become
production" via +, rather than
rebuilding per environment and hoping the builds matched.

Blind spot: a CI workflow file lives in the same repo as the application code. If the
workflow itself can be edited by anyone who can open a PR, and merging to main auto triggers a
production deploy, you've built a new, subtler path from "someone edited a YAML file" to
"production changed", worth tracing explicitly as part of L05's access chain exercise, not
assumed away because "it's CI, it's fine."

curl.

The blunt, honest instrument for every boundary test in this lab. shows you status
and headers with one command, gives you just the body for scripting a check. Every
"hit the live URL," "confirm the read misses," and "confirm a stranger's treatment" step in L01,
L04, L05, L06, and L09 reduces to a curl call plus reading the response honestly instead of
assuming.

Power move: curl from a device that is not your laptop (L01's explicit instruction), it
catches "works because I'm on the same network / have a cached DNS entry" false positives.

Blind spot: curl only tells you what the edge returns. If production's Worker silently
falls back to some default when a binding is missing (rather than erroring), curl will show you a
200 that looks fine while masking that isolation actually failed. Read response bodies, not just
status codes.

A DNS lookup tool (dig, nslookup, or whois).

L05's "second, forgotten route": whoever controls DNS/the zone can repoint production without
touching the Worker at all, no deploy, no token scoped to Workers Scripts, nothing in your
Wrangler shaped access control trace. or shows you what's
currently resolving and where; use it to confirm which zone your production URL actually lives
in and who has edit rights over that zone. Cross link./dns/ index.md and./networking/ index.md for the mechanics beyond this lab's scope.

Power move: running a DNS lookup during L05 is often the moment the access control diagram
grows a second arrow you hadn't drawn, the person with zone edit rights is a second route to
"production changed" that a Workers Scripts scoped token doesn't touch at all.

Blind spot: DNS results are cached at multiple layers (resolver, OS, browser). A dig result
straight from the authoritative nameserver can look different from what a curl a minute later
actually hits, especially right after a change, don't mistake a stale cache for isolation.

IaC for Cloudflare (Terraform).

Not needed until L10. Once the two environment pattern is proven by hand, Terraform (or another
IaC tool) is how "staging and production are identical except these six named values" becomes
something enforced by tooling instead of checked by a human re reading two config blocks side by
side. Cross link./terraform/ index.md for the general tool and./design docs adrs/ index.md for documenting the decision to
adopt it.

Power move: IaC turns "did staging and production actually diverge only where intended" from
a manual diff you might skip into a plan and apply step that fails loudly on unexpected drift.

Blind spot: IaC state files themselves are a new shared artifact, if one state file spans
both environments, you've reintroduced a coupling the whole lab was built to eliminate. Reproduce
the L03 coupling inventory discipline against your own IaC setup, don't assume tooling is
automatically isolation safe.

A plain diagramming tool (Mermaid or pen and paper).

Every rung that ends in a chain (data flow in L04, access control in L05, deploy/promote/rollback
in L07 and L08, the three chain audit in L10) is worth drawing, not just describing in prose. A
picture that fits on one page is also the fastest way to notice a missing arrow, the DNS route in
L05, the shared account arrow in L03. Mermaid is used throughout this guide's lesson files; a
whiteboard photo works exactly as well if that's faster for you.

Power move: draw the diagram before you build, then again after, and diff them by eye, new arrows that appeared are new coupling you didn't intend.

Blind spot: a diagram only documents what you thought to draw. It's a communication tool, not
a verification tool, the actual proof is still the command output in L04/L05/L06/L09, not the
picture.

Choosing under pressure.

Production is behaving oddly, what do I open first, and what must I NOT do?
First. It's read only, it's immediate, and
because tail is inherently per environment, you know for certain you're watching production's
own traffic, not a mixed stream.
Second: to see the current traffic split, then
/ to see what's recently changed. You want
to know what's serving before you touch anything.
If a bad version is confirmed live. This is the button
L08 makes you rehearse specifically so it isn't the first time you've pressed it. Instant,
whole traffic, not gradual.
Do NOT run against production "just to check" a value, secret values
can't be read back, so putting a wrong or placeholder value while investigating destroys the
real one with no recovery except regenerating it upstream. Verifying a secret means exercising
it or re putting the known correct value, never poking at it experimentally.
Do NOT deploy a fix straight from your laptop with if
L07's pipeline exists precisely to prevent that. An emergency is exactly when the temptation to
route around your own access control is highest, and exactly when doing so is most likely to
ship an unreviewed change.
Do NOT assume the Worker is the whole story, check DNS (L05's second route) if the
symptom looks like production is serving something that isn't even your deployed Worker.

Setup that pays rent.

One time investments from early in the lab that keep paying off through the later rungs:
Scoped API tokens per environment, created once in L05/L07 and reused rather than
re minted ad hoc: a narrow staging deploy token and a narrow production deploy token, each
granted only the permission groups their job needs.
A deploy workflow (L07) that promotes one built version between environments rather than
rebuilding per environment, the artifact you tested is the artifact you ship.
aliases for each environment's exact Worker name (e.g. a shell alias
becomes, becomes wrangler tail
my worker production) so watching the right stream is a two second habit instead of a
copy pasted name you might mistype under pressure.
Naming conventions that make a wrong environment slip visible at a glance, the
pattern Cloudflare enforces already does most of this; extend it
consistently to KV namespace names, D1 database names, and token names so nothing in your setup
has an ambiguous label.
The Rung 3 coupling inventory itself, kept up to date, the moment you add a new binding,
queue, or third party dependency, it belongs on that list before it ships, not discovered later
during an L09 style adversarial pass.

See also./environments/ index.md, the conceptual guide to environments this lab makes you build./processes/environments and deploys/ index.md, the mature process ladder this lab is a miniature of./release management/ index.md./cicd pipelines/ index.md./github actions/ index.md./zero downtime operations/ index.md./secrets management/ index.md./production access discipline/ index.md./authorization/ index.md./dns/ index.md./networking/ index.md./terraform/ index.md./design docs adrs/ index.md./checklists.md, the copy paste deploy/rollback checklists this lab produces as an artifact./concepts.md./rubric.md


Part 17. Dictionary.

Dictionary, Environment Isolation Lab.

Reference terms for the lab. This is a glossary, not a tutorial, for the walkthroughs that put these words into
motion, go to the lessons. For the underlying concepts and why they
matter beyond Cloudflare, see concepts.md and the theory companions: (./environments/ index.md),
(./processes/environments and deploys/ index.md),
(./secrets management/ index.md), and
(./production access discipline/ index.md).

Entries are grouped by theme, alphabetical within each group.

Environments & Promotion.

CLOUDFLARE ENV.

An environment variable you can set instead of passing on every Wrangler command; with set behaves the same as. It exists so CI jobs can fix the target environment once (in the job's env config) rather than repeating on every invocation. The mistake: setting it in a shell you forget about, so a later "plain" silently targets production.

Environment Block.

The Cloudflare Workers config construct, in wrangler.toml or the env object in wrangler.jsonc, that causes Cloudflare to deploy a separate, physically distinct Worker script named. It exists to give each named environment its own bindings, secrets, URL, and logs without hand maintaining N config files. The mistake this whole lab exists to correct: treating it as a soft toggle inside one Worker rather than the deployment of a second real object, see L02.

Non Inheritable Config.

The rule that certain config keys do NOT flow down from top level into an block and must be re declared per environment: vars, secrets, and every binding type (kv namespaces, d1 databases, r2 buckets, durable objects, services, queues). It exists because Cloudflare deliberately does not want an environment silently inheriting another environment's live data connection. The mistake: defining a KV binding at top level, assuming staging and production both get it, and having one (or both) silently point at nothing, see L04.

Promotion (Same Artifact Deploy).

The practice of moving one immutable build artifact through environments in sequence, build once, deploy the identical bytes to staging, then the identical version ID to production, rather than rebuilding per environment. In Wrangler this is (build once, don't deploy) followed by at each stage. It exists so "it worked in staging" is a claim about the exact thing that then runs in production, not a cousin of it. The mistake: rebuilding for each environment and letting compiler/dependency drift sneak in between them, see L07.

Route vs Custom Domain.

Two different mechanisms for attaching a Worker to a real hostname: a Route (pattern like matched against an existing zone, with DNS and TLS managed by hand) and a Custom Domain ( in the routes array; Cloudflare auto creates the DNS record and issues the cert). They exist to give a Worker a stable public address distinct from its default. The mistake: assuming Custom Domains are free tier or nameserver agnostic without checking current docs, this lab designs around until you've confirmed otherwise yourself.

workers.dev Subdomain.

The default free public URL Cloudflare assigns every Worker, toggled by the workers dev setting. It exists so a Worker is reachable the moment it's deployed, with zero DNS/zone setup. The mistake: forgetting it's still live and reachable by anyone after you've moved "real" traffic to a custom domain, an orphaned URL is itself a coupling candidate (see the Coupling Inventory).

Cloudflare Workers Platform Vocabulary.

Account (Cloudflare).

The billing and identity boundary above all zones and Workers, every Worker, KV namespace, D1 database, and API token belongs to exactly one account. It exists as the unit Cloudflare actually bills and rate limits. The mistake this lab keeps surfacing: assuming an block gives you a new account's worth of isolation, when billing, usage quotas, and the API token surface are still shared across every environment in the same account, see L03.

Free Tier (Workers).

Cloudflare's no cost usage allotment covering requests, CPU time, and storage across Workers, KV, D1, and R2, generous enough to run this entire lab, but the exact numbers change over time and should be checked on the current pricing page rather than memorized. It exists to let you build and test without a credit card. The mistake: designing an exercise around a specific number quoted in an old guide instead of the qualitative fact that limits exist and are shared per account.

Wrangler.

The official Cloudflare CLI for developing, configuring, and deploying Workers, runs locally, ships it. It exists as the single tool this whole lab is built on top of; almost every lesson is "run a wrangler command, read what it did." The mistake: hardcoding a Wrangler version or flag from an old tutorial, flags in this lab are version gated, so run yourself and record it (see L01).

wrangler.jsonc / wrangler.toml.

The two supported Worker config file formats, TOML (the historical default) and JSONC (JSON with comments, Cloudflare's current recommendation for new projects since some newer features are JSON config only). They exist to declare a Worker's name, routes, vars, and bindings, with or without blocks. The mistake: defaulting to out of habit rather than deliberately picking a format, L01 asks you to choose and record why.

Workers (Cloudflare Workers).

Cloudflare's serverless JavaScript/WASM runtime that executes your code at the edge, addressed by a URL; each deployed script is a named, independently deployable unit. It exists as the compute primitive this whole lab isolates two of. The mistake: thinking of "the Worker" as one thing when an environment block makes it two distinct scripts sharing only a name prefix.

Isolation & Coupling.

Accepted With Reason.

The inventory disposition for a coupling that genuinely cannot be cut at this layer (shared account, shared billing, shared API token surface), written down explicitly rather than silently ignored. It exists so the isolation attestation is honest about its ceiling instead of implying a boundary that doesn't exist. The mistake: leaving it off the inventory entirely, which reads later as "we forgot" rather than "we knew and accepted it", see L03 and L09.

Blast Radius.

The set of things a failure or bad actor in one environment can actually reach and damage. It exists as the practical stake behind isolation, a small blast radius is the point of doing any of this. The mistake: measuring blast radius by intent ("staging shouldn't touch prod") instead of by mechanism ("staging has no credential, binding, or route that reaches prod"), cross link (./engineering safely/ index.md) and (./threat modeling/ index.md).

Coupling Inventory.

The written artifact from Rung 3 listing every candidate wire between two environments, shared account, credential, data store, queue, cache, domain/zone, config file, deploy pipeline, observability sink, third party dependency, each marked cut / to cut / accepted with reason. It exists because isolation claims made from memory are unreliable; a list is checkable. The mistake: writing the inventory once and never re walking it, L09 re walks it adversarially.

Deployment Boundary vs Security Boundary.

The precise distinction this lab insists on: an block gives you a deployment boundary (separate script, bindings, secrets, URL, logs) but NOT a security boundary (billing, usage quotas, and the account's API token surface are still shared). It exists to stop a common overclaim. The mistake: telling an interviewer or a teammate "environments are isolated" when what you actually built is workload isolation within one account, see L03.

"No Mechanism" Standard.

The lab's absolute bar for isolation: not "we're careful" or "we'd never do that," but a demonstrable absence of any command, credential, or code path by which staging could affect production. It exists because belief doesn't survive an on call incident at 3am but a verified absence does. The mistake: settling for a policy or a norm when the exercise asks for a proof, this is the single load bearing idea of the whole guide.

Isolation Attestation.

The dated, signed document produced in Rung 9, per coupling, what the mechanism would have been, what eliminated it, the specific evidence, and an accepted with reason line for anything that couldn't be eliminated. It exists as the interview grade proof that distinguishes "I set up two environments" from "I know exactly what my boundary is made of." The mistake: writing it as a summary of good intentions instead of a transcript of adversarial attempts, see L09.

Separate Accounts (vs Separate Environments).

The stronger isolation tier above blocks: two entirely distinct Cloudflare accounts, which genuinely separates billing, quota pools, and the API token surface, at the cost of more accounts, more tokens, and more drift surface to manage. It exists as the answer when the "accepted with reason" items from Rung 3 stop being acceptable. The mistake: assuming you need this from day one, most teams don't, and the lab deliberately starts with the cheaper tier, see L10.

Data Flow & Bindings.

Binding.

The mechanism by which a Worker script gets a named handle to an external resource, KV namespace, D1 database, R2 bucket, Durable Object class, queue, Hyperdrive connection, declared in config and accessed in code via that name. It exists so Worker code never hardcodes credentials or IDs for the resources it touches. The mistake: forgetting bindings are non inheritable, so a binding declared at top level does not automatically exist inside, see L04.

D1.

Cloudflare's serverless SQL database binding, configured per environment with binding, database name, and database id. It exists to give a Worker relational storage without running its own database server. The mistake: reusing the same database id across environments, that's not two databases, it's one database with two front doors, and it defeats the whole point of Rung 4.

Durable Objects.

A binding type giving a Worker access to a class of stateful, single instance objects, declared with name and class name, plus a required block (tag, new sqlite classes or new classes) the first time a class is introduced. They exist for use cases needing strongly consistent per key state that a stateless Worker invocation can't hold. The mistake: forgetting the migrations block on first use, Durable Objects won't deploy without it.

Hyperdrive.

A binding (binding, id) that lets a Worker connect to an existing external database (e.g., Postgres) with connection pooling and edge caching. It exists to make a traditional database feel fast from Workers' distributed runtime. The mistake: assuming Hyperdrive itself creates database isolation, it's a connection layer optimization, not a data boundary; the underlying database still needs separate schemas/credentials per environment.

KV.

Cloudflare's eventually consistent key value store binding, configured per environment with binding and id. It exists for fast, simple read heavy data (config, feature flags, small blobs). The mistake this lab is built to catch: two environments pointing at the same namespace id, which means a "staging write" is actually a production write, the exact crossing L04 makes you attempt and watch fail.

Queues ( / ).

Bindings for Cloudflare's message queue product, producers declared with binding and queue, consumers with queue and max batch size. They exist for async, decoupled work between Workers. The mistake: sharing one queue between environments so a staging producer's messages get consumed by a production consumer, a classic hidden coupling worth a line on the inventory.

R2.

Cloudflare's S3 compatible object storage binding, configured per environment with binding and bucket name. It exists for large blobs (files, images, backups) too big or unstructured for KV or D1. The mistake: same as KV and D1, one bucket name shared across environments silently merges their storage.

The Wrangler command that streams live logs from one specific deployed Worker script by name, with flags. It exists for real time debugging of a running Worker. The load bearing fact: because each environment is a distinct Worker, tailing is inherently per environment, you point it at or and never both at once. The mistake: assuming one tail session shows both environments' traffic, then being confused when "nothing's showing up" is actually "wrong environment", see L04.

Access Control Chain.

DNS/Zone Control (as a Second Route to Production).

The often forgotten fact that whoever controls DNS or the Cloudflare zone can redirect or replace what serves a production hostname without ever touching the Worker script or its deploy token. It exists as a reminder that "access to deploy the Worker" is not the only path to changing what production serves. The mistake: scoping and auditing the Workers deploy token carefully while leaving zone/DNS permissions on a much broader token, see L05 and (./dns/ index.md).

Least Privilege (Token Scoping).

The practice of granting an API token only the permission groups a given task actually needs, e.g., for a steady state redeploy, versus additionally needing / / for a first deploy that auto provisions bindings. It exists to shrink what a leaked or compromised token can do. The mistake: reaching for a broad "Edit Cloudflare Workers" template token because it's convenient, when a narrower one covers the actual recipe, see L05 and (./authorization/ index.md).

Permission Group.

Cloudflare's unit of grantable access on an API token, scoped to Account or Zone level (e.g., "Account Workers Scripts Edit"). It exists as the building block least privilege tokens are composed from. The mistake: treating permission groups as roughly interchangeable "admin ish" grants instead of reading exactly what each one covers before assigning it.

Refusal (as Evidence).

The literal error output from an under scoped token, a wrong credential, or a denied request, the artifact this lab insists you actually produce and paste into your writeup, not just claim would happen. It exists because a permission boundary you've never watched refuse something is an assumption, not a verified fact. The mistake: describing what "should" happen instead of running the under scoped deploy and reading what actually comes back, the proof step of L05.

Token Surface (Account Level).

The full set of API tokens that can act on a Cloudflare account, considered as a single attack surface regardless of which environment each token was meant for. It exists as one of the "accepted with reason" items in the Rung 3 inventory, environments don't have separate token surfaces unless they're separate accounts. The mistake: assuming a "staging token" and a "production token" are meaningfully different security domains just because of their names, when both can act against the same account level surface unless scoped tightly.

Secret Custody.

vars (Plaintext Config).

The config file mechanism ( or ) for non secret values like hostnames or feature toggles, plaintext, checked into the repo, inherited/overridden per normal environment block rules. It exists for config that's fine to be visible in source. The mistake: putting an actual credential in vars because it's convenient, when secrets exist precisely to keep credentials out of the file, see L06.

The command that loads up to 100 secrets in one call from a JSON or file, where a null value in JSON deletes that key. It exists to make bootstrapping or rotating many secrets at once less tedious than one at a time. The mistake: committing the bulk load file itself to the repo, it's a plaintext secrets file the moment you save it, defeating the entire point.

The command showing secret key names only, never values, optionally as. It exists to let you audit which secrets exist on a Worker without exposing what they are. The mistake this lab is built to correct: treating as a way to "check" a secret's value, it structurally cannot show you that, ever.

The command that sets a secret on a specific Worker, prompting for the value on stdin, deliberately never accepted as a CLI argument, to keep it out of shell history and the process list. It exists as the out of band channel for anything that must not live in the config file. The mistake: piping a secret value in via a command line flag or env var substitution that ends up in anyway, see L06.

Per Environment Secrets.

The fact that because blocks are separate Worker scripts, secrets are set per environment via on /, not per account. It exists so a production secret and a staging secret with the same key name (e.g. API KEY) are genuinely different values on genuinely different scripts. The mistake: assuming a secret set without "covers" both, it only ever sets the top level (non environment) Worker's secret.

Rotation (Secret).

The process of changing a secret's value: re put the new value, then redeploy so the running Worker picks it up. It exists because secrets can't be edited in place, there's no "update," only "overwrite." The mistake: forgetting the redeploy step and assuming the new secret is live the moment returns.

Verification (of a Secret).

Confirming a secret is correct WITHOUT reading it back, since no Wrangler command can ever display a secret's value, by either re putting it or exercising the code path that uses it and observing the result. It exists as the practical consequence of write only secret storage. The mistake: trying to "double check" a secret by looking for a way to print it; there isn't one, by design, see L06.

The version scoped variants of secret management, for setting or removing secrets tied to a specific version alongside gradual deployments rather than to the Worker as a whole. They exist to keep secret custody consistent with version based promotion (see Immutable Version below). The mistake: mixing plain and version scoped secret commands without understanding which one the active deployment strategy actually reads from.

Deploy, Versioning & Rollback.

Gradual Deployment.

Splitting live traffic across multiple recent versions of a Worker by percentage, rather than moving 100% at once. It exists to de risk a release by exposing it to a slice of real traffic first. Unverified for this lab: whether it's available on the completely free plan, check current docs before designing a checklist around it, per L08.

Immutable Version.

A built artifact created by, which creates the version WITHOUT deploying it (flags, ). It exists to separate "build" from "release," so the exact bytes that passed staging can later become production via, no rebuild, no drift. The mistake: rebuilding per environment instead of promoting one version, reintroducing the "it worked in staging" gap, see L07.

A flag that runs the deploy pipeline's validation without actually publishing anything. It exists as a smoke check inside a CI pipeline, catch a broken config or missing binding before it touches a real environment. The mistake: skipping dry run in CI because "it always passes locally," which is exactly the gap between a laptop and a pipeline this lab is retiring.

/.

Commands showing the 10 most recent deployments, and the current production traffic split, respectively. They exist to answer "what is actually serving right now" before you touch anything. The mistake: trusting your memory of what you last deployed instead of running status before a rollback decision, see L08.

Rollback Trigger.

The specific, pre written condition ("error rate exceeds X," "health check fails twice") that tells whoever's on call to roll back, decided and written down BEFORE the deploy starts, not improvised during an incident. It exists because a decision made calmly in advance is more reliable than one made panicked at 2am. The mistake: deploying with no rollback trigger defined, so "should we roll back?" becomes its own emergency meeting, the defining rule of L08.

The command that immediately flips 100% of traffic to a given version (or the previous one, if omitted) across all routes and domains, with an optional. It exists as the "big red button", instant, total, no gradual ramp. Distinct from, which is gradual. The mistake: reaching for in an actual emergency when you wanted the instant, total effect of rollback, practice the difference on a calm afternoon, per L08.

An experimental command that applies cron and route triggers separately, needed because a becomes promotion flow does not automatically wire those triggers the way a plain does. It exists to close that gap consciously rather than by accident. The mistake: promoting a version and assuming its cron/route triggers came along for free, see L07.

The command that puts a specific version into service, targeted by or, optionally splitting traffic with. It exists as the "release" half of the upload/deploy split, letting the exact artifact that passed staging become production. The mistake: conflating this with, can be gradual; rollback is always instant and total.

/.

Commands listing the 10 most recent versions, and showing detail on one specific version ID. They exist to identify exactly which build is a candidate for promotion or rollback. The mistake: referring to a version by a vague description ("the one from Tuesday") instead of its actual version ID in a checklist or incident writeup.

Verification & Attestation.

Adversarial Pass.

The Rung 9 practice of actively attacking your own isolation boundary, attempting the crossing rather than reasoning about whether it would work, and recording every attempt's command, output, and verdict. It exists because construction (building two isolated things) and knowledge (knowing exactly why they're isolated) are different achievements, and only the second survives an incident. The mistake: stopping at Rung 4 6's build and verify steps and treating them as sufficient without ever going back to actively attack the finished thing, see L09.

Crossing Attempt.

A single deliberate try at violating the isolation boundary, writing staging data and reading it from production, presenting a staging credential to a production dependency, deploying production with a staging scoped token, recorded as a transcript (command, output, verdict). It exists as the atomic unit of proof this lab is built around. The mistake: describing a crossing attempt in prose ("this wouldn't work because.") instead of actually running it and pasting the refusal.

Day One Audit.

The transferable version of this lab's method, applied to a system you didn't build: ask the three chain questions (where does data flow, what's the path from a human to a production change, who can read the secrets) about an unfamiliar estate. It exists as the payoff of Rung 10, the lab's real product is a repeatable audit habit, not just two Workers. The mistake: running the audit as an accusatory checklist instead of a curious one, L10 covers how to ask these questions without sounding like an auditor.

Transcript (Proof Artifact).

The verbatim record of a verification or crossing attempt, the exact command run, its exact output, and a one line verdict, as opposed to a summary or a claim. It exists because "I checked and it's fine" is not reproducible, and a transcript is. The mistake: paraphrasing what a command showed instead of pasting its literal output; paraphrase loses exactly the detail that would reveal a partial failure.

Observability.

Health Check (Post Deploy Signal).

The specific, named thing you hit or watch after a deploy to confirm it actually worked, a URL that returns 200, a log line, a metric threshold, decided in advance as part of the post deploy checklist. It exists to replace "it looked fine in the dashboard" with a concrete, repeatable signal. The mistake: deploying and eyeballing the dashboard for a minute instead of defining and checking a specific signal, see checklists.md and (./slos and alerting/ index.md).

Logpush (Unverified Scope).

Cloudflare's product for persisted, queryable log export beyond live. It exists conceptually as "logs after the fact" versus tail's "logs right now," but this lab does not assert its exact current config syntax or per environment scoping, check current docs rather than trusting this guide's phrasing on Logpush specifics.

Per Environment Log Stream.

The consequence of each environment being a distinct Worker script: its logs (via ) are a separate stream by construction, never interleaved with another environment's unless you point two terminals at two names. It exists as one of the genuine isolation wins of the pattern. The mistake: assuming a single tail session across "the Worker" shows everything, then missing production errors because you were tailing staging, see L04.

See Also.
Concepts and mental models behind this lab: concepts.md
Tooling reference: tools.md
Debug playbook when a lesson doesn't go as expected: debug.md
Copy paste deploy/rollback checklists: checklists.md
Grading rubric: rubric.md
Theory companions: (./environments/ index.md), (./processes/environments and deploys/ index.md), (./release management/ index.md), (./cicd pipelines/ index.md), (./zero downtime operations/ index.md), (./secrets management/ index.md), (./production access discipline/ index.md)


Part 18. Checklists.

Deploy Checklists.

These are the artifact this lab is for, copy them into a real file next to your Worker (or into
your team's runbook) and adapt the specifics. Every line is a checkbox. If an item doesn't apply to
your setup, delete it, don't leave unchecked noise. This file is produced during
L08, Checklists, and Rollback as a Button; the
narrative and the commands behind each item live there. The conceptual "why do environments exist"
material lives in./environments/ index.md; the broader process ladder
is in./processes/environments and deploys/ index.md.

Every checklist below assumes the two Worker lab topology from L01 L03: a top level Worker and an
block, deployed as two physically separate Workers with their own URLs, bindings,
secrets, and logs.

Pre deploy.

Run this before every deploy to production, no exceptions for "small" changes, small changes are
exactly the ones that skip review and break things.
Tests pass locally and in CI (whatever suite this Worker has)
The exact artifact being deployed is identified, a version id from
output, or a commit SHA if you're deploying straight from source
That same artifact was already deployed to staging and exercised there
(or the versions based equivalent) runs clean with no errors
Rollback target is known and written down: the current production version id, from
or
Rollback trigger is written down (see Rollback below), decide the "abort"
condition now, not during the incident
Any new bindings (KV, D1, R2, DO, queues) this deploy depends on already exist in the
production block, not just top level, bindings do not inherit
Any new secret this deploy depends on has already been set on the production environment, separately from staging's value
Someone who can act is actually around, not "on call in theory," genuinely reachable for the
next hour
Deploy window is sane, not the last five minutes before you're offline, not directly before
a weekend if this is a solo lab

Adapt: for a real team, add "PR approved by a second person" and "changelog entry drafted."
For this lab (solo, low stakes), the version identity and rollback target items are the ones that
actually matter, don't skip those two even in a lab.

Deploy.

The single most common catastrophic slip is deploying the right code to the wrong environment.
Every step below exists to make that mistake visible before it's irreversible.
State out loud (or in the terminal, as a comment) which environment you are targeting:
staging or production, by name, not by assumption
Confirm the Wrangler config has the environment block you expect: open the file and look
for (or env.production in jsonc), don't rely on memory
Run and confirm the account shown is the one you think it is
Deploy staging first, always, even if the change was already tested there in a branch:
(top level = staging in this lab's convention)
Verify staging responds correctly (curl the URL, check the expected output) before touching
production
Deploy production explicitly with:
Read the deploy output, confirm the Worker name printed is the suffixed one,
not the bare name
If using the versions/promote flow: confirm the version id being promoted to production via
is the exact same version id that was verified
in staging, not a rebuild
If this deploy adds a new cron or route trigger and you're on a versions upload flow, run
deliberately, it is not automatic

Adapt: if your pipeline auto deploys staging on every merge, this checklist starts at "deploy
production explicitly." Never adapt away the "confirm which environment" step, that's the one
line every real incident report has skipped.

Post deploy verification.

Checking beats assuming. Every item here is something you look at, not something you believe.
Hit the production URL directly and confirm a real response (not just a 200, check the
actual body/behavior changed as expected)
Run (or ) for a
minute and watch for errors on real traffic
Check (or the dashboard) to confirm 100% of production traffic
is on the new version, not split unexpectedly
Confirm the specific signal that says "this deploy worked", decide what that signal is
before deploying (a log line, a response field, a metric) and check it explicitly
Confirm staging is unaffected by the production deploy (different Worker, different URL, curl it, see it hasn't changed)
If the deploy touched a binding or secret, exercise the code path that uses it rather than
trusting the config diff
Note the wall clock time the deploy went live, for the incident/rollback record

Adapt: for a Worker with no meaningful state, this list is quick. For one that touches KV/D1,
add "spot check a real row" to the list.

Rollback.

The rollback trigger must be decided before the deploy starts, in Pre deploy above, this
section is what you do once that trigger fires. Whoever calls it doesn't need permission to act;
they need to already know these steps.
Trigger fired: state which one (error rate, failed health check, wrong behavior confirmed), write it down as it happens, not after
Anyone can call rollback who is currently on the deploy, don't wait for the person who
deployed if they've stepped away
Run (no version id) to flip 100% of traffic to the immediately previous
version, or to target a specific known good version
Confirm the rollback landed: hit the production URL again, confirm old behavior is back
Check to confirm the traffic split is 100% on the rolled back
version, not partial
Decide what to do about data written since the deploy went live:
If the new version wrote in a new/incompatible schema or format, identify exactly which
writes are affected (by timestamp, by version tag if you have one)
Confirm whether the rolled back code can still read that data safely, or whether it needs
a migration/cleanup pass
If data needs correction, do that as its own deliberate step, not blended into the panic
of the rollback itself
Record the wall clock time from trigger to "confirmed rolled back", this is the number you
improve over time
Write a short note: what broke, what the trigger was, how long rollback took

Do this on a calm afternoon, not just when things break: rehearse a real rollback against
production at least once and time it. An untested rollback path is a plan, not a capability, this
is the L08 exercise, not optional reading. Cross link./zero downtime operations/ index.md.

First deploy of a new service.

One time setup, done once per new Worker/service, distinct from every regular deploy after it.
confirms the account you're scaffolding into
Config format chosen deliberately (wrangler.jsonc or.toml) and noted in the repo
Wrangler version recorded, don't assume, don't hardcode elsewhere
Top level name and block both defined, confirming the two resulting Worker
names  are what you expect
Every binding this service needs (KV, D1, R2, DO, queues) is declared inside both the
top level block and the block, each pointing at separate underlying
resources, not shared ids
Every secret this service needs is set on both environments separately, with different
values
Durable Object migrations block present if any DO class is in use
Deploy staging, deploy production, curl both, confirm two distinct URLs/Worker names in the
dashboard
Coupling inventory written for this service (see
L03, What Isolation Actually Means)
Deploy token scoped for this service's CI, following Access request below
This checklist file itself copied into the new service's repo and adapted

Adapt: most of this is a one time cost. Once done, subsequent deploys use the regular
Deploy checklist above, not this one.

Access request.

What to state when asking for production access, and what happens when the window closes.
State the specific action you need to take (deploy, read a secret's existence, view logs), not a blanket "give me production access"
State the specific permission group needed (e.g. ), scoped
to the single account, not the broad "Edit Cloudflare Workers" template
State the time window the access is needed for
State who is granting it and who can revoke it
Confirm the token/access was actually scoped as requested, not broader "just in case", read
the token's permission list back before using it
When the window closes: the access is actually revoked, not left active "for convenience", check it's gone, don't just assume the reminder fired
If the access was a CI token: confirm it can't reach anything beyond the single environment
it was minted for (see L05 for how to prove this
with a deliberately under scoped token)

Cross link./production access discipline/ index.md
for the full policy version of this; this is the practiced until boring lab version.

Data move.

Custody checklist before moving data between systems or environments (e.g. copying a record from
production into staging for debugging, the single most common hole in otherwise good isolation).
Source data is preserved untouched, this is a copy operation, never a move and delete
The copy is reversible: you can identify and delete exactly what you copied, and nothing else
Blast radius is bounded before you start: you know exactly which rows/keys/objects will be
touched, not "everything matching roughly this pattern"
The copy target is confirmed by name before writing (which KV namespace id, which D1
database id), re check it's the staging one, not production
Sensitive fields are stripped or anonymized before the copy lands anywhere less trusted
The copy is verified after landing, read it back from the destination, don't assume the
write succeeded
The copy has an expiry or a follow up reminder to delete it, temporary debugging data doesn't
get to become permanent staging fixtures by default
If this was a "just this once, point staging at prod" request: it was refused, and the actual
need (a debugging session) was solved a structural way instead (an anonymized snapshot, a
read replica scoped to staging), not by temporarily bridging the two environments

Cross link./data custody/ index.md for the general policy;
L10, Scaling the Pattern for why "point staging at prod for
a debugging session" is the most common hole in an otherwise good isolation setup.

Environment isolation audit.

Run this periodically (e.g. quarterly, or after any new binding/service is added), isolation
erodes silently as people add "just one shared thing."
Re open the coupling inventory from L03 and re check every line, not just the new ones
For each binding type in use (KV, D1, R2, DO, queues, hyperdrive): confirm production and
staging still point at different underlying resource ids, diff the config file's
top level block against its block
Confirm no new shared secret was introduced, list secret keys per environment
( vs the staging equivalent) and confirm the key sets
and values are independently managed
Confirm no new service binding points staging at production or vice versa
Re attempt one crossing test from L09, Prove It (write via
staging, read via production) and confirm it still fails the way it should
Confirm the deploy token(s) in CI are still scoped to what they need, not broadened over time
Confirm the "accepted with reason" lines (shared account, shared billing, shared token
surface) are still accurate and still accepted, not silently expanded
Date and sign this audit pass, however informally, so the next one has a baseline

Cross link./secrets management/ index.md./threat modeling/ index.md.

Incident.

The first fifteen minutes, when something in production is wrong right now.
State what's actually observed (the symptom), not a guess at the cause
Confirm which environment is actually affected, check the URL/Worker name you're looking at,
don't assume
Check for errors in real time
Check, is this a fresh deploy, or has it been broken longer?
Decide: is this a rollback situation? If yes, go straight to Rollback above, don't debug in place while production stays broken
If not an obvious rollback (e.g. an upstream dependency, not the deploy itself): identify the
specific external system involved
Announce status somewhere durable (a channel, a note) even if it's just you, future you
needs the timeline
Do not make untested changes directly to production to "try something", every action taken
during an incident should be one you could also do calmly

Cross link./incident response/ index.md for the full
process; this is the pocket version scoped to this lab's two Worker setup.

Pre mortem questions.

Ask these before anything risky (a first deploy, a schema change, a migration, a new binding), short enough to actually ask every time.
What is the specific thing that would make this a bad idea, and have I checked for it?
If this breaks, what is the blast radius, one environment, or could it somehow reach both?
Is there a mechanism (not a habit) that keeps this change from touching production if I only
meant to touch staging?
What's the rollback for this specific change, and do I already know how to run it?
Who else needs to know this is happening, and have I told them?
Am I about to do this because it's late/I'm tired/I want it done, and would I make the same
call on a calm afternoon?

How to use these.
Copy the section you need into your own runbook or repo, don't keep this whole file open as a
reference during a live deploy, pull just the checklist that applies.
Adapt freely: delete items that don't apply to your setup, add the one or two that are specific
to your service. A checklist that doesn't match reality gets skipped, and a skipped checklist is
worse than no checklist, it creates false confidence that something was checked.
Keep each list short enough to actually run every time. If Pre deploy grows past what you'll
really do before a Tuesday afternoon patch, split it into "always" and "for risky changes only."
The two items that matter most across every list here: know which environment you're touching,
and know your rollback target before you need it. If you keep only two disciplines from this
whole file, keep those.
Revisit this file itself after your first real incident or your first real rollback, add
whatever step would have caught it sooner.

See also./environments/ index.md, conceptual guide to what environments are./processes/environments and deploys/ index.md, the process ladder this lab makes concrete./release management/ index.md./cicd pipelines/ index.md./zero downtime operations/ index.md./secrets management/ index.md./production access discipline/ index.md./data custody/ index.md./incident response/ index.md./threat modeling/ index.md./lessons/L08 checklists and rollback.md, where these checklists are built and the rollback rehearsed./lessons/L09 prove it.md, the adversarial pass these checklists assume you've run at least once
