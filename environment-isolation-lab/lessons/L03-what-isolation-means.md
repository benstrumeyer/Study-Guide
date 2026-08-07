# What Isolation Actually Means — The Coupling Inventory

> Isolation is not a feeling you have about your setup. It's a list of specific wires, each one either physically cut or explicitly accepted, with your name on the decision.

**Tier:** Novice
**Lesson handle:** L03-what-isolation-means

## TL;DR

You now have two deployed Workers (from [L02](./L02-two-of-everything.md)) and a README saying one of them is production. That sentence is a promise, not a fact. This lesson makes you write down every mechanism by which staging *could* reach into production — shared account, shared token, shared data store, shared queue, shared domain, shared config file, shared pipeline, shared logs, shared third-party dependency — and for each one, decide: does it exist here, what cuts it, and what command proves it's cut. You commit the result as `coupling-inventory.md`. Every later lesson in this lab (L04 through L09) is just you going down this list and doing the cutting and the proving, one row at a time.

## Intuition

Think about two apartments in the same building. "Isolated" doesn't mean "we're good neighbors and we don't bother each other." It means: separate locks, separate keys, separate breaker panels, separate water shutoffs, separate leases. You can *state* which of those exist and which don't. A fire marshal doesn't ask "do you trust your neighbor" — they ask "show me the firewall between units, show me it's rated, show me where it has a gap."

Two Cloudflare Workers under `[env.staging]` and `[env.production]` are not two apartments by default — they start out more like two rooms with a shared front door (the account), a shared electrical panel (the API token surface), and separate furniture (bindings, secrets, URLs). Rung 2 gave you the separate furniture. This rung is you walking the whole building with a checklist, room by room, marking what's actually separated and what still shares a wall.

The discipline that makes this a *lab* rung and not a *reading* rung: you don't get to write "isolated" next to a row until you can name the command whose output would prove it. If you can't name that command, the row isn't cut — it's a hope.

## What's actually happening

Cloudflare's `[env.name]` mechanism (confirmed in [L02](./L02-two-of-everything.md)) deploys `my-worker` and `my-worker-production` as genuinely separate Worker scripts — separate bindings, separate secrets, separate URLs, separate logs when you `wrangler tail` them by name. That's real. It is also not the whole picture, and a lab that stops there teaches a false sense of security.

Here is the honest ceiling, stated once and plainly so the rest of this lesson can be precise instead of hand-wavy:

**What environment blocks DO isolate** (workload-level, per-Worker):
- The deployed script itself — separate code artifact, separate URL
- Bindings — KV, D1, R2, Durable Objects, queues, Hyperdrive — *if* you declare them separately per environment (Cloudflare's own docs are explicit that these are non-inheritable; more on this in [L04](./L04-trace-the-data-flow.md))
- Secrets — per-Worker, so `my-worker` and `my-worker-production` have entirely distinct secret stores (see [L06](./L06-secret-custody.md))
- Logs — `wrangler tail` attaches to one named script, so a tail session on one environment structurally cannot see the other's traffic

**What environment blocks do NOT isolate** — these live at the account level, above any `[env.name]` block, and no wrangler.toml syntax touches them:
- **Billing and usage counters.** Requests, CPU-ms, KV reads/writes, D1 rows — all of it rolls up into the same account-level free-tier or paid quota. A runaway staging loop can eat the account's request allotment and degrade production's headroom.
- **The API token / credential surface.** Any token scoped broadly enough to deploy or manage the account can touch both Workers, unless you deliberately scope a narrower token per environment (that's [L05](./L05-trace-the-access-chain.md)'s whole job).
- **Account-level settings.** Account ID, any account-wide configuration, apply identically to both.

So the one-sentence version you should be able to say out loud after this rung: **`[env.production]` is a deployment boundary, not a security boundary.** It gives you two objects. It does not, by itself, give you two blast radii. Genuine hard isolation — separate billing pools, separate credential universes, separate quota ceilings — requires separate Cloudflare accounts. This lab stays inside one account (that's the deliberately small, cheap design the source teaching asked for), which means your job for the rest of the lab is to cut every coupling that *can* be cut within one account, and write down, with a reason, the ones that structurally can't.

That's the coupling inventory. Ten candidate categories. For each: exists here? / cuts how? / proven by what command? / status.

## Build it (do this now)

1. **Create the inventory file** in your lab repo root (or wherever L01/L02 put your project):

   ```
   touch coupling-inventory.md
   ```

2. **Set up the table.** Open it and start with this header — you'll fill in one row per category below:

   ```markdown
   # Coupling Inventory — staging vs production

   | # | Coupling | Exists here? | What cuts it | Proof command | Status |
   |---|----------|-------------|---------------|----------------|--------|
   ```

   Status is always exactly one of: `cut` (verified gone), `to-cut` (identified, not yet done — you'll close these in later rungs), `accepted-with-reason` (cannot or will not be cut, and you say why).

3. **Walk the ten categories.** For each, think it through against your actual two-Worker setup from L02 before you write the row. Don't copy this list mechanically — reason about *your* config.

   **Shared account.** Both Workers live under one Cloudflare account ID. This is structural to the lab's design (one account, two Workers) and cannot be cut without spinning up a second account, which is out of scope for this rung — that's [L10](./L10-scaling-the-pattern.md)'s territory. Mark it `accepted-with-reason`: "single-account lab by design; billing/quota/token-surface coupling accepted, revisit if this ever becomes real infrastructure."

   **Shared credential / API token.** Right now, whatever token or login session you used to run `wrangler deploy` for both environments in L02 is the same one. Does one token that can deploy staging also deploy production? Almost certainly yes today. Mark `to-cut` — you'll scope a narrower per-environment token and prove the refusal in L05.

   **Shared data store — KV.** Open your `wrangler.toml`/`wrangler.jsonc`. Did L02 declare a `[[kv_namespaces]]` binding only at the top level? If so, both environments are currently pointing at the *same* namespace id (or neither has one yet). Check this now:

   ```bash
   wrangler kv namespace list
   ```

   Look at the ids. If your config has one `[[kv_namespaces]]` block with no per-environment override, staging and production writes land in the same namespace — that's a live coupling, not a hypothetical one. Mark `to-cut`, cut in L04.

   **Shared data store — D1.** Same check:

   ```bash
   wrangler d1 list
   ```

   If you don't have D1 wired up yet, mark "not applicable yet" rather than forcing a row — don't invent bindings you haven't built.

   **Shared data store — R2 / Durable Objects.** Same question, same method: open the config, see if a binding is declared once at top level (shared) or per-environment (separate). Mark accordingly.

   **Shared queue.** If your Worker has no `[[queues.producers]]`/`[[queues.consumers]]` yet, mark not-applicable. If it does, same inheritance check as above.

   **Shared cache.** Cloudflare's edge cache is account/zone-scoped by default unless you're doing something explicit with Cache API keys per-Worker. For this lab's small scope, note whether your Worker touches the Cache API at all; if not, mark not-applicable rather than inventing a coupling that doesn't exist.

   **Shared domain / zone.** Are both Workers currently reachable only via `*.workers.dev` subdomains (per L02's guidance), or did you attach a custom domain to one? If both are on `*.workers.dev`, the "domain" coupling is minimal — different subdomains, no shared zone config to speak of. If you attached a custom domain to production, note who controls DNS for that zone — that's a preview of the "second forgotten route" you'll dig into properly in [L05](./L05-trace-the-access-chain.md).

   **Shared config file.** This one is subtle and worth sitting with. `wrangler.toml` (or `.jsonc`) is *one file* containing both `[env.staging]` and `[env.production]` blocks. Is that itself a coupling? Yes, in a specific sense: a single fat-fingered edit to the top-level `name` or a shared top-level binding can silently affect both environments' next deploy, because top-level settings inherit downward unless explicitly overridden per environment. This is real and worth its own row — mark it `accepted-with-reason`: "single config file is the lab's design; the risk is inheritance mistakes, not runtime coupling — mitigated by the non-inheritance rule for bindings/secrets (see L04) and by always deploying with an explicit --env flag, never relying on default env."

   **Shared deploy pipeline.** Right now you (a human, from your laptop) deploy both environments by hand. Is that "shared"? Yes — the same fingers, same laptop, same terminal history can run either deploy command. Mark `to-cut`: you'll separate this into CI with environment-scoped tokens in [L07](./L07-the-deploy-pipeline.md), and eventually revoke your laptop's production-deploy ability entirely.

   **Shared observability sink.** Check:

   ```bash
   wrangler tail my-worker
   ```

   versus

   ```bash
   wrangler tail my-worker-production
   ```

   (substitute your actual names). Two separate terminal sessions, two separate streams — because `tail` attaches to one named script. This one you can mark `cut` right now, today, because the proof is trivial to run. Do it — open two terminals, tail each, and hit each Worker's URL with curl from a third terminal. Confirm each tail only shows its own traffic.

   **Shared third-party dependency.** Does your Worker call out to any external API (a weather API, an auth provider, anything)? If both environments currently use the *same* upstream API key for that dependency, that's a real coupling — staging traffic and production traffic are indistinguishable to the third party, and a staging bug could exhaust a shared rate limit or quota on that external service. If you haven't added any external dependency yet, mark not-applicable; you'll build this out for real in [L06](./L06-secret-custody.md)'s exercise.

4. **Fill in every row with your actual findings**, not the hypothetical example above — run the commands, look at your real config, write down what you actually see.

## Prove it

The proof standard for this rung is specifically about the *tail* coupling, since it's the one thing on this list you can fully verify today without deferring to later rungs:

- Run `wrangler tail <staging-worker-name>` in one terminal and `wrangler tail <production-worker-name>` in another.
- From a third terminal, `curl` the staging URL, then the production URL.
- Confirm: the staging tail shows only the staging request, the production tail shows only the production request. Paste that transcript (or a screenshot description) as evidence under the "Proof command" column for that row.

For everything else on the list, the honest proof-standard right now is *inspection*, not elimination — you're not expected to have cut the KV/token/pipeline couplings yet, only to have correctly identified whether they exist and marked them `to-cut` with the command that *will* prove the cut once you do it (that command lives in the later lesson that does the cutting — cite it by lesson number in your notes so future-you knows where to go). Where a property genuinely cannot be proven from outside this account (e.g., "is the account itself definitely a single blast-radius unit") the next-best evidence is Cloudflare's own documented statement that billing/usage/token-surface are account-scoped — that's not a command you run, it's a fact you cite, and the honest thing is to say so rather than invent a check that doesn't exist.

## Produce the artifact

Commit `coupling-inventory.md` to your lab repo. It should have all ten (or however many apply) rows filled in, each with a status of `cut`, `to-cut`, or `accepted-with-reason` — never blank, never "probably fine." This file is not a one-time exercise: you'll come back and flip rows from `to-cut` to `cut` as you complete L04 through L07, and L09's adversarial pass will specifically re-walk this same list trying to prove your `cut` markings wrong.

```bash
git add coupling-inventory.md
git commit -m "Add staging/production coupling inventory"
```

```mermaid
flowchart TB
    subgraph Account["One Cloudflare Account"]
        subgraph Shared["Account-level — NOT cut by env blocks"]
            billing["Billing & usage quota"]
            tokens["API token surface"]
            acct["Account settings"]
        end
        subgraph Staging["my-worker (staging)"]
            skv["KV / D1 / R2"]
            ssec["Secrets"]
            surl["workers.dev URL"]
        end
        subgraph Production["my-worker-production"]
            pkv["KV / D1 / R2"]
            psec["Secrets"]
            purl["workers.dev URL"]
        end
    end
    Shared -.->|couples both| Staging
    Shared -.->|couples both| Production
    Staging -.->|"if bindings shared at top level"| Production
```
*Dotted lines are the couplings this rung inventories — solid separation (bindings, secrets, URLs) is what L02 already bought you; the account-level box is the ceiling no `[env.name]` block can cut.*

## Pitfalls

- **Writing "isolated" without a command.** If you can't say what you'd run to check it, it's not a row you get to mark `cut`. Leave it `to-cut` and move on.
- **Confusing "I haven't looked" with "not applicable."** Not-applicable is for bindings/features you genuinely haven't built yet. If a KV namespace exists and you didn't check whether it's shared, that's `to-cut` (or worse, an unknown), not not-applicable.
- **Treating the single account as a solvable problem this rung.** It isn't, in this lab's scope. Accept it with a reason and move on — don't spend this rung trying to spin up a second Cloudflare account; that's L10.
- **Skipping the config-file row because "it's just one file."** The single-file structure is exactly where inheritance mistakes hide (a top-level binding both environments silently share). That's precisely why it gets its own row.
- **Marking the tail coupling `cut` without actually running the two-terminal test.** This is the one row you have zero excuse for leaving unverified — the commands are two lines each.

## Common misconception

> "We use environments, so staging and production are isolated."

Environments give you two separate Worker scripts with separate bindings, secrets, and logs — real and valuable. They do not, by themselves, separate billing, quota, or the credential surface that can deploy either one. Isolation is the *specific list* of what's been cut, not the *existence* of an `[env.production]` block.

> "If nothing has gone wrong yet, the boundary must be solid."

Absence of an incident is not evidence of a cut coupling — it's evidence you haven't stress-tested it yet. That's exactly what [L09](./L09-prove-it.md)'s adversarial pass is for: actually trying to cross each row on this list and writing down what happened.

## Check yourself

<details><summary>Q1: You define `[env.production]` in wrangler.toml. Does this alone stop staging traffic from consuming the account's shared request quota?</summary>

No. Requests, CPU-ms, and storage-operation counters roll up to the account regardless of which environment generated them. The environment block separates the *scripts*, not the *billing/usage pool*. This is one of the rows you mark `accepted-with-reason` for a single-account lab.

</details>

<details><summary>Q2: Your `wrangler.toml` has one top-level `[[kv_namespaces]]` block and no per-environment override under `[env.production]`. What's the coupling risk?</summary>

Both environments point at the same KV namespace id — a write from staging is a write to what production reads. This is a live, active coupling (not hypothetical), and it's the exact gotcha L04 is built to fix by giving each environment its own `[[kv_namespaces]]` block with a distinct id.

</details>

<details><summary>Q3: Why can `wrangler tail` be marked `cut` today, while the API-token coupling has to stay `to-cut` until a later rung?</summary>

`tail` attaches to one named deployed script — the separation is structural and provable with a two-terminal test you can run right now. The token coupling requires actually minting a new, narrower-scoped token and testing that it's refused for the other environment — work that hasn't happened yet, so the honest status is `to-cut`, not `cut`.

</details>

<details><summary>Q4: What's the difference between "accepted-with-reason" and "to-cut"?</summary>

`to-cut` means the coupling is real and eliminable, and a specific later step in this lab will remove it — you're just not there yet. `accepted-with-reason` means the coupling is structural to the lab's chosen scope (one account) and won't be removed without a bigger change (separate accounts) that's out of scope right now — but you say so explicitly instead of leaving it unaddressed.

</details>

<details><summary>Q5: Is "`[env.production]` is a deployment boundary, not a security boundary" too strong a claim?</summary>

No — it's Cloudflare's own documented distinction: environment blocks are non-inheritable for bindings/secrets and produce a separate Worker script, but nothing in the environment mechanism touches account-level billing, quota, or credential scope. The precise claim is that real security isolation (separate blast radius, separate quota pool, separate credential universe) requires separate accounts; environments alone give you separate *workloads* within one.

</details>

<details><summary>Q6: You haven't wired up a queue or R2 bucket yet. What goes in that row of the inventory?</summary>

Mark it "not applicable yet" rather than either skipping the row or inventing a coupling. When you do add that binding in a later rung, come back and add the real row then — don't retroactively pretend you inventoried something that didn't exist.

</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: environment, binding, blast radius, non-inheritable, workload isolation, account-level scope.

## Going deeper

- [../../secrets-management/_index.md](../../secrets-management/_index.md) — the conceptual treatment of secret custody this lab's [L06](./L06-secret-custody.md) makes you build
- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the theory companion to the access-chain tracing in [L05](./L05-trace-the-access-chain.md)
- [../../multi-tenancy/_index.md](../../multi-tenancy/_index.md) — the same coupling-inventory instinct applied to isolating tenants instead of environments
- [../../threat-modeling/_index.md](../../threat-modeling/_index.md) — the adversarial-pass discipline this rung's inventory sets up for [L09](./L09-prove-it.md)
- Next: [L04-trace-the-data-flow.md](./L04-trace-the-data-flow.md) — cut the KV/D1/R2 rows for real and prove the data boundary empirically
