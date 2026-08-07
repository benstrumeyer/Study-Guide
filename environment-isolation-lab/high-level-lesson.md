# Environment Isolation Lab — High-Level Lesson

## Orientation: what you're actually building this week

You already run real infrastructure — a droplet, tunnels, Tailscale, sites people actually hit. So this
guide is not going to explain what an environment is. `../environments/_index.md` does that, and it's worth
reading once for the vocabulary. This guide has one job: put you in front of a keyboard, twice, and have you
walk away with two live Cloudflare Workers and — this is the part that actually matters — the ability to
prove, not assert, that one of them cannot touch the other.

Here's the source teaching this whole lab is built from, verbatim, because it's short and it's the entire
spec: "deploy something to Cloudflare and treat it as production. make 2 workers, give them domains, call one
production. then learn how to isolate the prod one from the other. learn how data flows, how access control
chain is managed, how secret custody is handled. if you do everything right, prod and stage should physically
have no means to affect each other. code is code in github, deployment is what makes it real." That's it.
That's the whole assignment. Everything in the ten lesson files is just that paragraph, unpacked into
something you can actually do with your hands on a keyboard, on a free Cloudflare account, in a handful of
sittings.

Notice the load-bearing phrase: "physically have no means." Not "we're disciplined about it." Not "we have a
policy." Not "we'd notice." A mechanism, or the absence of one. That's the whole intellectual content of this
lab and it will come back on every single rung: for every wire that could connect stage to prod, you either
cut it and can point at the command that cut it, or you accept it with a written reason, out loud, in a file,
where you can be asked about it later. Isolation, in this lab's vocabulary, is not a feeling. It's a claim you
can back up with a failed command and a transcript.

A word on scope, since you're used to bigger systems: this lab is deliberately tiny. Two Workers, no
framework, free tier the whole way. That's not because the ideas are small — it's so the entire chain fits in
one person's head at once, with no distractions from framework quirks or infra bills. Everything you learn
here about the three chains — data flow, access control, secret custody — is the same shape whether you're
running two Workers or twenty microservices behind three clouds. The scale changes. The chain questions do
not.

A note on why this particular lab is worth your time given what you already run. You've got a droplet
serving real traffic, Cloudflare tunnels routing to it, Tailscale stitching your devices together, sites that
people other than you actually visit. None of that is toy infrastructure — but notice that almost all of it
lives in one account, one droplet, one you. That's a perfectly reasonable way to run a solo operator's stack,
and this lab isn't here to tell you it's wrong. It's here to give you the vocabulary and the muscle memory for
the question that comes up the instant a second person, a second environment, or a second stage of risk
enters the picture: what, specifically, connects the thing that can break to the thing that must not. You
already know how to build things that work. This lab is about building things that fail safely when they
fail, by construction, rather than by luck or vigilance. That's also, not coincidentally, close to the exact
question a staff-level interviewer is listening for when they ask "walk me through how you'd deploy this
safely" — they are not asking whether you can `wrangler deploy`. They are asking whether you can answer, on
the spot, where data flows, who can touch production, and who holds the keys. This lab exists so that
question stops being scary.

Three companion facts before we start, all verified against Cloudflare's current docs as of when this was
written (Cloudflare moves fast, so if something here contradicts what you see on screen, trust the screen and
note the drift): first, `wrangler publish` is gone — fully retired, no trace of it in the current command
docs, replaced entirely by `wrangler deploy`. If you find an old blog post or a Stack Overflow answer using
`publish`, it's stale; use `deploy`. Second, Cloudflare currently recommends the JSON config format
(`wrangler.jsonc`) for new projects — some newer features are JSON-only — though `wrangler.toml` still works
and you'll see it in most existing tutorials. You'll pick one deliberately in Part 1, not out of habit. Third,
run `wrangler --version` yourself and write down what you get; this lab avoids hardcoding a version number
because flags here are version-gated and Cloudflare ships fast.

One more scoping note: this guide sits next to a stack of theory guides that explain concepts this lab only
uses. `../environments/_index.md` covers what environments are conceptually. `../processes/environments-and-deploys/_index.md`
covers the process ladder around promoting code through them. `../release-management/_index.md`,
`../cicd-pipelines/_index.md`, `../zero-downtime-operations/_index.md`, `../secrets-management/_index.md`, and
`../production-access-discipline/_index.md` each go deeper on one slice than this lab needs to. Read them when
you want the "why" behind a rung; this guide is only the "do."

Here's the build order, ten parts, one lesson file each, plus a `checklists.md` sibling you'll produce real
copy-paste artifacts into. Read this whole file once on the couch — it's meant for voice Q&A, back-and-forth,
whatever questions come up — then go do the rungs at your desk, one sitting per part or a few together if
you're on a roll.

---

## Part 1 — Deployment Is What Makes It Real

Lesson file: `./lessons/L01-deployment-makes-it-real.md`

The first thing you're going to do is cross a line that a lot of engineers cross without noticing they
crossed it: the moment between "this runs on my machine" and "this has a URL." Locally, code is a private
thought experiment — you can break it, restart it, nobody's affected. The instant it's reachable from a phone
that isn't your laptop, on a network you don't control, it becomes a public commitment. That's the whole
point of Rung 1, and it's why the source teaching starts with "deploy something to Cloudflare and treat it as
production" before it says anything at all about isolation. You can't reason about isolating two things until
one of them is real.

Mechanically, the rung is: install Wrangler (Cloudflare's CLI), run `wrangler login` and then `wrangler
whoami` — actually read the output, actually confirm you're pointed at the account you think you're pointed
at, because "wrong account" is a real and common way to waste an afternoon. Scaffold a Worker with `wrangler
init`, which uses Cloudflare's C3 scaffolding tool under the hood. Run it locally with `wrangler dev` and
watch it work on localhost. Then run `wrangler deploy` and watch the exact same code become a URL on the
public internet. Pull out your phone, get off your home Wi-Fi if you can (cellular data works fine), and hit
that URL. That's the crossing. Nothing subtle about it — but it's worth sitting with for a second, because
every isolation problem in the rest of this lab exists only because deployment is what makes code real, and
"real" means it can be depended on, attacked, or broken by someone who isn't you.

Two choices you'll make deliberately here rather than by habit, because "by habit" is exactly the failure
mode this whole lab is trying to train out of you. Config format: `.toml` is what most tutorials still use,
but Cloudflare's current guidance points new projects at `.jsonc`, partly because some newer platform
features are JSON-config-only. Pick one, write down why. Wrangler version: whatever `wrangler --version`
reports right now — don't assume it matches what you read in an older doc, and don't let this guide hardcode
a number for you, because Cloudflare ships fast and the number you're looking at today will be wrong in three
months.

On free-tier limits: they exist, they're generous enough that this entire ten-rung lab will not come close to
touching them, and the actual numbers change often enough that hardcoding them here would just be another
thing to go stale. Check the current pricing page if you're curious about specifics; the qualitative fact —
"there's a ceiling, it's high enough for a lab, don't worry about it" — is all you need to proceed.

You're done with Rung 1 when you have a URL written down somewhere, and a paragraph — just a few sentences —
on what changed about the code's risk profile the moment it got that URL. That paragraph is not busywork. If
you can't articulate what changed, you haven't actually internalized the crossing, and the rest of the lab
will feel like arbitrary hoop-jumping instead of a chain of consequences.

Worth naming explicitly what belongs in that paragraph, since "what changed" is easy to answer shallowly.
Locally, the only person who can hit your code is you, on your machine, and a crash just means you restart a
process. The moment it's a URL, the set of people who can hit it includes anyone who guesses or finds the
address, the timing of every request is out of your hands, and a crash is now something a stranger
experiences rather than something you cause yourself and immediately fix. None of that requires a second
environment to be true — it's true the instant Rung 1's single Worker goes live, and it's the reason the
source teaching insists you "treat it as production" even when it's the only Worker that exists. Production
isn't a label Cloudflare assigns; it's a stance you take toward a piece of running code, and Rung 1 is where
you first practice taking it.

---

## Part 2 — Two of Everything, and One of Them Is Production

Lesson file: `./lessons/L02-two-of-everything.md`

Now you do it again — a second Worker, a second URL — and here's where the lab's central mechanical fact
enters: in Cloudflare's model, an environment is not a soft toggle inside one config file. It's a name that
causes an entirely separate deployed object to exist. Concretely: if your top-level Worker is named
`my-worker`, and you add an `[env.production]` block (or the equivalent `env` object in jsonc), Cloudflare
deploys a Worker that is, literally, named `my-worker-production`. Not a flag on the same Worker. A different
Worker, with its own URL, its own bindings, its own secrets, its own logs. This one fact is worth sitting with
longer than it looks like it deserves, because almost every mistake people make with Cloudflare environments
comes from treating `[env.production]` like an if-statement instead of what it actually is: a factory for a
distinct deployed script.

So the rung is: add that environment block, deploy the top-level version with plain `wrangler deploy`, deploy
the environment version with `wrangler deploy --env production` (or set a `CLOUDFLARE_ENV` variable and run
plain `deploy` — either works). Go look at the Cloudflare dashboard and find two separate Worker entries.
Curl both URLs. Watch two different responses (or the same response from two different objects — the point
is there are two objects, verifiable, not implied). This is the "declare one production in writing" moment
from the source teaching, and it's meant literally: after you've deployed both, write a README section that
names which URL is production, states in plain language what "production" means for this specific lab (what
you've promised not to do to it, what would count as breaking your own rule), and commits that sentence to
the repo. That non-technical half is not decoration. A team's shared belief about which URL is "the real one"
is itself a coupling — a social one — and writing it down is the cheapest isolation work you'll do all lab.

One deliberate scoping note, straight from the grounding facts rather than a guess: design this rung to run
entirely on the default `*.workers.dev` subdomains Cloudflare gives every Worker for free, rather than reaching
for a custom domain. Whether Workers custom domains require a paid plan, or require the zone's nameservers to
be Cloudflare-managed, isn't something this guide can confirm from current docs — sources are inconsistent.
If you want to chase down a real custom domain for "production" later, go verify the current requirements
yourself before you build the exercise around them; don't let this guide's silence read as permission to
assume they're free. `*.workers.dev` sidesteps the question and the lab doesn't need a pretty domain to prove
its point.

Mermaid picture for this rung, worth sketching by hand before you look at the lesson file's version: one
config file at the top, two arrows fanning out to two boxes labeled with their real deployed names
(`my-worker` and `my-worker-production`), each box with its own URL underneath. One config, two physically
separate deployed Workers — that's the whole rung in one picture.

---

## Part 3 — What Isolation Actually Means: The Coupling Inventory

Lesson file: `./lessons/L03-what-isolation-means.md`

This is the rung the rest of the lab runs on, and it's the one I'd push back on skipping even though it
produces no new deployed thing — it produces a document, and the document is what turns "I deployed two
Workers" into "I understand what isolating them requires." You're going to sit down and list, exhaustively,
every candidate wire between your two environments. Shared account. Shared credential or API token. Shared
data store — KV namespace, D1 database, R2 bucket, Durable Object class. Shared queue. Shared cache. Shared
domain or zone. Shared config file. Shared deploy pipeline. Shared observability sink (where do the logs
actually go). Shared third-party dependency (an external API both environments call with the same key, say).

For each one, three columns: does this wire exist right now in your two-Worker setup; what specific action
cuts it; what command, run afterward, proves it's cut rather than just probably cut. That last column is the
discipline. "I'm confident KV is separate" is not the same claim as "I ran `wrangler kv:key get` against the
production namespace for a key I only wrote to staging, and it came back empty" — one is a belief, the other
is evidence, and this whole lab is training you to produce the second kind of sentence on demand.

Now the honest ceiling, and this is where a lesser guide would let you feel more secure than you are: your
`[env.production]` block gives you real, genuine isolation at the workload level — separate scripts, separate
bindings, separate secrets, separate URLs, separate logs. That's not nothing. But it does not touch anything
at the account level. Billing and usage counters — requests, CPU-time, KV reads, all of it — roll up to one
account regardless of how many environments you've declared inside it. The API-token surface is shared; a
token scoped broadly enough touches both environments whether you meant it to or not. Account-level settings
apply account-wide, full stop. `[env.production]` is a deployment boundary. It is not a security boundary.
Getting genuine hard isolation — separate billing, separate blast radius, separate quota pools — requires
separate Cloudflare accounts, not just separate environment blocks inside one account. Part 10 comes back to
this exact distinction when you scale the pattern up; for now, just hold the honest line: your two Workers are
well-isolated at the workload layer and NOT isolated at the account layer, and both halves of that sentence
need to be true in your writeup.

You finish this rung with the inventory committed to the repo, every line marked one of three ways: cut (with
the command that proved it), to-cut (you know the fix, haven't done it yet — that's fine, but say so), or
accepted-with-reason (this coupling is real, you're not eliminating it, here's why — shared account being the
obvious one on a free-tier lab). The standard stays "no mechanism," not "we're careful" — but "accepted with
reason" is how the standard survives contact with reality: some couplings genuinely cannot be cut at this
scale, and the honest move is to say so in writing rather than pretend they don't exist.

A trap worth naming before you sit down to write the inventory: it's tempting to only list wires you already
know how to cut, and quietly skip the ones you're not sure about. Resist that. The value of this document
comes precisely from the entries you're uncertain about — "I think our deploy pipeline is the same GitHub
Actions workflow for both environments, and I'm not sure yet whether that's a problem" is a more useful line
than silence, because it's the seed of Rung 7's work. An inventory with only comfortable entries on it isn't
an inventory, it's a highlight reel. And when you're stuck deciding whether something counts as a coupling at
all, the test is simple: if changing or breaking one environment's copy of this thing could, through any path
you can currently think of, change what the other environment does or serves, it's a coupling — write it down
and figure out the cut later, don't pre-filter based on how easy the cut looks.

---

## Part 4 — Trace the Data Flow: Prove No Read or Write Crosses

Lesson file: `./lessons/L04-trace-the-data-flow.md`

This is where you cut the first real wire from the inventory, and it's built entirely around one gotcha that
Cloudflare states plainly but that trips almost everyone the first time: most top-level settings inherit down
into an environment block automatically — routes, the `workers_dev` flag, most general config — but bindings
and environment variables explicitly do not. Cloudflare's own words: "bindings and environment variables are
non-inheritable, and must be specified per environment." That means `vars`, secrets, and every binding type —
`[[kv_namespaces]]` (with `binding` and `id`), `[[d1_databases]]` (`binding`, `database_name`, `database_id`),
`[[r2_buckets]]` (`binding`, `bucket_name`), `[[durable_objects.bindings]]` (`name`, `class_name`, plus a
`[[migrations]]` block that shows up the first time a Durable Object class enters the picture),
`[[queues.producers]]`/`[[queues.consumers]]`, and `[[hyperdrive]]` — every one of those has to be
re-declared, separately, inside every `[env.NAME]` block, pointing at genuinely different underlying
resources. Skip this and the common failure mode is: you define a KV binding at the top level, assume
staging and production both inherit it, and either both environments silently share the same store, or one of
them silently gets nothing. Neither failure announces itself; you find out by getting confused data later,
which is exactly the kind of bug this lab exists to make you immune to.

So the build: separate KV namespace IDs for staging and production. Separate D1 database IDs, same idea. Then
the proof, which is the actual point of the rung and not optional — write a distinctive, unmistakable value
(a string with today's date and the word "staging" in it, say) through the staging Worker, then try to read it
back through the production Worker. Confirm the miss. Do it in the other direction too — write something
through production, try to read it via staging, confirm that miss as well. Two failed reads, both
transcripted, is your proof. Not "I set up separate namespace IDs so it should be fine" — the actual attempt,
the actual failure, written down.

Extend the same trace outward to logs. `wrangler tail <worker-name>` attaches to exactly one deployed script
by name — since each environment is its own distinct Worker (Part 2's lesson, paying off again here), tailing
is inherently per-environment already; you just point it at `my-worker` versus `my-worker-production` and
confirm the two streams genuinely don't mix. Useful flags on `tail`: `--format json` or `pretty`, `--status`
to filter by outcome, `--search` to filter on console.log content, `--sampling-rate` if volume gets heavy.
Beyond live tailing there's a persisted/queryable logging layer (Workers Logs / Logpush) but the exact current
configuration commands for that layer weren't independently verified for this guide — describe it
qualitatively if you go looking, and check the docs yourself before you build automation around specific
syntax there.

Artifact for this rung: a data-flow diagram (per-environment bindings pointing at separate resources, with
the forbidden cross-environment edge drawn as a dotted, crossed-out line) plus the actual transcript of both
crossing attempts failing. That transcript is worth keeping around past this lab — it's the single most
convincing three-line proof of isolation you'll ever be able to hand someone in an interview.

Push the data-flow trace one step further than the obvious KV-and-D1 case, because in a real system the wire
you didn't think about is usually the one that bites you. What about a third-party API both environments
happen to call — a weather API, a payments sandbox, whatever your Worker talks to? If staging and production
share the same API key for that dependency, then from that dependency's point of view your two environments
are indistinguishable, and any rate limit, quota, or side effect one environment causes lands on both. That's
a data-flow coupling exactly as real as a shared KV namespace, it's just external instead of internal, and
it's the kind of thing that doesn't show up until Part 3's inventory forces you to go looking for it on
purpose. If you've got a Worker calling anything external in this lab, give staging and production separate
credentials for it now — it sets up Part 6 cleanly and it closes a hole a shared-KV fix alone would leave wide
open.

---

## Part 5 — Trace the Access-Control Chain: Human to Production Change

Lesson file: `./lessons/L05-trace-the-access-chain.md`

Data isolation answers "can the two Workers touch each other's storage." This rung answers a different
question entirely: by what sequence of steps does a human being cause production to change at all, and what
is the smallest set of permissions that sequence actually requires? Cloudflare's access model here is API
tokens scoped to permission groups at the account or zone level — not all-or-nothing account access, granular
groups like "Account · Workers Scripts · Edit." For a steady-state redeploy of a Worker whose KV, D1, and R2
resources already exist, that one permission group is sufficient. It's only a first deploy — one that
auto-provisions new bindings by name — that additionally needs edit rights on each resource type actually
being created (KV Storage Edit, D1 Edit, R2 Storage Edit, as applicable). The best-practice move, per
Cloudflare's own guidance, is scoping a deploy token to the single account you're deploying into and granting
only the permission groups that specific deploy recipe needs — resisting the temptation to reach for the
broad "Edit Cloudflare Workers" template token because it's the first thing the dashboard offers you.

Here's the proof step that most people skip, and skipping it is exactly the difference between believing in a
boundary and knowing one: mint a token deliberately scoped too narrowly — missing the KV edit permission,
say, if your deploy needs it — and actually try to deploy with it. Watch it fail. Read the refusal message
word for word. Paste that refusal into your writeup. A permission boundary you have never watched say no is
an assumption wearing a permission boundary's clothes. This is the single cheapest, highest-signal exercise in
the whole lab, and it takes about four minutes.

Then trace the second route, the one almost everyone forgets exists: whoever controls DNS, or the zone
itself, can redirect or replace what "production" resolves to without touching the Worker's code, its
bindings, or its deploy pipeline at all. If your access-control story only accounts for "who can push code,"
you've secured one door and left another one standing open with no lock on it. `../production-access-discipline/_index.md`
and `authorization` go deeper on this generally; this rung just wants you to have actually drawn both routes —
the deploy-token route and the DNS/zone route — on paper, as two genuinely independent paths from a human to
a changed production, because they need two independent answers, not one.

Mermaid picture: two arrows from a human icon, one through "deploy token → Workers Scripts Edit → wrangler
deploy → production Worker," the other through "DNS/zone control → production hostname target changed." Two
routes, drawn as visibly separate, because they are.

It's worth sitting with why the DNS/zone route gets its own paragraph instead of a footnote. In most teams'
mental model, "who can change production" quietly collapses to "who can deploy the app," because that's the
route people exercise every day and the one CI pipelines are built to gate. But zone-level and DNS-level
control is usually granted more loosely — sometimes to an ops or infra person who has never touched the
Worker's code and isn't in the deploy pipeline's approval chain at all — precisely because nobody thought of
it as "changing production" in the same sense. It is, though: pointing the production hostname at something
else is functionally identical to deploying different code, from the point of view of anyone hitting that
hostname. If your access-control writeup for this rung only has one arrow into the diagram above, go find who
holds the second one before you call the rung done.

---

## Part 6 — Secret Custody: Write-Only by Design

Lesson file: `./lessons/L06-secret-custody.md`

Secrets in Cloudflare Workers are scoped per-Worker, not per-account — which, given Part 2's fact that each
environment is its own Worker, means secrets are naturally per-environment too, as long as you set them that
way deliberately rather than assuming it. You set a secret with `wrangler secret put <KEY>`, and this is
worth noticing precisely: it prompts you for the value on stdin. It never accepts the value as a command-line
argument. That's not a missing feature — it's deliberate, because a value passed as a CLI arg lands in your
shell history and in the process list where anyone with access to the machine (or a shared terminal, or a
screen-share) can see it. To target a specific environment, add `-e`/`--env <name>` to `put` or `delete`;
there's also a newer `wrangler versions secret put/delete/bulk` family for managing secrets alongside
gradual-deployment version rollouts specifically. `wrangler secret list` (with `--format json` or `pretty`)
shows you key names only — never values, by design, always. `wrangler secret bulk <FILE>` loads up to a
hundred secrets at once from a JSON or `.env` file, and setting a key's value to `null` in the JSON deletes
that key.

The fact that reorganizes how you think about secrets entirely: values cannot be read back. Not "cannot be
read back easily" — cannot, at all, through any command this CLI exposes. That single constraint reshapes
three things you'd otherwise take for granted. "Verify the secret is set correctly" cannot mean "cat it and
look" — it has to mean re-put the value you expect and confirm the dependent system accepts it, or actually
exercise the code path that uses it. "Rotate the secret" means re-put a new value and redeploy — there is no
"read the old one first" step available to you. "Recover a lost secret" means regenerate it at the upstream
source that issued it in the first place (the API you're calling, the database you're connecting to) — there
is no local backup to restore from, because the whole design intentionally refuses to let one exist.

Keep the `vars`-versus-secrets line sharp while you're in here: `vars` are plaintext, live right in your
config file, fine for hostnames and feature toggles and anything you wouldn't mind someone reading over your
shoulder. Secrets are encrypted, set out-of-band via the CLI (or dashboard, or API), and never touch the
config file at all. If you find yourself tempted to put a credential in `vars` because it's more convenient
to see in the file, that's the tell that you've got the wrong tool for what you're storing.

The proof for this rung: hand staging and production genuinely different credentials to some dependency you
control — even something as simple as a shared secret your own Worker checks against, or a real API key if
you've got a service that issues test versus live keys. Then deliberately present staging's credential to the
production dependency and watch it get refused. That refusal, transcripted, is the whole proof: staging and
production don't just have different secrets, they have secrets that matter, in the sense that presenting the
wrong one produces a real, observable rejection rather than a silent pass-through.

Notice the shape of that proof and how it differs from the ones in earlier rungs. In Part 4, "prove no data
crosses" meant a store refusing a read it never received. Here, "prove secrets are genuinely separate" means
a dependency actively rejecting a credential it did receive — the staging secret arrives at production's
front door and gets turned away by name, not by absence. That distinction matters because it's the difference
between "this couldn't have worked" and "this could have worked and specifically didn't," and the second one
is the stronger claim. If your dependency happens to accept any well-formed-looking key without actually
checking it against anything (a lot of quick test setups are built exactly this loose), this rung is telling
you that on its own — you'll try to get a refusal and get a silent success instead, which is itself useful
information about a gap in the dependency, not a failure of the exercise.

---

## Part 7 — The Deploy Pipeline: Retiring the Laptop

Lesson file: `./lessons/L07-the-deploy-pipeline.md`

Up through Part 6, you've been deploying by hand, from your own machine, with your own login. That's fine for
learning the shape of the thing, but it leaves your laptop as a standing, always-available path straight to
production — which is itself a coupling the Part 3 inventory should have flagged. This rung closes it. You
move both deploys into CI, mint two separate tokens — one scoped to staging's needs, one scoped to
production's — and then you run the actual proof: take the staging job's token, point it at the production
deploy step once, and watch it refuse, the same "watch it say no" discipline from Part 5 but now aimed at
your pipeline instead of your own terminal. Then — and this is the part that's easy to skip and shouldn't
be — you actually revoke the laptop's own ability to deploy production. Not "keep it around just in case."
Revoke it. "Just in case" is precisely the kind of standing exception that turns into the mechanism you swore
didn't exist.

The second idea in this rung is subtler and arguably more valuable long-term: promote an immutable artifact
instead of rebuilding the code separately for each environment. `wrangler versions upload [<PATH>]` creates a
version of your Worker without deploying it anywhere — it just exists, addressable by an ID. `wrangler
versions deploy` then puts a specific version into service, targeted by `--version-id` or `--version-tag`.
The payoff: the exact bytes that passed through staging and got a green light are the identical bytes that go
live in production — not a rebuild from the same source that might, in principle, produce something subtly
different. That's a stronger promise than "we deployed the same branch twice." One wrinkle worth knowing
before you build around this: with versions-upload-based flows, cron triggers and route triggers are applied
separately, via `wrangler triggers deploy` (still experimental at time of writing) — a promotion pipeline that
uses versions has to handle that step consciously, it doesn't happen for free alongside the version deploy.

Other commands worth having in your pocket here: `wrangler versions list` shows the ten most recent versions;
`wrangler versions view <VERSION-ID>` inspects one; `wrangler deploy --dry-run` is a decent smoke check to
wire into a pipeline before it does anything real. And once more, because it matters enough to repeat:
`wrangler publish` does not exist anymore, in any form this guide could verify — if a pipeline template you
find online still calls it, that template is stale; use `wrangler deploy`.

Mermaid picture: merge to main → upload version → deploy that version ID to staging → manual approval gate →
the same version ID (not a rebuild) deploys to production. The identity of the version ID crossing the gate
unchanged is the whole point of the diagram. `../cicd-pipelines/_index.md`, `github-actions`, and
`../release-management/_index.md` go much deeper on pipeline design generally — this rung just wants the
concrete Cloudflare mechanics of one working promotion path.

---

## Part 8 — Checklists, and Rollback as a Button

Lesson file: `./lessons/L08-checklists-and-rollback.md`

This is the rung where you produce `./checklists.md` as a real, standalone artifact — four checklists, meant
to be copy-pasted and actually followed, not read once and admired. Pre-deploy: tests green, the specific
artifact or version ID you're about to ship identified by name, the rollback target already known before you
start (not figured out after something breaks), someone actually awake and watching. Deploy: the literal
ordered command sequence, with a verification step after each command rather than a wall of commands run
blind. Post-deploy: hit the health check, tail the logs, name the specific signal that tells you it worked —
not "seems fine" but a concrete thing you looked at. Rollback: the exact ordered commands a tired person at
2am could follow without having to reconstruct anything from memory.

The rule underneath all four checklists, and the one thing to hold onto if you forget everything else from
this rung: the rollback trigger is decided and written down *before* the deploy starts, not improvised in the
moment something looks wrong. Deciding under pressure, mid-incident, whether things are bad enough to roll
back is a worse decision every time than deciding in advance what "bad enough" means and just checking against
that list.

The commands that make rollback fast rather than theoretical: `wrangler deployments list` shows the ten most
recent deployments; `wrangler deployments status` shows the current production traffic split right now.
`wrangler rollback [<VERSION_ID>]` is the button — it immediately flips 100% of traffic to the version you
name (or the previous one, if you leave the ID off) across every route and domain, instantly. That's a
meaningfully different tool from `wrangler versions deploy --percentage <0-100>`, which does a gradual,
partial traffic split across recent versions rather than an instant full flip. Know which one you're reaching
for before you need either at 2am.

One thing to check yourself before you lean on it: whether gradual deployments are available on Cloudflare's
completely free plan appears likely from how the docs are worded, but this guide could not find an explicit
statement confirming it either way — check the current docs before you design a checklist that assumes
`--percentage` is available to you specifically.

The part of this rung you cannot skip and cannot fake: actually rehearse a rollback against your real
production Worker, on a calm afternoon with nothing on fire, and write down the wall-clock time it took from
"decide to roll back" to "confirmed traffic is back on the old version." An untested rollback path is a plan.
A rehearsed one, with a timed transcript, is a capability — and those are different things even though they
read the same in a document that's never been exercised. `../zero-downtime-operations/_index.md` is the
theory companion here if you want the deeper why.

---

## Part 9 — Prove It: The Adversarial Pass and the Attestation

Lesson file: `./lessons/L09-prove-it.md`

Every rung so far has built something and then verified it once. This rung's job is different: go back
through the entire Part 3 inventory and genuinely try to break every boundary you think you built, on purpose,
adversarially, as if you were someone who wanted to prove you were wrong. Try to write staging KV and read it
from production. Try the reverse. Present the staging credential to the production dependency again, this
time as an attacker would, not as a tidy demonstration. Try to deploy production using the staging deploy
token. Delete a staging binding and confirm — actually confirm, don't just assume — that production notices
nothing at all. Delete a production secret and then restore it, timing the recovery, since Part 6 already
taught you the old value can never be read back, only regenerated. Reach production from inside the staging
Worker over the open internet and confirm it receives exactly the treatment a total stranger would get —
nothing more, no special back door because the two happen to share a lab.

Every single attempt gets three lines in your transcript: the exact command you ran, the exact output you
got, and your verdict on what it proves. That discipline — command, output, verdict, every time, no
exceptions — is what turns "I think this is isolated" into a document someone else could read and actually
trust, because they can see the same evidence you saw rather than taking your word for the conclusion.

The output of this rung is a dated, signed isolation attestation — genuinely worth treating as a real
document, not a throwaway note. For every coupling in your Part 3 inventory: what the mechanism connecting
staging to production would have been if it existed, what specific action eliminated it, the specific evidence
that it's gone (pointing back at a transcript line from this rung), and — for the couplings that couldn't be
eliminated at this scale, the honest ones from Part 3 like shared account, shared billing, shared token
surface — an explicit accepted-with-reason line rather than silence. This document is the difference between
someone who can say "I set up two environments" and someone who can say what their boundary is actually made
of, down to the mechanism, and that difference is exactly what an interviewer probing this area is trying to
find out about you. `threat-modeling`, `engineering-safely`, and `incident-response` are worth a look if this
rung makes you want to think harder about adversarial thinking generally.

There's a psychological hurdle in this rung worth naming, because it's real and it's common: after eight
rungs of careful building, it feels almost rude to turn around and attack your own work. Resist that
reluctance directly — it is the exact same reluctance that leads real teams to skip their own security review
because "we built it carefully, it's probably fine." The entire premise of this lab, all the way back to the
source teaching's "physically have no means," is that carefully-built and adversarially-verified are
different claims, and only the second one is a fact you're entitled to state to someone else. You are not
looking for reasons to doubt yourself generally; you are looking for the one specific mechanism you missed,
because in a real system, mechanisms you missed are exactly the ones that get found by someone with less
goodwill toward your work than you have.

---

## Part 10 — Scaling the Pattern: From Two Workers to a Real Estate

Lesson file: `./lessons/L10-scaling-the-pattern.md`

The last rung turns the lab outward in two directions at once: reproduce what you built as code, and then
apply everything you've learned to an estate you did not build yourself.

Three decisions to actually make, not just read about. First: separate Cloudflare accounts versus separate
projects inside one account. You now know precisely what the harder split buys you — genuine billing
separation, genuine credential-surface separation, genuine blast-radius separation — and precisely what it
costs — more accounts to manage, more tokens to rotate, more surface for configuration drift between them.
Part 3's honest ceiling about what `[env.production]` does and doesn't isolate is exactly the fact this
decision hinges on. Second: making environments a first-class concept in infrastructure-as-code, so that "
staging and production are identical except these six specific values" is a rule enforced by tooling rather
than something a human has to remember to check by eye every time — `terraform` and `design-docs-adrs` are
the natural next reading if this direction interests you. Third, and the one that trips up more real teams
than any of the others: what changes once a database enters the picture — schema migrations that have to run
against both environments without one leaking into the other, seed and properly anonymized data for staging,
backup and restore procedures, and the single most common isolation hole this guide knows of in setups that
are otherwise genuinely good: someone, under deadline pressure, points staging at a production database
replica "just for this one debugging session." That hole needs a structural answer — something that makes the
shortcut simply unavailable — not a disciplinary one that just asks people not to do it. `database-migrations-schema-evolution`
and `multi-tenancy` go further on this specifically.

The rung ends by turning the whole lab into a repeatable move: a day-one audit, built entirely on the three
chain questions this lab trained into you from Part 4 through Part 6 — where does data actually flow, what is
the real path from a human to a production change, who can actually read the secrets — applied to a system
someone else built, one you're walking into fresh. Alongside the audit itself: how to ask those three
questions out loud, in a room, without sounding like you're conducting an audit on someone (nobody enjoys
being audited, everyone can get behind "let's make sure prod is safe together"), and how to take whatever you
find and rank it, then propose exactly one remediation small enough that it could actually happen this
quarter rather than a report that reads as "everything here is wrong."

Deliverable for this last rung: the infrastructure-as-code version of your original two-Worker lab, plus a
short written findings note on a real system you didn't build. Mermaid picture: the lab you just finished,
branching into the three scaling axes (accounts, IaC, data), converging back into one repeatable audit you can
now run on anything.

One last thing worth saying plainly, because it's easy to let this rung feel like it's asking you to
over-engineer a two-Worker hobby lab into an enterprise platform: the point is not that your lab needs
Terraform, a second Cloudflare account, and a database migration strategy. It almost certainly doesn't — a
free-tier lab with two Workers is exactly the right size for what it's teaching, and adding real IaC to it
would mostly add ceremony, not insight. The point is that you now understand what each of those three axes
buys and costs precisely enough to make the actual decision — for this lab, for a real client project, for
whatever you build next — deliberately, instead of by copying whatever the last team you worked with happened
to do. That's the actual transferable skill this entire ten-rung lab has been building toward: not "I know how
to isolate two Cloudflare Workers," but "I know how to walk into any system and ask the three questions that
tell me whether its isolation is real or assumed."

---

## The Whole Lab in One Sitting: Build Order

If you're the type who wants the map before the territory (you are), here's the full arc compressed to ten
lines. Deploy one Worker and get a URL, and feel what changes when code becomes reachable. Deploy a second and
declare, in writing, which one is production. Write the coupling inventory — the document the rest of the lab
runs on — and be honest about the account-level ceiling `[env.production]` can't reach. Give each environment
its own storage and prove, with a failed read in both directions, that nothing crosses. Trace who can change
production and watch an under-scoped token get refused. Give each environment its own secrets and watch a
wrong credential get rejected by something that actually cares. Move both deploys into CI, prove the staging
token can't touch production, then actually revoke your laptop's access rather than just meaning to. Write
four checklists, rehearse a rollback for real, and time it. Attack your own boundary on purpose and write a
signed attestation of what survived and what you're accepting with a stated reason. Then take the same three
questions — data flow, access chain, secret custody — and run them against a system you didn't build, because
that's the actual job this lab has been training you for the whole time.

Ten rungs, one paragraph of source material, two Workers, and by the end: not a belief that staging and
production are isolated, but a folder full of transcripts that prove it.
