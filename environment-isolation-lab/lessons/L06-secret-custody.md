# Secret Custody — Write-Only by Design

> A secret you can read back is a secret someone else can read back too. The design goal is a value that goes in and never comes out.

**Tier:** Intermediate
**Lesson handle:** `L06-secret-custody`

## TL;DR

Secrets in Cloudflare Workers are per-Worker, not per-account — and because `[env.production]` makes a physically separate Worker (Rung 2), secrets are effectively per-environment too. You set them out-of-band from your config file with `wrangler secret put <KEY>`, which prompts on stdin and refuses to take the value as a CLI argument, on purpose. There is no command that reads a secret's value back — `wrangler secret list` shows key names only, forever. That one constraint reshapes everything downstream: "verify the secret" means exercising it or re-putting it, never `cat`-ing it. Today's build: give staging and production genuinely different credentials to a small dependency you control, then hand production the staging credential and watch it get refused.

## Intuition

Think about the two other chains you've already traced in this lab. Rung 4 (data flow) was about whether a *read or write* could cross the boundary. Rung 5 (access control) was about whether a *person or pipeline* could cross the boundary. This rung is about a third, different kind of thing crossing: a *credential*. A credential is dangerous precisely because it's small, copyable, and outlives the person who typed it. If your staging Stripe key, staging DB password, or staging third-party API token is even byte-identical to production's, then the "isolation" you built in Rungs 2-5 is cosmetic — anyone (or anything) holding the staging value already holds the production value too.

So the standard for this rung isn't "secrets are stored somewhere safe." It's "the staging credential is a *different string* than the production credential, and the thing on the other end enforces that difference." You're not just hiding the secret. You're making sure two different secrets exist and that presenting the wrong one gets rejected by something outside your own Worker's control — because a check inside your own code is a check you could accidentally delete.

## What's actually happening

A few facts, exactly as documented, that determine how you'll work today:

- **Secrets are per-Worker, not per-account.** There's no such thing as "the account's `STRIPE_KEY`" — each deployed Worker script has its own secret store. Since `my-worker` and `my-worker-production` are two distinct Worker scripts (Rung 2), they necessarily have two distinct secret stores, even if you never think about it that way.
- **Secrets are set out-of-band from the config file.** They never live in `wrangler.jsonc`/`wrangler.toml`. That's what separates a secret from a `var`: a `var` is plaintext config — hostnames, feature flags, log levels — fine to commit to git and read in a PR diff. A secret is encrypted at rest and set through a side channel (CLI, dashboard, or API) precisely so it never shows up in a diff, a `git blame`, or a clone of the repo.
- **`wrangler secret put <KEY>` prompts on stdin.** It does not accept the value as a CLI argument. This is deliberate, not an oversight — a value passed as `wrangler secret put KEY=value` would sit in your shell history (`~/.bash_history`, PowerShell's `Get-History`) and in the process list any other user on the machine could read (`ps aux` catches CLI args). Prompting for stdin input avoids both.
- **Secrets are per-environment**, using `-e`/`--env <name>` on `secret put` / `secret delete`. There's also a newer `wrangler versions secret put` / `versions secret bulk` / `versions secret delete` family for managing secrets alongside gradual, version-based deployments (Rung 7 territory) — worth knowing exists, not needed yet.
- **`wrangler secret list`** (flag `--format json|pretty`) shows you key *names* only. It has never, in any version of Wrangler, shown you a value.
- **`wrangler secret bulk <FILE>`** loads up to 100 secrets from one JSON file or `.env` file in a single call — useful for seeding an environment's whole secret set at once. In the JSON form, setting a key's value to `null` deletes that key.
- **Values cannot be read back. Ever.** Not from the CLI, not from the dashboard, not from the API. This is the load-bearing constraint of the whole lesson, so sit with it: once you type a secret value into `wrangler secret put`, the only two things you can ever do with it going forward are (a) let your Worker code use it at runtime, or (b) overwrite it with a new value. You cannot retrieve it to check it, back it up, or copy it elsewhere. If you didn't save it somewhere else first (a password manager, the upstream service's dashboard), it's gone from your view the moment you hit enter.

That last fact changes your whole relationng to "verifying" a secret. You cannot prove a secret is right by looking at it — there is nothing to look at. You prove it's right by using it: hit an endpoint that only succeeds with the correct value, and see success. Rotation is the same shape: put the new value, deploy (or it applies immediately, depending on binding type — check current docs on whether secret changes need a redeploy to take effect for your setup), and confirm via behavior, not via re-reading the old one. Recovery from a lost secret is not "restore from backup" — it's "go generate a new credential at the upstream source" (rotate the API key at the provider, reset the DB password), because the old value was never retrievable in the first place. This is the operational reality: secret custody isn't safekeeping a string, it's managing a one-way door.

## Build it (do this now)

You need a "dependency you control" that can tell staging and production apart. The cheapest one: a second, tiny Worker that acts as a stand-in for "some external API" and checks a bearer token. You'll set a different token as a secret on each of your two Workers from Rung 2, and have the tiny dependency-Worker accept only its own designated token per caller.

**1. Scaffold the fake dependency.**

```bash
mkdir dep-checker && cd dep-checker
wrangler init --yes
```

Confirm your config format choice matches what you picked in Rung 1 (jsonc recommended). Give it a plain top-level name, e.g. `dep-checker`.

**2. Write the dependency's check logic.**

In `src/index.ts` (or wherever your scaffold put the entry), make it read a bearer token from the `Authorization` header and compare it against a secret it holds called `EXPECTED_TOKEN`:

```ts
export default {
  async fetch(request: Request, env: any): Promise<Response> {
    const auth = request.headers.get("Authorization") ?? "";
    const presented = auth.replace(/^Bearer\s+/i, "");
    if (presented === env.EXPECTED_TOKEN) {
      return new Response("accepted", { status: 200 });
    }
    return new Response("refused", { status: 401 });
  },
};
```

Deploy it once, plain, no environments needed — it's just your test fixture:

```bash
wrangler deploy
```

Now give it a secret to check against:

```bash
wrangler secret put EXPECTED_TOKEN
```

At the prompt, type a value that represents "the production credential" — something like `prod-cred-alpha-991` (a placeholder, not a real credential — this is a lab fixture). This is the *only* correct value `dep-checker` will accept.

**3. Set genuinely different secrets on your two lab Workers.**

Back in your Rung-2 Worker project, put a secret on the default (staging-ish) environment:

```bash
wrangler secret put DEP_TOKEN
```

Type a *different* value — e.g. `staging-cred-beta-002`. This is deliberately wrong on purpose; it should never work against `dep-checker`.

Now put the correct one on the production environment:

```bash
wrangler secret put DEP_TOKEN --env production
```

Type the value that matches `dep-checker`'s `EXPECTED_TOKEN` — `prod-cred-alpha-991`.

Confirm both environments now list the key (not the value):

```bash
wrangler secret list
wrangler secret list --env production
```

Expect: both show `DEP_TOKEN` as a key name. Neither shows a value. This is your first bit of evidence for the "write-only by design" claim — go look at the output and confirm there's genuinely nothing you could copy out of it.

**4. Wire your Worker to call the dependency using its own secret.**

Add a route or handler in your Rung-2 Worker that calls `dep-checker`'s URL, sending `env.DEP_TOKEN` as the bearer token, and returns whatever `dep-checker` said:

```ts
const resp = await fetch("https://dep-checker.<your-subdomain>.workers.dev/", {
  headers: { Authorization: `Bearer ${env.DEP_TOKEN}` },
});
return new Response(await resp.text(), { status: resp.status });
```

Deploy both environments:

```bash
wrangler deploy
wrangler deploy --env production
```

## Prove it

This is the actual rung: watch the wrong credential get refused, and watch the right one succeed — from a dependency your own Worker code has no ability to fool, because the check lives in a different deployed script.

**Confirm the honest path works.** Hit production's URL (the route you wired):

```bash
curl https://<your-worker>-production.<subdomain>.workers.dev/dep-check
```

Expect: `accepted` — production's `DEP_TOKEN` matches `dep-checker`'s `EXPECTED_TOKEN`.

**Confirm staging's own credential is honestly different — and fails on its own.** Hit staging's version of the same route:

```bash
curl https://<your-worker>.<subdomain>.workers.dev/dep-check
```

Expect: `refused` (401). Staging's `DEP_TOKEN` was never supposed to match — this proves the two environments really do hold different secrets, not the same value duplicated under two names.

**The actual test this rung is named for: present staging's credential to production, deliberately.** Don't do this by editing code — do it by hand, simulating what a compromised staging secret would let an attacker attempt:

```bash
curl -H "Authorization: Bearer staging-cred-beta-002" \
  https://dep-checker.<subdomain>.workers.dev/
```

Expect: `refused` (401). Write down the exact output. This is your transcript: the staging value, presented directly to the thing production talks to, gets nothing. The isolation isn't "the Worker code checks whose environment it's in" — it's that the upstream dependency itself has no notion of a value that would let staging's credential succeed. That's a boundary enforced by the *far side*, which is the only kind you should trust — a check in your own Worker's code is a check you (or a future refactor) could remove without noticing.

**Where you cannot prove something from outside, say so.** You cannot prove from outside that Cloudflare's secret store has no admin backdoor, nor that `wrangler secret list` couldn't theoretically be extended someday to reveal values — that's trusting the platform's stated design, not something you can empirically test from your terminal. The next-best evidence you *can* get is exactly what you just did: confirm the CLI surface as documented today has no read-back path, and confirm behaviorally that mismatched credentials are rejected end to end.

**Rotate one, to feel the one-way door.** Pick the production `DEP_TOKEN` and rotate it:

```bash
wrangler secret put DEP_TOKEN --env production
```

Type a brand new value — but don't update `dep-checker`'s `EXPECTED_TOKEN` yet. Redeploy production and hit it:

```bash
wrangler deploy --env production
curl https://<your-worker>-production.<subdomain>.workers.dev/dep-check
```

Expect: `refused` — you just broke production on purpose by rotating one side of a shared secret without the other. This is the real lesson in miniature: rotation is a *coordinated* re-put across both ends, not a single command. Fix it by re-putting `dep-checker`'s `EXPECTED_TOKEN` to match, or reverting production's `DEP_TOKEN` back — either way, notice that "fixing" it required *generating and setting a new value*, not "looking up what the old value was." You couldn't look it up. That's the constraint, felt directly.

```mermaid
sequenceDiagram
    participant S as Staging Worker<br/>DEP_TOKEN = staging-cred
    participant P as Production Worker<br/>DEP_TOKEN = prod-cred
    participant D as dep-checker<br/>EXPECTED_TOKEN = prod-cred

    P->>D: Authorization: Bearer prod-cred
    D-->>P: 200 accepted

    S->>D: Authorization: Bearer staging-cred
    D-->>S: 401 refused

    Note over S,D: Presenting staging's credential directly to D also fails
```
*Two different credentials, one dependency that only recognizes one of them — enforced on the far side, not in your own code.*

## Produce the artifact

Add an entry to your Rung 3 coupling inventory (or create it now if you skipped straight here — but you shouldn't have) for **"shared secret / credential"**:

```
Coupling: staging and production share the same upstream credential(s)
Exists here? NO — DEP_TOKEN differs per environment (staging vs production)
What cuts it: wrangler secret put --env production with a distinct value;
             wrangler secret put (no --env) for staging, a different distinct value
What proves it: transcript of staging's credential presented to dep-checker
             directly, refused with 401 (see Prove It, [date])
Status: cut
```

Also record, in your own notes or the lab README, a one-line rotation runbook for `DEP_TOKEN` specifically — something like:

```
Rotate DEP_TOKEN:
1. Generate new value at the credential's source (or, for this lab, pick a new placeholder string)
2. wrangler secret put DEP_TOKEN --env production   (paste new value at prompt)
3. Update the far-side check (dep-checker's EXPECTED_TOKEN) to match
4. wrangler deploy --env production
5. curl the health/check route; confirm success
6. Only after (5) succeeds, consider the old value retired — it was never retrievable anyway
```

This is the seed of a real checklist entry — you'll fold it into `../checklists.md` at Rung 8.

## Pitfalls

- **Assuming a `var` is "basically a secret if nobody looks."** `vars` are plaintext in the config file, which means they're in git, in every clone, in every PR diff, in every CI log that echoes the config. Anything that must differ in *sensitivity* — not just in per-environment value — belongs in `secret put`, never in `[vars]`.
- **Forgetting `--env` and thinking you set the production secret.** `wrangler secret put DEP_TOKEN` with no flag sets it on the default/top-level Worker — not on `-production`. If you skip `--env production`, you have set staging's secret twice and production's not at all. Always list both environments' secrets after any `put` to confirm which one actually changed.
- **Passing the value as a CLI argument to "save a step."** Some quick copy-paste instincts want `wrangler secret put KEY value`. That's not the documented interface — `secret put` prompts on stdin specifically so the value never touches shell history or the process list. If you ever see a workflow (yours or a tutorial's) passing secret values inline on a command line, that's a smell, not a shortcut.
- **Trying to "verify" a secret by finding a way to read it back.** There isn't one. If you find yourself hunting for a dashboard "reveal" button or an API field that returns the value, stop — the correct verification is behavioral (does the thing that checks this secret succeed), not inspective.
- **Treating rotation as a single-sided operation.** A credential has (at least) two sides — your Worker holding it, and whatever verifies it upstream. Re-putting only your side without updating the upstream check (or vice versa) breaks things in exactly the way you just demonstrated on purpose above.
- **Reusing one secret value across environments "just for now."** This is the single most common way "isolated" environments turn out not to be. If staging and production share a real upstream API key, then anyone with staging access — a wider circle than production access, almost always — already has production's blast radius.

## Common misconception

> "As long as the secret isn't in the git repo, it's properly isolated between environments."

Not being in git is necessary but not sufficient. The actual isolation question is whether staging and production hold *different values* pointing at *differently-scoped upstream permissions*. A single shared API key set via `wrangler secret put` on both environments is out of git and still a complete coupling — anyone who can reach staging's runtime (or its logs, or a debug endpoint that echoes it) can act with production's exact privileges.

> "Since I can't read the secret back, I don't need to worry about who has deploy access — Cloudflare handles the safety for me."

The secret's un-readability protects it from casual leakage through the CLI/API/dashboard. It does nothing about someone with legitimate deploy access to production intentionally or accidentally *using* the secret — e.g., an over-broad log line that includes it, or a debug route that echoes an env var. Custody of the secret and control of who can deploy code that touches the secret are two different chains (this rung and Rung 5, respectively) — both need attention.

## Check yourself

<details><summary>Why does `wrangler secret put` refuse to accept the value as a CLI argument, and what specifically does prompting on stdin protect against that a CLI argument doesn't?</summary>

CLI arguments land in shell history files and are visible to other processes/users on the same machine via the process list (`ps`). Prompting on stdin means the value is typed interactively and never persisted or exposed in either place.
</details>

<details><summary>You just rotated production's DEP_TOKEN without updating dep-checker, and production started failing. Why couldn't you just "look up the old value" to revert?</summary>

Secret values are never readable back through any Wrangler command, the dashboard, or the API — `wrangler secret list` shows key names only. The old value, once overwritten, is gone from view entirely; recovery means generating/setting a new agreed value on both sides, not retrieving the previous one.
</details>

<details><summary>Why does a `var` belong in the config file while a secret must be set out-of-band, even though both are "per-environment configuration" in some sense?</summary>

`vars` are plaintext and fine to commit — hostnames, flags, log levels carry no sensitivity if exposed in a git diff. Secrets are encrypted and set through a side channel specifically so their values never appear in the repo, a diff, or a clone — sensitivity is the dividing line, not "how the value varies by environment."
</details>

<details><summary>What specifically did the curl-with-staging's-credential-against-dep-checker test prove that a code review of your Worker's own environment-checking logic could not?</summary>

It proved the boundary is enforced by the upstream dependency itself, independent of anything in your Worker's code — a check inside your own Worker could be deleted, refactored away, or bypassed by a bug, but `dep-checker` rejecting the wrong bearer token is a property of the far side, which you don't control and can't accidentally weaken from your side.
</details>

<details><summary>Your teammate suggests: "let's just add an `if (env === 'staging') return devToken` branch in the Worker code instead of using wrangler secret put per environment." What's wrong with that, structurally?</summary>

That keeps both values inside the same deployed artifact/config, likely as a plaintext `var` or hardcoded literal, which puts a sensitive value in git and in every environment's bundle simultaneously (the "if" branch ships to both, whichever isn't taken is still present in the code). It also collapses the per-Worker secret store's benefit — Cloudflare-managed, encrypted, out-of-band — into a value the developer can read back at will, defeating the write-only property.
</details>

<details><summary>If you needed to seed ten secrets at once for a new environment, which command would you reach for, and what's the one dangerous detail in its JSON input format?</summary>

`wrangler secret bulk <FILE>`, loading up to 100 secrets from a JSON or `.env` file in one call. The dangerous detail: in the JSON form, setting a key's value to `null` **deletes** that key — an accidental `null` in a bulk file silently removes a secret rather than setting it to something.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: secret, var, binding, environment, stdin, bearer token, rotation, blast radius.

## Going deeper

- [../../secrets-management/_index.md](../../secrets-management/_index.md) — the conceptual guide to secret custody as a discipline: rotation policy, vaulting, secret sprawl, break-glass access. This lesson gave you the Cloudflare-specific mechanics; that guide gives you the general theory this mechanic is an instance of.
- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — who gets to reach a secret-holding environment in the first place, which is the human-access half of the chain this rung's credential-custody half completes.
- [L05-trace-the-access-chain.md](./L05-trace-the-access-chain.md) — the sibling chain: how a person or pipeline reaches production at all. Read this rung's credential proof alongside that one's token-scoping proof; together they're the "who can change it" and "what can it authenticate as" halves of the same story.
- [L07-the-deploy-pipeline.md](./L07-the-deploy-pipeline.md) — where secrets meet CI: environment-scoped deploy tokens, and the `wrangler versions secret put/bulk` family for managing secrets alongside gradual, version-based rollouts.
- [../../authorization/_index.md](../../authorization/_index.md) — the general theory of "who is allowed to do what," useful background for reasoning about what a leaked credential would actually let someone do.
