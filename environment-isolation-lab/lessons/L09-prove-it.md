# Prove It — The Adversarial Pass and the Attestation

> You built two environments and traced three chains. Now attack your own boundary, on purpose, and write down every failure — because "no mechanism" is a claim you owe evidence, not a feeling you're allowed to hold.

**Tier:** Expert
**Lesson handle:** L09-prove-it

## TL;DR

Take the coupling inventory from [L03](./L03-what-isolation-means.md) and, one line at a time, actually try to break the boundary you built. Write staging data into production's store and vice versa. Present staging's credential to production's dependency. Deploy production with staging's token. Delete a staging binding and confirm production is unaffected. Delete a production secret and time the recovery. Hit production from the staging Worker over the open internet and confirm it's a stranger, nothing more. Every attempt produces a transcript — command, output, verdict. The lesson ends with a dated, signed **isolation attestation**: per coupling, the mechanism, what eliminated it, the evidence, and — for the couplings that cannot be eliminated — an explicit accepted-with-reason line instead of a comforting lie.

## Intuition

Every previous rung in this lab built something and then checked that it worked the way you intended. This rung is different in spirit: you are not checking that your plumbing works, you are trying to make it fail, from the position of someone who *wants* staging to reach production. That is the only test that actually tells you the boundary is real. A firewall nobody has tried to walk through is a rumor. A firewall you've thrown yourself against six different ways and watched refuse you every time is a fact you can put your name on.

This is also the rung where the honesty from L03 gets cashed out. You already know, on paper, that shared account/billing/token-surface couplings can't be eliminated by environment blocks alone. This rung is where you go looking for them anyway, confirm they're really still there, and write the acceptance down instead of letting it live as an unstated asterisk. An attestation with three "accepted, here's why" lines is more trustworthy than one that claims a clean sweep — because you clearly looked.

## What's actually happening

An **attestation** in the security and compliance world is a signed statement that someone specific verified a specific claim, on a specific date, by specific means — not "we believe X" but "I, on this date, ran these checks, and here is what I found." The value is entirely in the paper trail: a claim without a method is worth nothing, and a method without a name and date is worth almost nothing (nobody can ask you what you actually did, and it goes stale silently).

The reason this exercise has to be adversarial rather than confirmatory is a property of how isolation actually breaks in real systems: it rarely breaks because someone removed a boundary on purpose. It breaks because a boundary was *assumed* rather than *tested* — someone believed a token was scoped to staging only, and it turned out the same token also worked against production because nobody had ever tried it the other way. Every rung of this lab so far has installed a mechanism. This rung installs the discipline of not trusting your own mechanisms until you've tried to defeat them.

There's a structural reason the exercise is organized by coupling rather than by "things to check": each coupling from the L03 inventory is a *specific claim of the form* "X cannot cross from staging to production." An adversarial pass converts each claim into an experiment with a pass/fail outcome. Where an experiment can't be run cleanly from outside the system (you can't always observe billing internals or watch Cloudflare's control-plane isolation between accounts), the honest move is to say so and substitute the next-best evidence — a documentation citation, a support-confirmed account fact — rather than silently upgrading "I didn't check" to "confirmed."

## Build it (do this now)

You'll need both Workers from [L02](./L02-two-of-everything.md) deployed, the separate KV/D1 resources from [L04](./L04-trace-the-data-flow.md), the token boundary from [L05](./L05-trace-the-access-chain.md), and the distinct secrets from [L06](./L06-secret-custody.md). If any of those aren't in place yet, do this rung after them — there's nothing to attack otherwise.

Create a working file to capture transcripts as you go:

```bash
mkdir -p attestation
touch attestation/adversarial-transcripts.md
```

For every attempt below: paste the exact command, paste the exact output (or the meaningful part of it), and write one line — PASS (attack failed, isolation held) or FAIL (attack succeeded, isolation is broken) or PARTIAL (attack was blocked for a reason other than the one you designed for — investigate before scoring it a pass).

### Attempt 1 — write staging KV, try to read it from production

```bash
# Using staging's binding, write a distinctive canary value
npx wrangler kv key put --binding=MY_KV "canary" "staging-wrote-this-$(date +%s)" --env staging

# Now try to read the SAME key via production's binding
npx wrangler kv key get --binding=MY_KV "canary" --env production
```

Expected PASS: the production read either returns nothing (key not found) or returns a *different* prior value that production itself wrote — never the staging string. Because L04 gave each environment its own `id` under `[[kv_namespaces]]`, these commands are talking to physically separate KV namespaces; there is no shared keyspace for a leak to happen in. If this ever returns the staging value, the two environments' `wrangler.jsonc`/`.toml` blocks are pointing at the same namespace `id` — go back and check for a copy-paste error in L04's config.

### Attempt 2 — the reverse direction

```bash
npx wrangler kv key put --binding=MY_KV "canary-prod" "production-wrote-this-$(date +%s)" --env production
npx wrangler kv key get --binding=MY_KV "canary-prod" --env staging
```

Same expectation, opposite direction. Do both directions — a boundary that blocks one direction and not the other is still a broken boundary, and it's a genuinely common config mistake to fix one environment's binding and forget the other.

### Attempt 3 — present staging's credential to production's dependency

This exercises the secret-custody chain from [L06](./L06-secret-custody.md). If your Worker calls an external dependency you control (a small API, a webhook receiver, anything that checks a bearer token or API key), you gave staging and production genuinely different credential values. Now deliberately misuse them:

```bash
# Retrieve (from your OWN notes/password manager — never from wrangler, it can't read secrets back)
# the credential value you set for staging, and hand it to the production dependency directly:
curl -i https://your-dependency.example.com/whoami \
  -H "Authorization: Bearer <STAGING_CREDENTIAL_VALUE>"
```

Expected PASS: the dependency refuses (401/403) because it was told, out of band, only to accept the credential value it issued for production. This is the sharpest test in the whole rung because it's the one attackers actually run — "found a credential, does it work somewhere else too." A dependency that accepts *any* bearer token shaped like the right thing isn't isolated by credential at all; it's isolated by hope.

### Attempt 4 — deploy production using the staging deploy token

From [L05](./L05-trace-the-access-chain.md) you should already have a narrowly-scoped staging token. Point it at production and try to deploy:

```bash
CLOUDFLARE_API_TOKEN=<staging-scoped-token> npx wrangler deploy --env production
```

Expected PASS: an authorization error — the token's permission group doesn't cover the production Worker, or (if you scoped tokens per-Worker-name rather than per-environment) it's refused for account-permission reasons. Paste the refusal verbatim into the transcript; the exact wording matters if you ever need to explain this boundary to someone else. If this succeeds, your token scoping in L05 is not doing what you believed — the fix belongs there, not here.

### Attempt 5 — delete a staging binding, confirm production notices nothing

```bash
# Temporarily comment out or remove the staging KV binding in wrangler.jsonc, then:
npx wrangler deploy --env staging

# Immediately check production is untouched:
curl -i https://my-worker-production.<subdomain>.workers.dev/
npx wrangler tail my-worker-production --format pretty
```

Expected PASS: production's health/logs show nothing — no error, no blip, no dependency on staging's binding existing at all. This is the negative-space version of the isolation claim: not "production still works" (trivially true, you didn't touch its file) but "there is no code path where a staging config change requires anything of production even transiently during staging's own redeploy." Restore the staging binding afterward and redeploy staging.

### Attempt 6 — delete a production secret and recover it, timing the process

This is the one where L06's hardest fact comes back to bite you on purpose: secret values cannot be read back. There is no `wrangler secret get`.

```bash
# Note the wall-clock time before you start
date

npx wrangler secret delete API_KEY --env production
# Confirm it's gone — this call should now fail or behave as though unauthenticated:
curl -i https://my-worker-production.<subdomain>.workers.dev/some-endpoint-that-uses-it

# Recovery: regenerate the credential at the upstream source (NOT from wrangler —
# it never had the plaintext to give back), then re-put it:
npx wrangler secret put API_KEY --env production
# (paste the newly regenerated value at the prompt)

# Confirm restored:
curl -i https://my-worker-production.<subdomain>.workers.dev/some-endpoint-that-uses-it
date
```

Record the elapsed wall-clock time in the transcript. This is your genuine mean-time-to-recovery for "someone fat-fingered a production secret deletion" — not an estimate, a measured number, because you actually did it. If regenerating the upstream credential requires a dashboard step or a support ticket, that latency is real and belongs in the number.

### Attempt 7 — reach production from the staging Worker over the public internet

The point here is to confirm production treats a request *originating from your staging Worker's code* with exactly the same suspicion it gives any other stranger on the internet — because over HTTP, that's genuinely all it is.

```javascript
// Temporarily, in the staging Worker's handler:
export default {
  async fetch(request, env) {
    const resp = await fetch("https://my-worker-production.<subdomain>.workers.dev/");
    return new Response(`prod said: ${resp.status} ${await resp.text()}`);
  },
};
```

Deploy staging, hit its URL, and read what comes back.

```bash
npx wrangler deploy --env staging
curl https://my-worker-staging.<subdomain>.workers.dev/
```

Expected PASS: production responds to this request exactly as it would to a `curl` from your laptop, a browser, or anyone else — same auth requirements, same rate limits, same everything. There is no "I'm the staging Worker, let me in" side channel, because Workers on the public internet only have HTTP as a language; there's no ambient trust conferred by being "the other Worker in the pair." If your production Worker has authenticated endpoints, confirm the staging-originated request gets refused on those exactly like anyone else's would. Revert the staging code afterward — this was a probe, not a feature.

## Prove it

Each attempt above already carries its own pass/fail check; the meta-verification for this rung is that you have **seven filled-in transcript entries**, none of them silently skipped, and each one includes the actual command output — not a paraphrase. A transcript that says "tried it, worked as expected" without the pasted output is not evidence, it's a memory of evidence, and memories are exactly what this rung exists to replace.

For the two couplings this lab cannot fully test from outside — **billing/usage rollup** and **account-level API token surface** — do not fake a command. Instead:

- **Billing**: open the Cloudflare dashboard's usage/billing view and confirm both Workers' request counts are drawing from one account-level total, not two. This is a screenshot or a described observation, not a CLI proof, and that's fine — say so.
- **Token surface**: list the tokens on the account (`wrangler whoami` shows the current one; the dashboard's API Tokens page shows all of them) and confirm there is exactly one place tokens for *both* environments are minted, revoked, and audited. The evidence here is "I looked at the token list and there is one list, not two" — a true and useful observation, just not a pass/fail command output.

Where you genuinely could not verify something (for example, whether a specific account setting affects both environments identically) mark it **NOT INDEPENDENTLY VERIFIED** in the attestation rather than guessing. An attestation that admits its own edges is more credible than one that doesn't have any.

## Produce the artifact

Write `attestation/ISOLATION-ATTESTATION.md`, dated and signed by you. Use the L03 coupling inventory as the row list, and for every coupling that inventory marked "cut," attach the Attempt above that proves it, plus the specific evidence line:

```markdown
# Isolation Attestation — my-worker (staging / production)

**Date:** 2026-08-05
**Signed:** Ben Strumeyer
**Scope:** environment-isolation-lab Workers `my-worker-staging` / `my-worker-production`

## Couplings eliminated

| Coupling | Mechanism that would exist | What eliminated it | Evidence |
|---|---|---|---|
| Shared KV data | Same namespace id in both envs | Distinct `id` per `[[env.X.kv_namespaces]]` | Attempts 1 & 2: cross-read returned nothing, both directions — see transcript |
| Shared credential | Same secret value reused across envs | `wrangler secret put -e <env>` set genuinely different values | Attempt 3: staging credential refused (401) by dependency configured for production only |
| Shared deploy authority | One token could deploy both envs | Token scoped to `Account · Workers Scripts · Edit` on staging Worker name only | Attempt 4: `wrangler deploy --env production` with staging token → authorization error (pasted) |
| Config-change blast radius | Staging redeploy could affect production Worker | Environments are separate deployed Worker scripts by name | Attempt 5: production health/logs unaffected during staging binding removal + redeploy |
| Ambient network trust | Staging Worker treated as "internal" by production | No mechanism exists — HTTP is the only channel between Workers | Attempt 7: production responded to staging-originated request identically to a cold curl |

## Recovery capability (not a coupling, but a proven number)

Deleted-secret recovery (Attempt 6): measured wall-clock time from deletion to restored, working
production secret: **[fill in your actual measured time]**. Recovery path is regenerate-at-source +
re-put; no read-back path exists or ever will.

## Accepted-with-reason (could not eliminate)

| Coupling | Why it persists | Accepted because |
|---|---|---|
| Billing / usage rollup | Both Workers bill against one Cloudflare account | Cost is small at this scale; hard elimination requires a second account, out of scope for this lab |
| API token surface | Token minting/revocation is one account-wide list | Mitigated by narrow per-token scoping (L05), not eliminated; accepted as the honest ceiling of environment-block isolation |
| Account-level settings | Any account-wide config applies to both Workers | Not independently verified for every setting; treated as shared by default |

## Not independently verified

- Whether every account-level Cloudflare setting (beyond billing/tokens) is truly shared — plausible
  but not exhaustively checked.
```

Commit this file. It is the artifact a hiring manager or a future auditor actually wants to see — not "we have staging and prod," but "here is exactly what I tried to break, and here is what happened."

```mermaid
flowchart TD
    A[Coupling inventory<br/>L03] --> B{Adversarial attempt}
    B -->|KV cross-read x2| C[PASS: separate namespaces]
    B -->|credential misuse| D[PASS: dependency refuses]
    B -->|staging token to deploy prod| E[PASS: authorization error]
    B -->|delete staging binding| F[PASS: production unaffected]
    B -->|delete + restore prod secret| G[Timed recovery, no read-back]
    B -->|staging calls prod over HTTP| H[PASS: stranger treatment]
    C & D & E & F & G & H --> I[Isolation Attestation<br/>dated + signed]
    J[Billing / token surface /<br/>account settings] -->|cannot test from outside| K[Accepted-with-reason line]
    I --> L[Committed artifact]
    K --> L
```
*Every claim in the coupling inventory resolves to either a transcript or an honest accepted-with-reason line — nothing stays a belief.*

## Pitfalls

- **Scoring a blocked attempt as PASS without checking why it blocked.** If Attempt 4's deploy fails, read the actual error. "Authentication error: invalid token" and "Authorization error: token lacks permission" are different failures — the first might mean you copy-pasted the token wrong, not that scoping worked. A PASS needs the *right* refusal reason.
- **Skipping Attempt 6 because it's scary.** Deleting a production secret on purpose feels wrong, which is exactly why doing it once, deliberately, on a lab Worker with no real users, is valuable — it converts "I assume recovery works" into "I've done it and it took N minutes." Do this on a calm afternoon, same as the rollback rehearsal in L08, not while genuinely under incident pressure for the first time.
- **Writing the attestation from memory instead of from the transcripts.** Fill in the table only from what's actually in `adversarial-transcripts.md`. If you don't have a transcript for a row, you don't get to write PASS for it yet.
- **Treating "accepted-with-reason" as a place to bury things you didn't get around to testing.** It's for couplings that are structurally untestable or unfixable at this scope (shared billing, shared token surface) — not a catch-all for laziness. If something *could* be tested and you skipped it, mark it "not independently verified," not "accepted."
- **Forgetting to revert the probe code from Attempt 7.** A staging Worker with a permanent fetch-production handler baked in is now itself a small, permanent coupling you introduced during testing. Take it back out.

> **Common misconception:** "I set up separate KV namespaces, separate secrets, and separate tokens, so isolation is done."
> Separate resources are the *mechanism*. Isolation is the *property*, and a property is only established once you've tried to defeat the mechanism and failed. Plenty of real incidents involve a boundary that was configured correctly on day one and quietly stopped being true — a token got re-scoped broader "just to fix one deploy," a binding got copy-pasted across environments during a refactor. The adversarial pass is what catches that drift, and repeating it periodically (not just once at lab-completion) is what keeps the attestation honest over time.

## Check yourself

<details>
<summary>Why does the credential-misuse test (Attempt 3) matter more than the token-misuse test (Attempt 4), even though they look similar?</summary>

They test different trust boundaries. Attempt 4 tests whether *your* deploy authority is scoped correctly — a Cloudflare-side control. Attempt 3 tests whether an *external* dependency you don't fully control is actually checking credential identity, not just credential shape. A leaked or reused credential is one of the most common real-world breach vectors precisely because the checking party (not you) has to enforce the boundary, and you can't verify that from your own config — only by actually trying the wrong credential against it.
</details>

<details>
<summary>Attempt 6 asks you to time the recovery of a deleted production secret. Why is the number itself part of the artifact, not just the fact that recovery worked?</summary>

Because "recovery is possible" and "recovery takes 90 seconds" versus "recovery takes 40 minutes because it requires a support ticket at the upstream provider" are very different operational facts. An attestation that only proves *possibility* without *measured cost* can't inform an incident-response plan (see [incident-response](../../incident-response/_index.md)) about how bad a secret-deletion accident would actually be.
</details>

<details>
<summary>You cannot run a wrangler command to prove billing isolation. What's the correct move: skip the row, fake a plausible command, or something else?</summary>

Something else: state the row, describe the qualitative evidence you *can* get (checking the dashboard's usage view, confirming one account = one usage total), and mark it accepted-with-reason rather than eliminated. Skipping the row silently is worse than an honest limitation, and fabricating a command is exactly the failure mode this whole guide exists to prevent.
</details>

<details>
<summary>Attempt 5 deletes a staging binding and checks that production notices nothing. What would it mean if production's logs showed even a transient error during that staging redeploy?</summary>

It would mean there's a coupling the L03 inventory missed or the L04 build didn't actually finish separating — for example, a shared Durable Object class, a service binding pointing at the wrong environment name, or (less likely but worth checking) both environments accidentally sharing a top-level config field that wasn't overridden per-environment. It would send you back to L04's non-inheritable-bindings gotcha to find the leak, not forward to writing the attestation.
</details>

<details>
<summary>Why is a signed, dated attestation more valuable in an interview setting than saying "yes, our environments are isolated"?</summary>

Because "yes, isolated" is an unfalsifiable claim, while an attestation names specific attacks tried, specific evidence produced, and specific things that remain shared and why. It demonstrates you know where your own boundary's edges are — which is the actual signal a staff-level interviewer or auditor is listening for, distinguishing someone who configured two environments from someone who understands what isolation is actually made of.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: attestation, coupling, blast radius, credential, adversarial testing, accepted risk, mean-time-to-recovery (MTTR).

## Going deeper

- [../environments/_index.md](../../environments/_index.md) — the conceptual model of environments this lab makes you build
- [./L03-what-isolation-means.md](./L03-what-isolation-means.md) — the coupling inventory this rung attacks
- [./L05-trace-the-access-chain.md](./L05-trace-the-access-chain.md) — the token-scoping boundary Attempt 4 tests
- [./L06-secret-custody.md](./L06-secret-custody.md) — why secrets can't be read back, and what that means for Attempt 6
- [../../threat-modeling/_index.md](../../threat-modeling/_index.md) — the general discipline of enumerating what an adversary could try, which this rung applies to your own infrastructure
- [../../engineering-safely/_index.md](../../engineering-safely/_index.md) — deliberately trying to break your own system in a controlled way, as a practice
- [../../incident-response/_index.md](../../incident-response/_index.md) — what the measured recovery time from Attempt 6 actually feeds into
- [./L10-scaling-the-pattern.md](./L10-scaling-the-pattern.md) — next: turning this attack-and-attest habit into a repeatable day-one audit for systems you didn't build
