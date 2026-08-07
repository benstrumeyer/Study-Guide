# The Deploy Pipeline — Retiring the Laptop

> Right now you are the deploy pipeline. Every time you type `wrangler deploy --env production`, you are personally the thing standing between a bad idea and the internet. This rung replaces you with a machine that has less power than you did — on purpose.

**Tier:** Advanced
**Lesson handle:** L07-the-deploy-pipeline

## TL;DR

Move both the staging and production deploys into CI. Give the staging job and the production job **different, separately-scoped API tokens**. Put a manual approval gate in front of the production job. Prove the staging token cannot deploy production by actually trying it and reading the refusal. Then go further: stop rebuilding for each environment and instead build once with `wrangler versions upload`, let staging exercise that exact version, and promote the *same version id* to production with `wrangler versions deploy --version-id`. Finally, revoke your laptop's production deploy credential for real — not "keep it around just in case," actually gone.

## Intuition

Rung 5 traced the access-control chain from a human to a production change and found the token that makes it possible. Rung 6 gave each environment its own secrets. Both of those rungs still ended with **you**, on your laptop, holding a token that can deploy production. That is a single point of failure and a single point of temptation: it is 11pm, staging looks fine, and it is *so easy* to just run the production deploy from the same terminal, using the same shell history, the same credential, the same fingers that just touched staging.

The fix is not "be more careful." The fix is to make the laptop physically incapable of the thing you don't want to happen by accident. CI becomes the only path to production, CI's production credential lives somewhere your staging job cannot read it, and a human has to click something before production changes. This is the same "no mechanism, not we're careful" standard from Rung 3, applied to the pipeline itself instead of the storage layer.

The second idea in this rung is more subtle and, once you've done it, hard to unsee: **don't rebuild per environment.** If staging builds from `main` and then production separately rebuilds from `main` twenty minutes later, "the same code" is a claim, not a fact — a dependency could have changed, a flaky build step could have compiled differently, the two builds are two different artifacts that merely came from the same source. Cloudflare's `wrangler versions upload` lets you build and package a Worker **once**, get back an immutable version id, run staging against exactly that version, and then hand that exact version id to production. Nothing gets rebuilt. What passed staging is, byte-for-byte, what serves production.

## What's actually happening

**Two tokens, two blast radii.** A CI-based pipeline still needs credentials — they just move from your laptop's shell environment into the CI provider's secret store, and they get to be *narrower* there than anything you'd bother scoping for yourself. The staging job's token needs `Account · Workers Scripts · Edit` (and whatever KV/D1/R2 edit permissions its own first-deploys require, per Rung 5) scoped so it can touch the staging Worker. The production job gets a **separate** token, minted separately, stored as a separate CI secret, used only in the production job's steps. If someone points the production deploy step at the staging token, the token itself should refuse the request — not "shouldn't happen," should structurally not be possible for it to succeed.

**An approval gate is a human checkpoint, not a technical one.** Most CI systems support requiring a manual approval (a "protected environment," a required reviewer, a manual job trigger) before a specific job runs. The exact mechanism depends on which CI you use — this lab doesn't hardcode a vendor because your setup determines it — but the shape is universal: staging deploys automatically on merge, production deploys only after a person looks at staging and says yes.

**An immutable version is a build artifact, not a rebuild trigger.** `wrangler versions upload [<PATH>]` packages your Worker and pushes it to Cloudflare as a version — with a version id — **without routing any traffic to it**. It is inert until something deploys it. `wrangler versions deploy` takes a version (by `--version-id` or `--version-tag`) and makes it live for a given environment. So the pipeline shape becomes: build once → upload once → get one version id → deploy that version id to staging → run your checks → deploy that *same* version id to production. The environment changes; the bytes do not.

**The wrinkle: triggers don't travel with the version.** Cron schedules and route triggers are Worker-level configuration, not baked into the version artifact — with versions-upload-based flows, they're applied separately via `wrangler triggers deploy` (currently experimental). If your pipeline uploads a version and deploys it but never runs the triggers step, your code is live but its cron jobs or routes may not be attached the way you expect. A promotion pipeline has to do this step **consciously**, not as an afterthought — decide explicitly whether this deploy also needs a triggers update, and say so in the pipeline definition.

**Rollback and dry-run exist here for a reason.** `wrangler deploy --dry-run` doesn't deploy anything — it validates your config and build without touching Cloudflare, which makes it a legitimate smoke-check step to run in CI before doing anything for real. `wrangler versions list` (10 most recent) and `wrangler versions view <VERSION-ID>` let a human or a pipeline step confirm which version is which before promoting one. You'll use full rollback mechanics in Rung 8; this rung only needs you to know that versions are inspectable and dry-runs are cheap.

## Build it (do this now)

You'll need a CI provider connected to your repo. This lab assumes GitHub Actions since it's the most likely fit for a GitHub-hosted repo, but the shape transfers to any CI system with secrets and manual-approval support — swap the YAML for your provider's equivalent.

**1. Mint two Cloudflare API tokens.**

In the Cloudflare dashboard, create two separate tokens:
- `ci-staging-deploy` — scoped to `Account · Workers Scripts · Edit` (plus KV/D1/R2 edit if your staging Worker's bindings don't exist yet), restricted to your account only.
- `ci-production-deploy` — same permission group, same account restriction, but a **different token**, minted separately.

Confirm they're different tokens with different IDs — not the same token pasted twice under two names. That's the whole point.

**2. Store them as separate CI secrets, scoped to separate CI environments if your provider supports it.**

If your CI system has a concept of "environments" with their own secret scopes (GitHub Actions does — repo Settings → Environments), create a `staging` environment holding `CLOUDFLARE_API_TOKEN` = the staging token, and a `production` environment holding `CLOUDFLARE_API_TOKEN` = the production token. This means a job that isn't declared as running in the `production` environment cannot even see the production secret — it's not just permission-denied at Cloudflare, it's invisible at the CI layer too. That's two independent enforcement points for the same boundary.

**3. Add the approval gate on the production environment.**

Most CI providers let a protected environment require a reviewer before jobs targeting it run. Turn that on for `production`. Confirm by watching a production job sit in a pending/waiting state until someone approves it — don't just take the settings page's word for it.

**4. Write the staging job: build once, upload a version, deploy that version to staging.**

```yaml
# .github/workflows/deploy.yml (illustrative — adapt to your actual provider/config)
name: deploy

on:
  push:
    branches: [main]

jobs:
  build-and-stage:
    runs-on: ubuntu-latest
    environment: staging
    outputs:
      version_id: ${{ steps.upload.outputs.version_id }}
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: dry-run smoke check
        run: npx wrangler deploy --dry-run
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      - name: upload immutable version
        id: upload
        run: npx wrangler versions upload --message "ci build ${{ github.sha }}"
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      - name: deploy this version to staging
        run: npx wrangler versions deploy --env staging --version-id ${{ steps.upload.outputs.version_id }}
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

The exact shape of "capture the version id as a step output" depends on what `wrangler versions upload` prints — confirm the current output format against your installed Wrangler version and wire the capture accordingly; don't assume a flag or field name you haven't seen for yourself.

**5. Write the production job: same version id, gated, different token.**

```yaml
  promote-to-production:
    needs: build-and-stage
    runs-on: ubuntu-latest
    environment: production   # this is what makes the approval gate + separate secret apply
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: deploy the SAME version to production
        run: npx wrangler versions deploy --env production --version-id ${{ needs.build-and-stage.outputs.version_id }}
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      - name: apply triggers consciously
        run: npx wrangler triggers deploy --env production
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

Note the same `--version-id` value flows from the staging job's output into the production job's deploy command — no second build step, no `npm ci && wrangler versions upload` repeated for production. If your Worker uses cron or custom routes, the `wrangler triggers deploy` step is where you decide, in writing, whether this promotion needs them re-applied.

**6. Merge a trivial change and watch the whole thing run.**

Push a one-line change to `main`. Watch: the staging job runs automatically, uploads a version, deploys it to staging. The production job sits waiting for approval. Approve it. Watch it deploy the *same version id* — confirm this by eye, don't take it on faith (see Prove It).

## Prove it

**Prove the staging token cannot touch production — deliberately fail this.** Temporarily edit the production job (on a throwaway branch, not `main`) to use the staging environment's secret instead of production's:

```yaml
    environment: production
    steps:
      - run: npx wrangler versions deploy --env production --version-id <some-version-id>
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.STAGING_TOKEN_REFERENCED_WRONG }}
```

Run it. Read the failure output — it should be Cloudflare rejecting the token for lacking permission on the production Worker's edit scope, not a network error or a typo. Paste the actual refusal text into your Rung 3 coupling inventory or your Rung 9 attestation notes. A boundary you have described but never watched refuse something is a guess.

**Prove the version that reaches production is the exact one that passed staging.** Run `wrangler versions list` and `wrangler versions view <VERSION-ID>` right after a promotion. Confirm the version id your staging job uploaded is the identical id your production job deployed — compare the two CI job logs side by side, not just "it probably matched."

**Prove the approval gate actually gates.** Push a change and confirm the production job visibly waits — pending, not running — until you click approve. If it ran without waiting, the gate isn't wired to that job, and you need to fix the environment declaration before trusting it with anything.

**Prove the laptop is actually locked out — this is the step people skip.** After revoking (next section), sit at your laptop and try to run `wrangler versions deploy --env production ...` locally using whatever credential you have left on that machine. It must fail. If it succeeds, you didn't revoke the right thing, or you have a second unrevoked credential lying around (a `.env` file, a shell profile export, a saved `wrangler login` OAuth session with account-wide scope) — go find it.

## Produce the artifact

Add to your pipeline docs (or `checklists.md` when you get to Rung 8) a short **pipeline diagram and a one-paragraph statement**: "As of [date], the only path from merged code to a production deploy is the CI pipeline at [file]. The production job requires [named approver / any repo admin] to approve. The production API token is held only in CI secret [name], scoped to [permission group]. No credential capable of deploying production exists on any laptop." Date it. This is the sentence Rung 9's attestation will point back to.

```mermaid
flowchart LR
    A[merge to main] --> B[build once:<br/>wrangler versions upload]
    B --> C[version id]
    C --> D[deploy version to staging<br/>staging token]
    D --> E{approval gate<br/>human clicks yes}
    E -->|approved| F[deploy SAME version id<br/>to production<br/>production token]
    E -.->|staging token attempt| G[refused:<br/>wrong scope]
    F --> H[wrangler triggers deploy<br/>cron/routes, consciously]
```
*One build, one version id, two tokens, one gate — the staging token's attempt on production is a dead end, not a fallback.*

## Pitfalls

- **Minting one token and using it for both jobs "for now."** This defeats the entire rung. If both jobs can deploy production, you have not built a pipeline, you have built a slower laptop.
- **Revoking the laptop's token but leaving a `wrangler login` OAuth session active with account-wide scope.** `wrangler login` grants a browser-based session token that can be broader than a scoped API token — check `wrangler whoami` on the laptop after "revoking" and confirm what it actually still can do.
- **Rebuilding for production instead of promoting the staging version.** If your production job runs `npm ci && wrangler versions upload` again instead of reusing the staging job's version id, you've silently reintroduced "the same code, rebuilt twice" — the exact problem this rung's second idea solves. Check your YAML for a second `versions upload` call; there should be exactly one, ever, per deploy.
- **Forgetting the triggers step and wondering why the cron job didn't fire or a route didn't attach.** This is the documented wrinkle — treat it as a checklist line, not a surprise.
- **Approval gate configured on the wrong job or wrong branch filter**, so it silently doesn't apply to the deploy you actually care about. Verify by watching it wait, not by reading the YAML and assuming it's correct.
- **Storing the production token in a "shared" or repo-wide secrets scope instead of an environment-scoped one**, which means the staging job (or any job in the repo) can read it too — reintroducing exactly the single-token failure mode with extra steps.

## Common misconception

> "CI/CD makes deploys safe."

CI/CD makes deploys *repeatable*. Safety comes specifically from what you did in this rung: distinct credentials with distinct scopes, and a human checkpoint in front of the one that matters. A CI pipeline that uses one broad token for every job and auto-deploys straight to production on merge is not safer than your laptop — it's just a laptop that runs on someone else's schedule.

> "As long as the code passed CI, staging and production got the same thing."

Not if they were built separately. "The same commit hash" is not "the same artifact" unless you can point to one immutable build that both environments actually ran. That's what `versions upload` + `versions deploy` buys you that two independent `wrangler deploy` runs do not.

## Check yourself

<details>
<summary>1. Why does using two separate API tokens matter more than using one strong one?</summary>
A single token, however strong, is a single point of failure and a single blast radius — if it's compromised, over-scoped, or fat-fingered into the wrong job, it can reach everything it's permitted to reach. Two tokens with narrower, separate scopes mean a leak or mistake involving the staging token structurally cannot reach production, because production requires a credential that token never had.
</details>

<details>
<summary>2. What's the actual mechanical difference between `wrangler deploy` and the `versions upload` + `versions deploy` combo?</summary>
`wrangler deploy` builds and routes traffic to a Worker in one step. `versions upload` builds and packages a Worker into an immutable, addressable version but sends it no traffic. `versions deploy` then takes a specific version (by id or tag) and routes traffic to it for a named environment. Splitting build from routing lets you build once and route the identical artifact to multiple environments in sequence.
</details>

<details>
<summary>3. Why is "the approval gate exists in the YAML" not sufficient proof that it works?</summary>
Configuration can be miswired — pointed at the wrong environment, gating a job that never runs, or bypassed by a branch filter that doesn't match your real merge pattern. The only real proof is watching the job actually sit in a pending state until a human approves it, which is a behavior, not a config read.
</details>

<details>
<summary>4. What is the "wrinkle" with cron and route triggers in a versions-based pipeline, and why does it matter?</summary>
Triggers (cron schedules, routes) aren't part of the uploaded version artifact — they're applied separately via `wrangler triggers deploy`. A pipeline that uploads and deploys a version but never runs this step can leave code live without its expected triggers attached, which is a silent, easy-to-miss gap unless the pipeline handles it as a deliberate step.
</details>

<details>
<summary>5. You "revoked" the laptop's production access. What's the first thing to check to make sure that's actually true?</summary>
Check for every other place a credential could live besides the one you revoked: a lingering `wrangler login` OAuth session (check via `wrangler whoami`), a `.env` file, exported shell variables, or a second API token nobody remembered minting. Then actually attempt a production deploy from the laptop and confirm it fails.
</details>

<details>
<summary>6. Why does it matter that the staging and production jobs use the *same version id*, rather than each running its own build?</summary>
If each environment builds independently, "passed staging" only tells you something about staging's build — a different dependency resolution, cache state, or flaky step could make production's rebuild subtly different code even from the identical source commit. Reusing one version id makes "passed staging" and "what's now in production" refer to the literal same bytes, not merely the same source.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: environment-scoped API token, immutable version, version id, approval gate, triggers deploy, dry-run, blast radius.

## Going deeper

- [../../cicd-pipelines/_index.md](../../cicd-pipelines/_index.md) — the general theory of pipeline design this rung is one concrete instance of.
- [../../github-actions/_index.md](../../github-actions/_index.md) — if your CI is GitHub Actions, the provider-specific mechanics of environments, secrets, and required reviewers.
- [../../release-management/_index.md](../../release-management/_index.md) — how promotion, versioning, and release trains generalize beyond this one Worker.
- Next: [L08-checklists-and-rollback.md](./L08-checklists-and-rollback.md) — turn this pipeline into copy-paste checklists and rehearse an actual rollback.
- Earlier: [L06-secret-custody.md](./L06-secret-custody.md) — the per-environment secrets this pipeline's tokens depend on.
- Earlier: [L05-trace-the-access-chain.md](./L05-trace-the-access-chain.md) — the human-to-production chain this rung moved into CI.
