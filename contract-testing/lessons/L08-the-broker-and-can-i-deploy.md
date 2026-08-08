# L08 — The Broker and Can-I-Deploy

## Intuition

Picture the deploy standoff from [L07](./L07-contract-tests-in-the-test-topology.md) solved on paper: consumer and provider both write contract tests, both run them in CI, both pass. Great. Now someone asks the question that actually matters at 4:55pm on a Friday: "is it safe to deploy `orders-api` v2.3.1 to production *right now*, given whatever version of `checkout-web` and `billing-service` and `fulfillment-worker` are *currently running there*?"

Nobody in the room knows. The contract tests that passed did so against whatever commit each team happened to have checked out when they ran `npm test` three days ago. There's no record of it. This is the moment teams either invent an elaborate spreadsheet ("compatibility matrix.xlsx", last updated by someone who left the company) or they build — or adopt — a **broker**.

The broker is boring infrastructure, and that's the point. It's a database with an API in front of it that answers exactly one question well: *for this consumer version and this provider version, has verification ever succeeded, and is that verification still the one currently deployed to the environment I care about?* Everything in this lesson is really about turning "I think it's fine" into "the broker says it's fine," and wiring that answer into a CI gate so nobody has to ask the question out loud.

## What's actually happening

Two mechanisms do all the work here, and they're worth separating cleanly because teams conflate them constantly.

**Mechanism 1: the broker is a compatibility graph, not a file server.** Yes, it stores the contract/pact files (the recorded consumer expectations from [L05](./L05-consumer-driven-contracts.md)) and the verification results (the pass/fail outcomes from [L06](./L06-provider-verification.md)). But its real value is the *edges* it maintains: `(consumer, consumer_version) --verified--> (provider, provider_version)`. Every time a provider verification job runs — pass or fail — it publishes the result back to the broker with both version identifiers attached. Over time this builds a graph where you can ask, for any pair of versions, "does an edge exist, and is it green?"

**Mechanism 2: environments are tags on versions, and can-i-deploy is a graph query.** A version isn't just a git SHA — it's a git SHA that has been *deployed somewhere*. The broker lets you tag a version with an environment name (`production`, `staging`, `qa`) the moment you deploy it there. `can-i-deploy` then asks: "if I deploy version X of service A into environment E, will it be compatible with whatever versions of A's known consumers/providers are *currently tagged as deployed to E*?" That's a live, environment-scoped question — not "did these two versions ever pass a test," but "would these two *specific, currently-running* versions be compatible if I add this new one."

This is the mechanism that finally kills the shared staging environment as a coordination device. You don't need a shared environment where both sides sit and eyeball each other's behavior, because the broker already knows, from independently-run CI verification jobs, whether any given pair is compatible. The environment tag just tells it which pair is the *live* pair to check against.

A worked trace, using the `checkout-web` → `orders-api` relationship from earlier lessons:

1. `checkout-web` merges a change, records a new consumer contract at version `checkout-web#a1b2c3d`, publishes it to the broker.
2. `orders-api`'s CI (triggered via webhook, see below) pulls that contract, runs provider verification against `orders-api#f4e5d6c`, and publishes the result: `checkout-web#a1b2c3d ⟷ orders-api#f4e5d6c = PASS`.
3. `orders-api#f4e5d6c` deploys to `staging`. The deploy pipeline calls the broker: "record deployment, tag `orders-api#f4e5d6c` as `staging`."
4. Later, `orders-api` wants to deploy `f4e5d6c` to `production`. Before deploying, CI asks `can-i-deploy --pacticipant orders-api --version f4e5d6c --to-environment production`.
5. The broker finds every consumer currently tagged `production` for `orders-api` — say, `checkout-web#9f8e7d6` — and checks: does a `PASS` edge exist between `checkout-web#9f8e7d6` and `orders-api#f4e5d6c`? If yes, deploy is green-lit. If no such edge exists (verification never ran against that pair) or the edge is `FAIL`, the gate blocks.

```mermaid
sequenceDiagram
    participant CW as checkout-web CI
    participant Broker as Broker
    participant OA as orders-api CI
    participant Deploy as Deploy pipeline

    CW->>Broker: publish contract, consumer version a1b2c3d
    Broker->>OA: webhook, contract changed
    OA->>OA: run provider verification against f4e5d6c
    OA->>Broker: publish result, PASS
    Deploy->>Broker: record-deployment, orders-api f4e5d6c to staging
    Deploy->>Broker: can-i-deploy, orders-api f4e5d6c to production
    Broker-->>Deploy: PASS, checkout-web 9f8e7d6 is compatible
    Deploy->>Deploy: proceed with production deploy
```
*Every edge in this trace comes from independently-run CI jobs — no shared environment, no live coordination between teams.*

Notice what didn't happen: nobody spun up a staging environment with both services running, and nobody had to remember to ask the other team "hey, are you still on the old version?" The broker already knew.

## The workflow

**1. Stand up the broker.** Self-hosted Pact Broker (Ruby/Docker image, backed by Postgres) or Pactflow (hosted SaaS version of the same thing) are the dominant options in the Pact ecosystem; the same pattern exists in other tools under different names (Postman/Newman doesn't have a real equivalent, which is one reason CDC tooling tends toward Pact for this specific lesson). Minimal Docker Compose for self-hosted:

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: pact_broker
      POSTGRES_USER: pact_broker
      POSTGRES_PASSWORD: ${PACT_BROKER_DB_PASSWORD}
    volumes:
      - pact_db:/var/lib/postgresql/data

  pact-broker:
    image: pactfoundation/pact-broker:latest
    ports:
      - "9292:9292"
    environment:
      PACT_BROKER_DATABASE_URL: postgres://pact_broker:${PACT_BROKER_DB_PASSWORD}@postgres/pact_broker
      PACT_BROKER_BASIC_AUTH_USERNAME: ${PACT_BROKER_USER}
      PACT_BROKER_BASIC_AUTH_PASSWORD: ${PACT_BROKER_PASS}
      # webhooks below need this to reach out to CI
      PACT_BROKER_WEBHOOK_HOST_WHITELIST: '["github.com","*.circleci.com"]'
    depends_on:
      - postgres

volumes:
  pact_db:
```

This is genuinely all the infrastructure most orgs need. It's a Postgres-backed Sinatra app. Treat it like any other piece of internal platform infrastructure: backups on the Postgres volume, TLS in front of it, auth (basic auth is fine for a start; SSO/API-token auth for anything beyond a handful of teams), and it should live somewhere with the same uptime expectations as your artifact registry — because it is now on the critical path of every deploy.

**2. Publish contracts with real version identifiers, not "latest."** This is the single most common broker misconfiguration. The version tag must be something that uniquely and permanently identifies a build — a full git SHA, not a branch name, not `latest`, not a semver that gets reused across commits.

```bash
# in consumer CI, after contract tests generate the pact file
pact-broker publish ./pacts \
  --consumer-app-version="$(git rev-parse HEAD)" \
  --branch="$(git rev-parse --abbrev-ref HEAD)" \
  --broker-base-url="$PACT_BROKER_URL" \
  --broker-token="$PACT_BROKER_TOKEN"
```

The `--branch` flag matters for a second reason: it lets the broker distinguish "this contract came from main" from "this contract came from a feature branch," which feeds into pending/WIP pact handling ([L06](./L06-provider-verification.md) covers `pact-verifier --enable-pending`) so exploratory consumer branches don't block unrelated provider deploys.

**3. Wire a webhook so provider verification runs automatically when a new contract is published.** Without this, provider verification is something a human remembers to trigger, which means it doesn't happen. The broker supports webhooks that fire on contract publish and hit the provider's CI API to kick a build:

```json
{
  "consumer": { "name": "checkout-web" },
  "provider": { "name": "orders-api" },
  "events": [{ "name": "contract_content_changed" }],
  "request": {
    "method": "POST",
    "url": "https://circleci.com/api/v2/project/gh/acme/orders-api/pipeline",
    "headers": { "Circle-Token": "${provider_ci_token}" },
    "body": {
      "branch": "main",
      "parameters": { "run_provider_verification": true }
    }
  }
}
```

This closes the loop: consumer publishes a contract → provider's CI is triggered automatically → provider runs verification → provider publishes the pass/fail result back to the broker, tagged with the provider's own version. No human coordination step exists between "consumer changed how it calls the API" and "provider knows whether it still honors that."

**4. Tag deployments as they happen — this is the part teams forget.** The `can-i-deploy` check is only as good as the deployment-tag data feeding it. This call has to be part of the deploy pipeline itself, immediately after (or as part of) the actual deploy step:

```bash
# after orders-api successfully deploys to production
pact-broker record-deployment \
  --pacticipant orders-api \
  --version "$(git rev-parse HEAD)" \
  --environment production \
  --broker-base-url="$PACT_BROKER_URL" \
  --broker-token="$PACT_BROKER_TOKEN"
```

If a rollback happens, call `record-undeployment` (or `record-deployment` for the rolled-back-to version) — otherwise the broker's idea of "what's live in production" drifts from reality and `can-i-deploy` starts giving wrong answers, which is worse than not having the gate at all because it erodes trust in it.

**5. Gate the actual deploy on `can-i-deploy`.** This is the payoff step — the CI/CD job that would deploy now first asks permission:

```bash
pact-broker can-i-deploy \
  --pacticipant orders-api \
  --version "$(git rev-parse HEAD)" \
  --to-environment production \
  --broker-base-url="$PACT_BROKER_URL" \
  --broker-token="$PACT_BROKER_TOKEN" \
  --retry-while-unknown=6 \
  --retry-interval=10
|| { echo "can-i-deploy blocked this deploy"; exit 1; }
```

The `--retry-while-unknown` flags matter in practice: if a consumer's provider-verification webhook hasn't finished running yet, the answer is `UNKNOWN` rather than `PASS`/`FAIL`, and blind-failing on `UNKNOWN` produces flaky, annoying blocks. Retrying for a minute or two covers the normal case where verification is still in flight.

## Produce the artifact

Two coupled artifacts: the broker configuration itself, and a representative CI pipeline stage that calls it. Below is a condensed but complete example for a GitHub Actions pipeline deploying `orders-api`.

**Broker-side: environment and webhook setup (one-time, via CLI or Terraform-style config)**

```bash
# define the environments the broker knows about
pact-broker create-environment --name staging --no-production
pact-broker create-environment --name production --production

# create the webhook shown above (do this once per consumer/provider pair,
# or use a "any consumer of orders-api" wildcard webhook)
pact-broker create-webhook \
  'https://circleci.com/api/v2/project/gh/acme/orders-api/pipeline' \
  --provider orders-api \
  --header "Circle-Token: ${PROVIDER_CI_TOKEN}" \
  --request POST \
  --data '{"branch":"main","parameters":{"run_provider_verification":true}}' \
  --contract-content-changed
```

**CI-side: `.github/workflows/deploy.yml` (relevant stages only)**

```yaml
name: deploy-orders-api

on:
  push:
    branches: [main]

jobs:
  provider-verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: Run provider verification against broker-held contracts
        run: |
          npm run test:pact-verify -- \
            --provider-base-url=http://localhost:4000 \
            --broker-url=$PACT_BROKER_URL \
            --publish-verification-results \
            --provider-app-version=$GITHUB_SHA
        env:
          PACT_BROKER_URL: ${{ secrets.PACT_BROKER_URL }}
          PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}

  can-i-deploy-staging:
    needs: provider-verify
    runs-on: ubuntu-latest
    steps:
      - uses: pactflow/actions/can-i-deploy@v2
        with:
          pacticipant: orders-api
          version: ${{ github.sha }}
          to-environment: staging
          broker-base-url: ${{ secrets.PACT_BROKER_URL }}
          broker-token: ${{ secrets.PACT_BROKER_TOKEN }}

  deploy-staging:
    needs: can-i-deploy-staging
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh staging
      - run: |
          pact-broker record-deployment \
            --pacticipant orders-api --version $GITHUB_SHA \
            --environment staging

  can-i-deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: pactflow/actions/can-i-deploy@v2
        with:
          pacticipant: orders-api
          version: ${{ github.sha }}
          to-environment: production
          broker-base-url: ${{ secrets.PACT_BROKER_URL }}
          broker-token: ${{ secrets.PACT_BROKER_TOKEN }}

  deploy-production:
    needs: can-i-deploy-production
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh production
      - run: |
          pact-broker record-deployment \
            --pacticipant orders-api --version $GITHUB_SHA \
            --environment production
```

To prove the artifact actually gates: deliberately break it. Merge a consumer contract change that removes a field `orders-api` still relies on, *skip* running provider verification for it (simulate the CI webhook failing), then run `can-i-deploy --to-environment production`. It should come back `FAIL` or `UNKNOWN` and the `deploy-production` job should never execute. That's the concrete, demonstrable proof this lesson's artifact does its job — a red `can-i-deploy` in a CI log, with the deploy step never firing.

## Pitfalls

- **Version tags that aren't stable identifiers.** Publishing contracts against `latest` or a branch name instead of a git SHA makes the broker's graph meaningless — you can no longer answer "is *this exact* build compatible," only "was *some* build on this branch ever compatible."
- **Forgetting `record-deployment` on rollback.** The broker's picture of "what's live" only reflects reality if every deploy *and* every rollback calls it. A silent rollback leaves the broker thinking a newer, since-reverted version is still live, and `can-i-deploy` starts approving deploys against a version that isn't actually running anymore.
- **Treating the broker as a pact file dump instead of using environments/tags.** Some teams stand up a broker, publish contracts and verification results, and stop there — never calling `can-i-deploy`, never tagging environments. That gets you a nice audit trail and zero deploy safety. The value is entirely in the gate, not the storage.
- **`UNKNOWN` treated as `FAIL` without retry.** If provider verification hasn't finished yet, `can-i-deploy` returns `UNKNOWN`, not `FAIL`. Hard-blocking on `UNKNOWN` without a retry window turns a timing race into a false-positive outage of your deploy pipeline, and teams respond by disabling the gate entirely rather than fixing the retry logic.
- **One broker instance per team.** The entire value proposition is a single source of truth for cross-service compatibility. Multiple brokers per org (one per team, un-federated) recreate exactly the siloed-knowledge problem the broker exists to solve — now you've built infrastructure for a problem you haven't actually solved.
- **No monitoring on the broker itself.** Once `can-i-deploy` is a hard gate, the broker is a single point of failure for *every* deploy across every team using it. If it goes down with no fallback, every pipeline stalls. Decide up front — and document — whether a broker outage fails deploys open or closed, and alert on broker uptime the way you'd alert on the artifact registry.
- **Confusing "verification passed" with "deployed."** A green edge in the broker means the pair *can* be compatible if both are deployed together — it doesn't mean either side has actually shipped. Some teams read a passing verification as "we're done," skip the deploy-time `can-i-deploy` check, and deploy anyway against a different live version than what was verified.

## Terms used

- **Broker** — the coordination service (self-hosted Pact Broker, Pactflow, or equivalent) that stores contracts, verification results, and deployment/environment tags, and answers compatibility queries.
- **Verification result** — the pass/fail outcome of running a specific consumer contract against a specific provider version, published back to the broker (see [L06](./L06-provider-verification.md)).
- **Environment tag / deployment record** — a broker record stating "version X of service Y is currently deployed in environment E," created via `record-deployment`.
- **`can-i-deploy`** — the query (CLI command or CI action) that checks, for a candidate version deploying to a target environment, whether it's verified-compatible with every currently-tagged version of its consumers/providers in that environment.
- **Webhook (broker)** — an HTTP callback the broker fires on events (e.g., "contract content changed") to trigger the provider's CI pipeline automatically, closing the loop between "consumer published a new contract" and "provider verified against it."
- **Pending pacts** — contracts from branches not yet merged to main, marked so their failure doesn't block the provider's deploy pipeline while still surfacing the result (see [L06](./L06-provider-verification.md)).
- **`UNKNOWN` (can-i-deploy status)** — the state when no verification result yet exists for a version pair, distinct from `FAIL`; usually resolved by retrying while a verification job is still in flight.

## Going deeper

- Pact Broker documentation, `can-i-deploy` and deployment/release support: https://docs.pact.io/pact_broker/can_i_deploy — the canonical reference for every flag used above.
- Pactflow's "Independent Deployability" explainer connects this lesson back to the [L03](./L03-compatibility-two-directions-deploy-order.md) compatibility-direction discussion and is worth reading once the mechanics here are solid.
- For the org-scale version of this — many providers, many consumers, mandatory gates as policy rather than one team's setup — see [L10](./L10-org-wide-contract-governance.md).
- Compare the broker's coordination role to how [cicd-pipelines](../../cicd-pipelines/_index.md) and [release-management](../../release-management/_index.md) guides handle deployment gating generally (feature flags, canary analysis, manual approval gates) — `can-i-deploy` is a domain-specific instance of the same "don't deploy on faith" principle applied specifically to service compatibility.
- If your architecture includes async messaging, the broker/can-i-deploy pattern extends — with real differences — to event contracts; see [L09](./L09-contracts-beyond-request-response.md) before assuming the same webhook/gate wiring applies unchanged to a schema registry.
