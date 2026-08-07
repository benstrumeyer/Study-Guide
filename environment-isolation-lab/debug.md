# Debugging the Lab (and Real Deployments Like It)

This is the playbook for when the two-Worker setup misbehaves — during the lab itself, or later when you
apply the same pattern to a real system. It assumes you've built through at least [L04](./lessons/L04-trace-the-data-flow.md)
(separate storage) and [L06](./lessons/L06-secret-custody.md) (separate secrets); most of the failure modes below are
exactly the couplings from [L03's inventory](./lessons/L03-what-isolation-means.md) reasserting themselves.

For the conceptual background on why environments exist at all, see [`../environments/_index.md`](../environments/_index.md).
For general incident process once a real production system is actually broken, see
[`../incident-response/_index.md`](../incident-response/_index.md). This file is narrower: it's about diagnosing
*isolation* failures specifically — cases where something crossed a boundary that should have held.

## Failure taxonomy

Each entry: what it looks like, and the signature that tells you it's *this* failure and not another one.

**Deployed to the wrong environment.**
Signature: `wrangler deploy` (no `--env` flag, or the wrong one) succeeds, and the change shows up somewhere
you didn't intend — usually production got a staging change, or staging didn't get the change you thought you
just shipped. The tell is in the deploy output itself: Wrangler prints the Worker name it deployed to
(`<name>` or `<name>-<environment>`). If you didn't read that line, you don't actually know where your code went.

**Config inheritance surprised you — staging picked up a production binding.**
Signature: a top-level `[[kv_namespaces]]` or `[vars]` block was meant as "the default," but because bindings
and vars are non-inheritable per environment (per [L04](./lessons/L04-trace-the-data-flow.md)), an `[env.staging]`
block that forgot to redeclare its own binding either points at nothing, or — if someone copy-pasted the
top-level ids into what they thought was a safe default — points at the *same* namespace/database id as another
environment. The second case is the dangerous one: it looks like isolation was set up (there's an `[env.x]`
block) but the underlying resource id is shared. Check every `id`/`database_id`/`bucket_name` value across
environments for literal duplicates — that's the whole check.

**A secret is missing at runtime.**
Signature: the Worker throws or silently no-ops on the code path that reads `env.SOME_SECRET`, but `wrangler dev`
worked fine locally (local dev often reads from `.dev.vars`, which is not the same thing as a secret set via
`wrangler secret put -e <env>`). Confirm with `wrangler secret list -e <env>` — if the key isn't in that list for
the environment you actually deployed to, it was never set there. Remember secrets are per-Worker, and each
`[env.name]` is a distinct Worker, so a secret set on the top-level Worker does not exist on `-staging` or
`-production` unless you set it there too.

**Custom domain / route not resolving.**
Signature: `wrangler deploy` succeeds, `*.workers.dev` works, but the custom domain 404s, serves stale content,
or serves a *different* environment's Worker than the one you just deployed. Cloudflare's Custom Domain and
Routes mechanisms are unverified in some particulars for this guide (see the note in
[`./concepts.md`](./concepts.md) and [`../dns/_index.md`](../dns/_index.md) on paid-plan / nameorigin
requirements) — don't guess at causes here, check the dashboard's Domains & Routes screen directly to see which
Worker script a given hostname is actually bound to before assuming it's a code problem.

**A binding pointing at the wrong resource.**
Signature: the Worker runs without error, but the data it reads or writes doesn't match what you expect —
staging writes appear to "vanish," or production reads return data you only ever wrote from staging. This is
the [L04](./lessons/L04-trace-the-data-flow.md) crossing, live. Don't debug the application code first; print
(or `wrangler tail`) the binding's resolved id at runtime and compare it against the id you believe that
environment owns.

**A token with too-narrow or too-broad scope.**
Signature too-narrow: a deploy fails with a permission/authorization error from the Cloudflare API, usually on
the exact edit step the token lacks (Workers Scripts, KV, D1, or R2 — see [L05](./lessons/L05-trace-the-access-chain.md)).
Signature too-broad: nothing fails — which is itself the finding. A CI job for staging that *can* touch production
resources is a silent failure mode; the only way to catch it is the deliberate refusal test from L05/L07, not
waiting for it to misbehave on its own.

**CI deploying with the wrong credentials.**
Signature: a deploy pipeline step succeeds when it should have been refused, or a production step runs using a
token that was meant to be scoped to staging only. Check which secret/token variable the CI step actually
referenced — a copy-pasted pipeline job is the most common cause, per [L07](./lessons/L07-the-deploy-pipeline.md).

**Logs going to the wrong sink.**
Signature: `wrangler tail <worker-name>` shows nothing, or shows the *other* environment's traffic. Since tail
attaches to one specific deployed script by name, this is almost always a name mismatch — you tailed
`my-worker` when the traffic you care about is hitting `my-worker-production`. Persisted/Logpush configuration
specifics are unverified for this guide (see [`./concepts.md`](./concepts.md)); if you're chasing a persisted-log
routing issue rather than a live-tail one, check current docs rather than assuming a command.

**A rollback that did not actually roll back.**
Signature: `wrangler rollback` reports success and traffic shows the old version-id, but the *behavior* users
see hasn't changed. The near-universal cause: rollback flips code/version, but does **not** revert config —
vars, secrets, and bindings live outside the version that gets rolled back. If the incident was caused by a
config change (a bad var, a repointed binding) rather than a code change, rolling back the version does nothing
for you; you have to revert the config change directly. See [L08](./lessons/L08-checklists-and-rollback.md) and
"The hard ones" below.

## Triage sequence

First ten minutes, in order:

1. **"Which environment am I actually looking at?"** — Before anything else. Check the URL in the browser bar,
   the Worker name in the dashboard, or the `--env` flag on the command you're about to run. A shocking fraction
   of "isolation broke" reports are "I was looking at staging and thought it was production" (or vice versa).
2. **Confirm the deployed Worker name**, not just the top-level project name. `wrangler deployments list` (or the
   dashboard) tells you what's actually serving traffic right now, for the specific environment.
3. **Check `wrangler secret list -e <env>`** for the environment in question — is the key you expect actually
   present there, distinct from other environments?
4. **Diff the config blocks** for the two environments side by side — every `id`, `database_id`, `bucket_name`,
   `route`. Look specifically for accidental duplicates, not just missing values.
5. **Tail the specific environment's logs** (`wrangler tail <exact-worker-name>`) and reproduce the problem
   live rather than guessing from stale logs.
6. **Ask what changed most recently** — a deploy, a secret rotation, a token rotation, a DNS/route edit. Isolation
   breaks are almost always caused by *some* recent change; find it before theorizing about mechanisms.

## The wrong-environment class

This is the most dangerous failure category, because it doesn't look like a bug — it looks like a successful
operation that happened to land in the wrong place. Two structural causes:

- **Config inheritance surprising you.** Anything not explicitly called out as non-inheritable (routes,
  `workers_dev`, most general settings) *does* flow from top-level into `[env.name]` blocks. Bindings, vars,
  and secrets do **not** — they must be redeclared per environment. Writers of new environment blocks
  routinely assume the opposite in one direction or the other. The fix isn't vigilance, it's a habit: every
  time you add or touch an `[env.name]` block, open the *other* environment's block side by side and confirm
  every binding/var/secret line has its own distinct value.
- **A default target that isn't the one you meant.** `wrangler deploy` with no `--env` flag deploys the
  top-level Worker, not "whichever environment I was last thinking about." If `CLOUDFLARE_ENV` is set in your
  shell from an earlier session, a bare `wrangler deploy` uses it silently. Habit that prevents this: alias or
  script your deploy commands so the environment is always explicit and always echoed back to you before the
  deploy runs — never rely on remembering what the ambient default currently is.

Naming discipline helps directly here: because Cloudflare deploys `<top-level-name>-<environment-name>` as a
physically distinct Worker, the deployed name itself is a legible artifact. Get in the habit of reading it back
on every deploy and every dashboard visit, out loud if you have to — "this is `my-worker-production`" — rather
than trusting that you remember which tab or terminal you're in.

## Proving the boundary held

After any scare — a near-miss deploy, a config edit that looked wrong, an alert that turned out to be nothing —
don't just sigh with relief. Re-run the actual proof, the same way you did in
[L04](./lessons/L04-trace-the-data-flow.md) and [L09](./lessons/L09-prove-it.md):

1. Write a fresh, distinctively-named value into staging's KV/D1. Read it from production. Confirm the miss.
2. Confirm the reverse direction too — write from production, read from staging.
3. Re-check `wrangler secret list -e <env>` for both environments and confirm the key sets are what you expect
   (you still can't read values back — that's by design — so this is a presence/absence check, not a diff).
4. Re-tail each environment's logs separately and confirm the streams stayed separate through whatever just
   happened.
5. Write down what you checked and what you found, even if the answer is "nothing crossed." A boundary you
   re-verified and wrote down is worth more than a boundary you assume is still fine because nothing exploded.

This is the same discipline as the [L09 attestation](./lessons/L09-prove-it.md) — the point of this guide isn't
a one-time proof, it's a proof you can re-run cheaply whenever you have reason to doubt yourself.

## The hard ones

Three failure modes that don't fit the taxonomy above because they aren't code or config bugs — they're gaps
in what "isolation" was ever scoped to cover:

**A shared account-level resource nobody counted as coupling.**
Per [L03](./lessons/L03-what-isolation-means.md), billing/usage counters, the account's API-token surface, and
account-wide settings are *not* isolated by `[env.name]` blocks — they were never going to be, no matter how
carefully you scoped bindings and secrets. If staging traffic burns through a shared account-level quota and
production starts getting throttled or degraded as a result, that is not a bug in your isolation work — it's
the accepted-with-reason line from the L03 inventory showing up in practice. The only real fix is separate
accounts (see [L10](./lessons/L10-scaling-the-pattern.md)); anything short of that is mitigation, not isolation.

**A cached DNS answer making a change look broken.**
You repointed a route or fixed a binding, curl still shows the old behavior. Before concluding the fix didn't
work, rule out DNS/edge caching — try a cache-busting request, a different resolver, or simply wait out a TTL.
See [`../dns/_index.md`](../dns/_index.md) and [`../networking/_index.md`](../networking/_index.md) for the
general mechanics; this guide won't restate them.

**A rollback that restored code but not config.**
Covered above in the taxonomy, but worth naming again here because it's structural, not incidental:
`wrangler rollback` operates on a version, and versions are code plus the bindings/vars baked in at that
version's deploy time in some cases — but secrets set via `wrangler secret put` are mutated independently and
are not part of any version's snapshot. If an incident's root cause was a secret rotation or a live binding
edit, no code rollback fixes it. Know, before you need it, whether your incident is a *code* problem or a
*config* problem — the checklist in [`./checklists.md`](./checklists.md) should make you write down which one
you believe it is before you reach for a rollback command.

## False trails

Things that look like the cause but usually aren't:

- **"It must be a caching problem"** — reached for reflexively when a change doesn't show up, when the actual
  cause is usually a wrong `--env` flag or a binding that was never redeclared for that environment. Check the
  deployed Worker name and its bindings before blaming the edge cache.
- **"The token must be broken"** — a deploy failure that's actually a scope failure (see L05) is often
  mistaken for an auth/expiry problem. Read the actual permission-denied error; it names the missing scope.
- **"Rolling back will fix it"** — reflexive, but only true if the problem is in the code version, not the
  config. See "The hard ones" above.
- **"It worked in `wrangler dev`, so the code is fine"** — local dev's variable/secret sourcing (e.g.
  `.dev.vars`) is not the same mechanism as a deployed environment's secrets. A pass in `dev` does not prove
  the deployed environment has the same secret present.

## When to stop and roll back

Roll back (or otherwise revert) rather than continuing to debug forward when:

- The suspected cause is a code change, not a config/secret change (rollback fixes the former, not the latter —
  see above), **and**
- You have a known-good version-id already identified — per the pre-deploy checklist in
  [`./checklists.md`](./checklists.md), you should already know this before you deployed, not be discovering
  it now, **and**
- The blast radius of staying broken while you keep investigating is worse than the blast radius of reverting.

If the suspected cause is instead a crossed boundary — data, access, or secret — do not just roll back and move
on. Re-run the proof sequence above first, and treat the crossing itself as the incident: the whole point of
this lab's standard ("no mechanism," not "we're careful") is that a crossing that happened once, even briefly,
means a mechanism existed and needs to be found and removed — not just patched over by reverting the symptom.
For a real production incident with user impact, hand off to
[`../incident-response/_index.md`](../incident-response/_index.md) for the broader process this file doesn't
cover.

## See also

- [`./concepts.md`](./concepts.md) — the facts and gotchas this file assumes (config inheritance, secret
  custody, versions/rollback semantics)
- [`./checklists.md`](./checklists.md) — the pre-deploy/deploy/post-deploy/rollback checklists referenced above
- [`./lessons/L04-trace-the-data-flow.md`](./lessons/L04-trace-the-data-flow.md) — the original data-flow proof
- [`./lessons/L05-trace-the-access-chain.md`](./lessons/L05-trace-the-access-chain.md) — token scoping and the
  refusal test
- [`./lessons/L06-secret-custody.md`](./lessons/L06-secret-custody.md) — why secrets can't be read back, only
  re-verified by exercise
- [`./lessons/L08-checklists-and-rollback.md`](./lessons/L08-checklists-and-rollback.md) — rollback vs. gradual
  traffic split, and rehearsing rollback in calm conditions
- [`./lessons/L09-prove-it.md`](./lessons/L09-prove-it.md) — the adversarial pass and the isolation attestation
- [`../incident-response/_index.md`](../incident-response/_index.md) — general incident process
- [`../zero-downtime-operations/_index.md`](../zero-downtime-operations/_index.md) — rollback and traffic-shift
  mechanics in the broader deploy-safety context
- [`../dns/_index.md`](../dns/_index.md) — DNS/route mechanics behind the custom-domain failure mode
- [`../production-access-discipline/_index.md`](../production-access-discipline/_index.md) — the human-access
  side of the access-control chain
