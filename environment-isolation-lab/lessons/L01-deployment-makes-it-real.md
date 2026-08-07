# Deployment Is What Makes It Real

> Code is code in GitHub. Deployment is what makes it real — the moment your Worker gets a URL, it stops being a file you control and becomes a service someone else can reach.

**Tier:** Beginner
**Lesson handle:** L01-deployment-makes-it-real

## TL;DR

Install Wrangler, log in, and confirm with `wrangler whoami` that you know exactly which Cloudflare account you're
pointed at. Scaffold a Worker, run it locally with `wrangler dev`, then run `wrangler deploy` and hit the live URL
from your phone. That's the whole lab's opening move: cross the line from "runs on my machine" to "runs on the
internet." Everything else in this guide — isolation, access control, secret custody — only matters because this
first step is irreversible in a way local development isn't.

## Intuition

You already know this feeling from the droplet: the difference between code sitting in a repo and a process bound
to a public IP on port 443. A bug in code that never runs is just a typo. A bug in code serving requests from an
unknown caller is an incident. Nothing about `wrangler dev` changes that risk profile — it's a local simulator, a
sandbox that never leaves your laptop. `wrangler deploy` does change it. It's the single command in this entire
lab that takes something private and makes it public, and it's worth feeling that weight the first time you run it,
even for a "hello world."

The rest of this lab (two Workers, isolation, access control, secret custody) only exists because deployment is
real and irreversible-feeling in this way. If deploying were free of consequence, none of the isolation work would
matter. It matters precisely because the moment you deploy, someone besides you can reach the thing.

## What's actually happening

`wrangler dev` runs a local emulation of the Workers runtime on your machine. It reads your source and your config,
spins up something that behaves like a Worker, and serves it on `localhost` (optionally tunneled, but still your
process, your control, your kill switch). Nobody else can hit it unless you deliberately expose it.

`wrangler deploy` uploads your Worker's code and config to Cloudflare's edge network and binds it to a URL. From
that moment, the Worker runs on Cloudflare's infrastructure, not yours — it doesn't matter if your laptop is closed,
asleep, or on a different network. It has its own existence now. That's the entire distinction this rung is built
around: **local is a simulation, deployed is a fact.**

Two setup choices ride along with this first deploy, and both are worth making on purpose rather than by muscle
memory:

**Config format.** Cloudflare's own current guidance for new projects is to use `wrangler.jsonc` rather than
`wrangler.toml` — their docs say plainly that some newer Wrangler features will only be available to projects using
a JSON config file. `.toml` still works, and most existing tutorials (and probably most of what you'd copy-paste
from a random blog) use it. Since this lab is fresh in 2026, default to `wrangler.jsonc` and know that you made that
choice for a reason, not out of habit. You'll see both formats referenced through the rest of this lab; the JSONC
shape is `{ "name": "...", "env": { "production": { ... } } }` where the TOML shape is `[env.production]` blocks —
same concepts, different syntax.

**Wrangler version.** Flags used later in this lab are version-gated (for example, some secret-bulk and
per-version-secret behavior needs a minimum Wrangler release). Don't have this guide — or your own notes — hardcode
a version number. Run `wrangler --version` yourself right now and write down what you actually have installed. If a
command in a later rung doesn't behave as described, checking your installed version against the current Cloudflare
docs is the first troubleshooting step, not the last.

**Free tier, kept qualitative on purpose.** Workers has a free allotment of requests and CPU time that resets daily,
and free allotments on KV, D1, and R2 that you'll meet in later rungs. It is generous enough to run this entire lab
— two small Workers, a handful of test requests, some KV/D1 reads and writes — without spending anything. But exact
numbers change over time and this guide won't quote them as fixed facts. When it matters (mostly: it won't, in a
lab this small), check the current pricing page rather than trusting a number in a study guide.

```mermaid
flowchart LR
    A["Source code<br/>(your laptop)"] -->|"wrangler dev"| B["Local emulation<br/>localhost only"]
    A -->|"wrangler deploy"| C["Live Worker<br/>on Cloudflare's edge"]
    C --> D["Public URL<br/>reachable by anyone"]
    style B fill:#e8f0fe,stroke:#4285f4
    style C fill:#fce8e6,stroke:#ea4335
    style D fill:#fce8e6,stroke:#ea4335
```
*Local is a simulation you control completely; deployed is a fact with its own public address.*

## Build it (do this now)

1. **Install Wrangler.**
   ```bash
   npm install -g wrangler
   ```
   (If you'd rather not install globally, `npx wrangler <command>` works for every command in this lab — substitute
   it anywhere you see `wrangler` below.)

2. **Check what you actually have installed.**
   ```bash
   wrangler --version
   ```
   Write this number down somewhere durable (your notes for this lab, or the artifact you'll produce in Rung 8's
   checklists). You'll want it if a later command doesn't behave as this guide describes.

3. **Authenticate.**
   ```bash
   wrangler login
   ```
   This opens a browser OAuth flow and stores a token locally. Relevant flags if you need them: `--scopes` to
   request specific permission scopes, `--callback-host` / `--callback-port` if the default local callback address
   is unavailable, `--use-keyring` to store the token in your OS keyring instead of a plain file.

4. **Confirm which account you're pointed at — do not skip this.**
   ```bash
   wrangler whoami
   ```
   If you have more than one Cloudflare account (personal, a client's, a previous employer's), this is the step
   that tells you which one `wrangler deploy` is about to affect. Flags: `--account` to check a specific account
   ID, `--json` for machine-readable output, `-e`/`--env` if you're checking a specific environment's identity.
   Read the output. Confirm the account name/email matches what you expect before you go any further.

5. **Scaffold a Worker.**
   ```bash
   wrangler init my-worker
   ```
   This runs Cloudflare's C3 scaffolding tool and will prompt you for a template and config format. Choose
   `wrangler.jsonc` when asked (see "What's actually happening" above for why). Flags: `--yes` to accept defaults
   non-interactively, `--from-dash <WORKER_NAME>` if you wanted to pull down a Worker that already exists in the
   dashboard (not needed here — you're starting fresh).

6. **Run it locally.**
   ```bash
   cd my-worker
   wrangler dev
   ```
   Hit the local URL it prints (typically `http://localhost:8787`) in your browser or with `curl`. Confirm you see
   your Worker's response. This is the sandbox — nothing here is public yet. Useful flags for later: `--remote` (use
   live Cloudflare resources instead of local emulation, relevant once you add KV/D1 in Rung 4), `--port` to change
   the local port, `--tunnel` if you want a temporary public URL for local testing, `--test-scheduled` if your
   Worker has a cron trigger you want to fire manually.

7. **Deploy it.**
   ```bash
   wrangler deploy
   ```
   Flags worth knowing now: `--dry-run` (validates and bundles without actually deploying — useful as a smoke check
   before any deploy, including this first one, if you want to see what it would do), `--tag` and `--message` (label
   this deployment for your own future reference). Wrangler will print the live URL on success — something like
   `https://my-worker.<your-subdomain>.workers.dev`.

8. **Hit the live URL from a device that isn't your laptop.**
   Use your phone, on cellular data (not your home WiFi, which might share a network path back to your dev machine)
   — or ask a friend to curl it, or use an online curl tool. The point is to prove that this URL is reachable by
   someone who is not you, on a network you don't control. That's the actual milestone of this rung, not the
   `wrangler deploy` command itself.

## Prove it

The property to prove here is simple and binary: **is this Worker reachable by someone other than you, over the
public internet, right now?**

- Run `curl -i <your-worker-url>` from your laptop — expect an HTTP 200 (or whatever your template returns) with
  response headers showing it came from Cloudflare's edge (look for `cf-ray` or similar in the headers — a strong
  signal you're talking to the actual edge network, not localhost).
- Then run the same `curl` — or just load the URL in a browser — from your phone on cellular data. Same result
  confirms it: this isn't a fluke of your local network setup, it's genuinely public.
- Re-run `wrangler whoami` one more time before you consider this rung done, and match the account shown against
  what you expect. This is cheap insurance against the single most common version of this mistake: deploying to
  the wrong account because a previous `wrangler login` session was still active.

There's no step here that proves "this is safe" — that's not what this rung is for. Rung 1 is about proving the
Worker is *live*, not that it's *isolated*. Isolation is Rungs 2 onward.

## Produce the artifact

Keep, somewhere durable (a notes file, this lab's own README once you start one in Rung 2):

- The live Worker URL you just deployed.
- Your installed Wrangler version (`wrangler --version` output).
- Which config format you chose (`wrangler.jsonc`, per this guide's recommendation) and a one-line note on why.
- A one-paragraph note, in your own words, answering: **what changed about this code's risk profile the moment it
  got a URL?** Before deploy, a bug was a typo. After deploy, a bug is a public behavior someone else can observe,
  depend on, or exploit. Nothing about the code changed — only its reachability did, and reachability is the thing
  every later rung in this lab is about controlling.

## Pitfalls

- **Deploying to the wrong account.** If you have multiple Cloudflare logins (personal + work, or a leftover
  session from a previous project), `wrangler deploy` will happily deploy to whichever account your current token
  belongs to — silently. Always `wrangler whoami` before your first deploy in any new terminal session.
- **Confusing `wrangler dev` output with a real deploy.** The local dev URL looks similar in structure to a real
  one but is never reachable off your machine (unless you explicitly pass `--tunnel`). If you can't reach it from
  your phone, check which command you actually ran.
- **Treating this Worker as disposable because it's "just a test."** It has a public URL the moment you deploy it.
  Anyone who finds that URL (scanners do find `*.workers.dev` URLs) can hit it. Keep the template minimal and don't
  put anything sensitive in it at this stage — secrets don't enter the picture until Rung 6.
- **Hardcoding a Wrangler version or flag from an old tutorial.** The grounding for this lab is version-gated on
  purpose. If a flag doesn't exist or behaves differently, check your installed version first.

## Common misconception

> "It's not really live until I point a real domain at it."

Wrong — a `*.workers.dev` URL is a fully live, fully public deployment the instant `wrangler deploy` succeeds. A
custom domain is a nicer address for the same reachable thing, not a threshold that makes it "real." Treat the
`workers.dev` URL with the same seriousness you'd give a custom domain, because it has the exact same reach.

> "wrangler dev with --tunnel is basically the same as deploying."

Also wrong, and worth being precise about: a dev tunnel exposes your local process, still running on your laptop,
still gone the moment you close the terminal or your machine sleeps. A deployed Worker exists independently of your
laptop, on Cloudflare's infrastructure, with its own separate lifecycle. They can look similar from a browser tab,
but their durability and control model are completely different — this matters a lot once you get to the access
control chain in Rung 5.

## Check yourself

<details><summary>What single command should you always run before your first deploy in a fresh terminal session, and why?</summary>

`wrangler whoami`. It tells you which Cloudflare account your current login session is authenticated against.
Without checking, `wrangler deploy` will target whichever account that is — which may not be the one you intend,
especially if you work across multiple accounts.

</details>

<details><summary>What is the actual difference between wrangler dev and wrangler deploy, in terms of what changes about the code's exposure?</summary>

`wrangler dev` runs a local emulation reachable only from your own machine (unless you deliberately expose it with
`--tunnel`). `wrangler deploy` uploads the Worker to Cloudflare's edge network and binds it to a public URL that
anyone, anywhere, can reach — independent of whether your laptop is even turned on.

</details>

<details><summary>Why does this guide recommend wrangler.jsonc over wrangler.toml for a project started now?</summary>

Cloudflare's own current documentation states that new Wrangler features will only be available to projects using
a JSON config file going forward. `.toml` still works today and is what most existing tutorials use, but a fresh
project in 2026 is better served by deliberately choosing `.jsonc` rather than defaulting to `.toml` out of habit.

</details>

<details><summary>Why does this lab ask you to record your installed Wrangler version rather than the guide just stating one?</summary>

Several commands and flags used later in this lab (secret bulk operations, per-version secret management, some
gradual-deployment flags) are gated behind minimum Wrangler versions. Hardcoding a version number in a study guide
risks being wrong by the time you read it. Running `wrangler --version` yourself gives you the ground truth for
your own environment, and is the first thing to check if a documented command doesn't behave as described.

</details>

<details><summary>Why does this rung ask you to hit the deployed URL from your phone specifically, rather than trusting the curl response on your laptop?</summary>

A response on your laptop could, in principle, be explained by something local — a cached response, a misconfigured
hosts file, a dev tunnel you forgot was still running. Hitting the URL from a separate device on a separate network
(cellular, not your home WiFi) is the cheapest available proof that the Worker is genuinely reachable by a stranger
on the public internet, which is the actual claim this rung makes.

</details>

<details><summary>What's the difference in "durability" between something running under wrangler dev --tunnel and a deployed Worker?</summary>

A dev tunnel exposes a process still running on your local machine — it disappears the moment you close the
terminal, your machine sleeps, or your network drops. A deployed Worker runs independently on Cloudflare's
infrastructure with its own lifecycle; it stays live whether or not your laptop is on. This distinction matters
directly in later rungs about who can affect production and how.

</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: Worker, Wrangler, `wrangler dev`, `wrangler deploy`, `workers.dev`
subdomain, config format (`wrangler.toml` / `wrangler.jsonc`), C3 (scaffolding tool).

## Going deeper

- [../../environments/_index.md](../../environments/_index.md) — the conceptual guide to what an "environment"
  means, if you want the theory before or alongside this lab's hands-on version.
- [../../processes/environments-and-deploys/_index.md](../../processes/environments-and-deploys/_index.md) — the
  process ladder this lab is the practical companion to.
- [../../release-management/_index.md](../../release-management/_index.md) — how deploys fit into a broader release
  process once more than one person is involved.
- Next: [./L02-two-of-everything.md](./L02-two-of-everything.md) — deploy a second Worker and declare one of them
  production, in writing.
