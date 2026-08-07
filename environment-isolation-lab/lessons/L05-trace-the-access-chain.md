# Trace the Access-Control Chain — Human to Production Change

> Write down every step between "a person decides to change production" and "production is different," then deliberately snap one of those steps and read the refusal.

**Tier:** Intermediate
**Lesson handle:** L05-trace-the-access-chain

## TL;DR

You're going to write out the literal, mechanical sequence that turns a human decision into a live change on your production Worker — not "I run `wrangler deploy`," the actual chain of who-can-do-what-to-what. Then you'll mint a Cloudflare API token that is deliberately too weak to complete that chain, try to deploy with it, and paste the refusal into your notes. Then you'll trace a second chain that doesn't go through Wrangler at all: whoever controls DNS/the zone can point your production hostname somewhere else entirely, without ever touching your Worker script. Two independent routes to changing what a visitor sees as "production." You need to know both, and you need to have watched at least one of them get refused.

## Intuition

You already believe your token is scoped correctly. You believe DNS is locked down. Believing isn't the standard here — L03 already set that: isolation is a property you prove, not a belief you hold. A permission boundary is a piece of infrastructure like any other. If you've never watched it say no, you don't know it works — you know it hasn't been tested. This lesson is the access-control analog of L04's "write via staging, read via production, confirm the miss": instead of proving data can't cross, you're proving that a *credential* scoped for staging can't cross into changing production, and that you know every other door into "production" besides the one you use every day.

## What's actually happening

Cloudflare's authorization model for API access (which is what Wrangler uses under the hood, whether you're logged in interactively or using a token) is **API tokens scoped to permission groups**, applied at either the account level or the zone level. A token isn't "admin" or "not admin" — it's a named bundle of specific permission groups (e.g. "Account · Workers Scripts · Edit") bound to a specific account and optionally a specific zone.

For your lab, two concrete permission groups matter:

- **`Account · Workers Scripts · Edit`** — sufficient for a steady-state redeploy of a Worker whose KV/D1/R2 resources already exist. This is the day-to-day "ship a code change" permission.
- **First-deploy provisioning** — if a deploy is going to auto-create bindings by name (a KV namespace, a D1 database, an R2 bucket that doesn't exist yet), the token additionally needs edit rights on each resource type actually being created: `Account · Workers KV Storage · Edit`, `Account · D1 · Edit`, `Account · Workers R2 Storage · Edit` as applicable.

The discipline Cloudflare's own guidance points at: scope the token to the single account you're deploying into, and grant only the permission group(s) the deploy recipe actually needs. Don't reach for the broad "Edit Cloudflare Workers" template token because it's the first thing the dashboard offers you — that template is convenience, not the least-privilege answer.

Here's the part of the chain most people never draw: **your personal login is not the same object as your deploy token.** When you ran `wrangler deploy` in L01 and L02, you were authenticated as *you*, with whatever your account membership grants you — which is usually much broader than "Workers Scripts · Edit." The chain from human-to-production-change, fully drawn, looks like this:

```mermaid
flowchart TD
    H["Human decides:<br/>change production"] --> A["Authenticate<br/>(wrangler login OR API token)"]
    A --> P{"What can this<br/>credential do?"}
    P -->|"Broad account access<br/>(your personal login)"| D1["wrangler deploy --env production<br/>succeeds — but so would<br/>almost anything else"]
    P -->|"Scoped token:<br/>Workers Scripts · Edit only"| D2["wrangler deploy --env production<br/>succeeds for code changes"]
    P -->|"Scoped token missing<br/>a needed permission"| R["Cloudflare API<br/>REFUSES the call"]
    D2 --> PROD1["Production Worker<br/>changed"]
    D1 --> PROD1
```

*One config, one command — but which credential is behind it determines whether "no mechanism" actually holds.*

Notice the middle branch is the uncomfortable one: when you deploy as *yourself*, interactively, the fact that the deploy *succeeds* tells you almost nothing about whether your access is well-scoped, because your personal account access is broad enough to succeed at nearly anything. The only way to actually observe the boundary is to test a credential that is supposed to be *narrower* than you are, and watch it get told no on the thing it shouldn't be able to do — and told yes on the thing it should.

That's the proof step people skip, per the source teaching: mint a deliberately under-scoped token, run a deploy with it, and read the refusal. Reading a real 403 (or whatever Cloudflare's actual error surface is — you're about to find out) is the only thing that turns "I scoped this token narrowly" from a claim into a fact.

### The second, forgotten route

Wrangler and API tokens govern *who can change the Worker script*. They do not govern *who can change what a hostname points at*. If your production Worker is reachable at a Custom Domain or a route bound to a zone, then **whoever controls that zone's DNS records and route configuration can redirect or replace what "production" serves — without ever touching your Worker, without ever running `wrangler deploy`, and without needing any Workers-scoped permission at all.** They'd need Zone-level permissions instead (DNS edit, or the Workers Routes permission group depending on the attachment mechanism) — a completely separate permission surface from the Account-level Workers Scripts permission above.

This matters because it means "I locked down who can deploy the Worker" is not the same claim as "I locked down who can change what production means." Two independent chains, two independent sets of credentials, two independent things to audit:

```mermaid
flowchart LR
    subgraph Route1["Route 1: through the Worker"]
        T1["API token /<br/>personal login"] --> WS["Workers Scripts · Edit<br/>(Account-level)"]
        WS --> DEP["wrangler deploy"]
        DEP --> PW["Production Worker<br/>code changes"]
    end
    subgraph Route2["Route 2: through the zone"]
        T2["DNS / zone access"] --> ZR["Zone-level DNS or<br/>Workers Routes permission"]
        ZR --> DNSCHANGE["Edit DNS record or<br/>route binding"]
        DNSCHANGE --> PH["Production hostname<br/>now serves something else"]
    end
    PW --> PROD(("What visitors see<br/>as 'production'"))
    PH --> PROD
```

*Two independent routes converge on the same outcome — auditing one and ignoring the other is a false sense of security.*

If your lab so far only used a `*.workers.dev` URL (per L02's design constraint, since custom-domain availability on your plan wasn't confirmed), Route 2 is narrower for you right now — there's no custom DNS record to hijack. Still trace it and write down what it *would* look like, because the moment you or anyone else attaches a real domain to this Worker, Route 2 becomes live, and it needs to be inventoried the day it's created, not discovered later.

## Build it (do this now)

**Step 1 — Write the chain in your own words, before touching Cloudflare.**

Open a new file `access-chain.md` in your lab repo and write, in your own words, the answer to: "starting from me deciding to change production, what is the exact sequence of systems and permissions that has to say yes before production is different?" Do this from memory first — don't look anything up yet. This is the "state your assumptions explicitly" step; you're about to find out which of them are right.

**Step 2 — Go create a narrowly-scoped token.**

In the Cloudflare dashboard, create a new API token (not your personal login) scoped to **only** `Account · Workers Scripts · Edit`, restricted to your single account, with no KV/D1/R2/zone permissions attached. Name it something unambiguous, e.g. `lab-staging-deploy-only`.

**Step 3 — Authenticate Wrangler with the scoped token instead of your personal login.**

Wrangler reads an API token from the `CLOUDFLARE_API_TOKEN` environment variable (this is Cloudflare's standard mechanism for non-interactive/token-based auth, distinct from the `wrangler login` OAuth flow you used in L01). Set it for one shell session only — don't leave it in your permanent environment:

```bash
export CLOUDFLARE_API_TOKEN=<paste the scoped token value>
wrangler whoami
```

`wrangler whoami` should now report you're operating under a token, not your logged-in user — confirm this before proceeding, since if it still shows your personal identity the token isn't actually being used and the rest of this exercise proves nothing.

**Step 4 — Prove the scoped token CAN do the thing it's scoped for.**

```bash
wrangler deploy --env staging
```

This should succeed — it's a steady-state redeploy of a Worker whose bindings already exist, which is exactly what `Workers Scripts · Edit` covers. Confirm the staging URL still serves correctly afterward.

**Step 5 — Break it on purpose: try something the token is NOT scoped for.**

Pick an action outside the token's permission group. The cleanest options, in order of ease:

- If you have anything not yet created (a new KV namespace, a new D1 database) referenced in a wrangler config change, deploy that change with this token and expect a provisioning failure, since the token has no KV/D1/R2 edit rights.
- Alternatively — and this is the sharper test of the actual proof step the source teaching calls for — go back to the dashboard and edit the token down further, to *zero* permission groups, or to a permission group that has nothing to do with Workers at all, and rerun `wrangler deploy --env production`.

Either way, run the command and capture the **exact output**, not a paraphrase. Whatever Cloudflare's API returns — a 403, an "Authentication error," a specific error code — copy it verbatim into your notes. This is the artifact the whole lesson is for.

**Step 6 — Revert.**

```bash
unset CLOUDFLARE_API_TOKEN
wrangler whoami
```

Confirm you're back to your personal login before doing anything else in this session. Then go delete or disable the deliberately-broken token in the dashboard so it doesn't linger as a discovered attack surface.

**Step 7 — Trace Route 2 on paper.**

You likely have no custom domain attached yet, so this step is a written trace, not a live break — and that's fine, note it as such. Answer explicitly: who has access to the Cloudflare account's DNS/zone settings for any zone you might attach this Worker to later? Is it the same person/token as who can deploy the Worker, or different? If your account currently has exactly one human (you) with access to everything, write that down too — "the boundary is currently unaudited because there's only one identity" is an honest, useful line for the coupling inventory, not a thing to gloss over.

## Prove it

The property under test is: **a credential scoped for one job cannot do a different job, and I have watched it fail, not just configured it to fail.**

- **Positive proof**: Step 4's `wrangler deploy --env staging` succeeded under the scoped token. This confirms the token is *live* and *correctly* grants what it should — a token that fails at everything isn't proof of good scoping, it's proof of a broken token.
- **Negative proof**: Step 5's failed command, with the verbatim error output pasted into your notes. This is the load-bearing evidence. A permission boundary you have never watched refuse something is an assumption, per the standard this whole lab holds you to — until Step 5, "the token is scoped correctly" was still a claim.
- **What you cannot prove from inside this lab alone**: whether *every other* token or account member in your Cloudflare account is similarly well-scoped. This exercise proves the scoping mechanism works and that you know how to test it — it does not audit your entire account's credential surface. If this were a real team, the next-best evidence beyond this lab is an account-level audit: list every API token and account member, and for each, answer the same question you just answered for `lab-staging-deploy-only`. Note that as future work rather than asserting it's covered.
- **Route 2's proof is honest incompleteness**: if you have no zone attached, you cannot empirically break DNS-level access the way you broke the token. The next-best evidence is the written trace from Step 7, explicit about who currently holds that access and that it hasn't been tested — don't let the write-up imply it's been proven when it's been reasoned about.

## Produce the artifact

Commit `access-chain.md` to your lab repo with these sections:

1. **The chain, in your own words** (from Step 1, kept as originally written — don't retroactively "fix" it once you learn the real answer; the gap between your first guess and the verified chain is itself useful data).
2. **Verified chain** — the corrected version after Steps 2-6, naming the actual permission group(s) involved and the actual command sequence.
3. **The refusal, verbatim** — the exact error text from Step 5's broken command. Not paraphrased.
4. **Route 2 trace** — who controls DNS/zone access today, whether it's the same identity as who deploys, and whether this has ever been tested (it probably hasn't — say so).
5. **One line for the coupling inventory** from L03: add or update the row for "shared credential / API token surface" with what you now know.

## Pitfalls

- **Testing the boundary while logged in as yourself.** If you never switch off your personal login, every command you run succeeds regardless of scoping, and you've learned nothing about the boundary — only about your own broad access.
- **Leaving `CLOUDFLARE_API_TOKEN` set in your shell profile.** Export it for the one session, unset it after. A stray token in `.bashrc`/`.zshrc` is exactly the kind of secret-custody mistake L06 is about to cover in depth.
- **Paraphrasing the refusal instead of pasting it.** "It said access denied" is not evidence. The literal text — including any error code — is what makes this an artifact instead of a recollection.
- **Forgetting to delete the deliberately-broken token afterward.** A token you weakened for a test, left alive in the dashboard, is now a slightly confusing extra credential sitting in your account for no reason. Clean it up.
- **Treating Route 2 as covered because Route 1 is locked down.** They are different permission surfaces (Account-level Workers Scripts vs. Zone-level DNS/Routes). Auditing one says nothing about the other.
- **Assuming the broad "Edit Cloudflare Workers" template token is fine because it's Cloudflare's own default.** It's a convenience default, not a least-privilege recommendation — Cloudflare's own guidance is to scope down from it.

## Common misconception

> "I use `wrangler deploy` for both staging and production, so my deploy access is already environment-scoped the same way my Workers are."

No — the *Worker* is environment-scoped (separate script, separate bindings, per L02-L04). The *credential* you use to deploy it is a completely separate object with its own permission scope, and by default (your personal login) it is **not** scoped per environment at all — it can deploy to staging and production equally, because Cloudflare's account-level permission groups don't inherently know or care which `[env.name]` a given `wrangler deploy --env X` targets. If you want the credential itself to distinguish staging from production, you have to build that distinction deliberately (separate tokens, or process discipline about which token is used for which environment) — it does not fall out of the environment blocks for free. L07 picks this up directly when it moves deploys into CI with genuinely separate staging and production tokens.

> "A 403 error means my whole security setup works."

A single refusal proves that *one* under-scoped credential was correctly refused for *one* over-reaching action. It's real evidence, and better than nothing, but it's a sample size of one. Don't let it stand in for an audit of everyone else's access in the account.

## Check yourself

<details><summary>1. Your personal `wrangler login` session can deploy to both staging and production. Does that mean your account has poor environment isolation?</summary>

Not necessarily — it means your *personal credential's* scope isn't environment-aware, which is normal and expected for a human operator. Environment isolation (L02-L04) is about the Worker scripts, bindings, and data being physically separate. Credential scoping is a separate axis: if you want deploy *access* itself to be environment-scoped, you need separate tokens per environment (which L07 builds), not just separate Workers.

</details>

<details><summary>2. What's the minimum permission group needed to redeploy an existing Worker whose KV namespace already exists?</summary>

`Account · Workers Scripts · Edit`. No KV/D1/R2 permission is needed for a steady-state redeploy — those are only required when the deploy is auto-provisioning a binding that doesn't exist yet.

</details>

<details><summary>3. Why is watching a deploy succeed under your personal login weak evidence about your access-control scoping?</summary>

Because your personal account access is typically broad — it will succeed at nearly anything regardless of whether any particular permission boundary is correctly configured. A success under broad access tells you the action is *possible*, not that access is *well-scoped*. Only testing with a deliberately narrower credential, and watching it get refused on the thing it shouldn't do, is evidence the scoping actually holds.

</details>

<details><summary>4. Name a way production could change without anyone running `wrangler deploy`.</summary>

Whoever controls the zone's DNS records or route/custom-domain configuration can repoint the production hostname to serve something else entirely — a different Worker, a different origin — without touching the Worker script or using any Workers-scoped permission at all. That's Route 2: a Zone-level permission surface, independent of the Account-level Workers Scripts permission Route 1 relies on.

</details>

<details><summary>5. You minted a token scoped only to `Workers Scripts · Edit` and a first deploy that tries to auto-create a new KV namespace fails under it. Is that a bug in your token?</summary>

No — that's the token working correctly. Auto-provisioning a new binding requires the relevant storage-edit permission group (e.g. `Workers KV Storage · Edit`) in addition to `Workers Scripts · Edit`. A token scoped only for steady-state redeploys is *supposed* to fail at first-deploy provisioning; that failure is the proof of correct least-privilege scoping, not a defect to fix by broadening the token.

</details>

<details><summary>6. Your dashboard shows only one human account member with full access to everything, and no separate tokens ever created before this lesson. Is that a finding for your coupling inventory, or nothing to note?</summary>

It's a finding — write it down as "accepted with reason" or "to-cut," per L03's inventory standard, rather than silently passing over it. A single identity with unaudited broad access to both the Workers surface and the zone/DNS surface is exactly the kind of unexamined coupling this lesson exists to surface, even when — especially when — it's just you.

</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: API token, permission group, zone, Custom Domain, route, account-level vs. zone-level permission, least privilege.

## Going deeper

- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the general discipline of who gets to touch production and how that access is granted, reviewed, and revoked, independent of any one platform's token model.
- [../../authorization/_index.md](../../authorization/_index.md) — the broader theory of permission models, scopes, and least-privilege design that Cloudflare's permission groups are one instance of.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — how the token itself (its value, not just its scope) should be stored and rotated; this lesson is about what the token can *do*, L06 is about how it's *kept*.
- [../../dns/_index.md](../../dns/_index.md) — for a fuller picture of Route 2: how zones, records, and nameserver delegation actually work underneath "whoever controls DNS."
- [L04-trace-the-data-flow.md](./L04-trace-the-data-flow.md) — the sibling proof for data instead of access: same standard, different chain.
- [L06-secret-custody.md](./L06-secret-custody.md) — next rung: what happens to secrets once a scoped credential can reach them.
- [L07-the-deploy-pipeline.md](./L07-the-deploy-pipeline.md) — where this lesson's scoped token graduates into two permanent, genuinely separate CI tokens with a production approval gate.
