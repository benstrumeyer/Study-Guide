# Railway

> Git-push PaaS that builds your repo into a container and keeps it running as a warm, long-lived process — and, unusually, lets you move that process between regions after the fact. **Concept guide:** [serverless-architecture](../serverless-architecture/_index.md) and [environments](../environments/_index.md) in the study-guides workspace.

## Application Hosting Comparison

| | **Railway** | **Render** | **Fly.io** | **Heroku** | **Vercel** | **Cloud Run** | **ECS Fargate** |
|---|---|---|---|---|---|---|---|
| **Deploy unit: container or function** | **Container** — repo build or Dockerfile | **Container** — native runtime or Dockerfile | **Container image** booted as a Machine (micro-VM) | **Container** — a dyno from a slug or image | **Function** — build output bundled into Vercel Functions | **Container image** | **Container image** in a task definition |
| **Process posture** | Long-running, warm | Long-running | Long-running Machines with autostop/autostart | Long-running dynos | Per-request instances; Fluid compute runs many invocations concurrently on one instance | Per-request; "Cloud Run removes instances that are not processing requests" | Long-running tasks |
| **Scale to zero** | Opt-in "Serverless": inactive after 5 min without outbound packets, sleeps ~5–10 min after last traffic | Free instances only — spin down after 15 min idle, ~1 min to wake | Yes — `fly launch` defaults min machines running to 0; stopped Machines bill no CPU/RAM | Eco dynos only (they sleep); Basic and up never sleep | Yes — "you pay nothing between requests" | Yes — service-level minimum instances default to 0 | No — you run N tasks |
| **Region changeable after deploy** | **Yes, any time** — "without any changes to your domain, private networking, etc." Only volumes force downtime | No — "create a new service or database in the desired region, then migrate your configuration and data" | Per-Machine — Machines are "tied to the region they're created in"; you add and remove them | No — "you must redeploy and set up your apps in the new region. There is no migration option" | Yes — project settings or `vercel.json` `regions`; Hobby 1 region, Pro 5 | Regional resource — "each Cloud Run resource resides in a region" | Fixed to the cluster's AWS Region |
| **Cheapest always-on path** | Hobby **$5/mo including $5 of usage** (Free $0 and a Trial with a $5 one-time grant also exist) | Free instance spins down; paid compute plans start at `0.5c-512mb` | Per-Machine usage | Eco **$5/mo** flat for a 1,000-hour pool (sleeps); **Basic $7/mo** stays up | Usage-based | Usage-based | Usage-based |
| **Billed for** | Resource usage on top of the plan's included usage | Instance plan | Machine CPU/RAM while running | Dyno-months (or Eco dyno-hours) | Active CPU + provisioned memory + invocations | Request-based or instance-based; idle instances still cost under min-instances | Task vCPU and memory |
| **Environments as first-class** | Yes — variables scoped per service **and per environment**; shared variables chosen per environment; PR environments | Per-service | Per-app | Per-app (pipelines) | Preview/production per branch | No — separate services | No — separate services |

Railway's regions: **US West Metal** (California, `us-west2`), **US East Metal** (Virginia, `us-east4-eqdc4a`), **EU West Metal** (Amsterdam, `europe-west4-drams3a`), **Southeast Asia Metal** (Singapore, `asia-southeast1-eqsg3a`).

## PaaS vs IaaS vs CaaS vs FaaS

| | Definition | Example |
|---|---|---|
| **IaaS** | You rent the machine. You own the OS, the runtime, the patching, the scaling policy, and the load balancer. | EC2, GCE, a VPS |
| **CaaS** | You hand over a container image and a resource shape; the platform schedules it. You still own networking, IAM, and the scaling policy. | ECS/Fargate, Kubernetes |
| **PaaS** | You hand over a *repo*; the platform builds the image, injects config, wires a domain, and keeps a process alive. You own the app and the env vars. | **Railway**, Render, Heroku |
| **FaaS** | You hand over *handlers*; the platform instantiates one per request (or per batch of concurrent requests) and tears it down. You own the code, not the process. | Vercel Functions, Lambda, Cloud Functions |
| **Serverless containers** | The hybrid: a container image with FaaS scaling semantics — scales to zero, bills near-per-request, but the unit is still an image you built. | Cloud Run, Fly Machines with autostop, Railway's Serverless mode |

The two questions are independent. "Container or function" decides what you build and what you can run (sockets, background loops, in-process caches). "Warm or per-request" decides your idle bill and your first-request latency. Railway's default is **container + warm**; that combination is the whole reason it feels like a normal server.

## Gotchas & Mental Model Traps

1. **"Pick the region carefully — you can't change it later."** — Everywhere else, mostly true. On Railway, false: "The region of a service can be changed at any time, without any changes to your domain, private networking, etc." The reflex is correct on Render and Heroku, whose docs both say *recreate the app*. Carrying it to Railway costs you nothing but a needless migration project; carrying Railway's assumption to Render costs you a rebuild. The single exception on Railway is a service with an attached **volume** — the volume must migrate, which takes time and takes the service down.
2. **"US West is US West."** — Railway's US West Metal is `us-west2`, in **California**. AWS's (and therefore Neon's) `us-west-2` is **Oregon**; AWS's California region is `us-west-1`. Same-looking name, ~800 miles apart, two different clouds. Co-locate app and database by **city**, not by the string in the dropdown. Nothing errors when you get this wrong — every query just quietly pays an extra round trip.
3. **"Adding a stakeholder to the project is basically read-only."** — A Railway project view shows every environment variable in **plaintext** to any project member. Invite the non-technical stakeholder who just wanted to watch deploy logs and you have handed them the Stripe key, the database URL and the JWT secret, for every environment at once. The mitigation is sealed variables: "When a variable is sealed, its value is provided to builds and deployments but is never visible in the UI nor can it be retrieved via the API." Note the cost — "Sealed variables cannot be un-sealed," they are not copied into PR or duplicated environments, and they are excluded from environment change diffs.
4. **"Serverless mode makes an idle service free."** — Sleep is triggered by *outbound* traffic: "Once a service stops sending packets it is considered inactive after 5 minutes," and in practice a service sleeps 5–10 minutes after its last traffic. A queue poller, a heartbeat, a metrics push, or another service in the project calling it over the private network all keep it awake forever. Railway also notes "slept services still consume a slot."
5. **"Hobby is a $5 cap."** — Hobby is $5/month that *includes* $5 of resource usage. It is an allowance, not a spending ceiling. (Its per-service ceilings are generous: 6 replicas, 48 GB RAM, 48 vCPU, 5 GB of volume storage.)
6. **"A volume is just a disk."** — A volume is the one thing that pins a service in place. Every cheap Railway move — change region, spin a PR environment, duplicate an environment — gets slower or lossier once state lives on a volume. Keep state in a managed database and the service stays disposable.
7. **"Shared variables are global."** — They are chosen *per environment* from Project Settings. That per-environment scoping is the mechanism that makes a prod/staging ladder real rather than a naming convention you hope people respect.

## Common Misconceptions

1. **"Railway is serverless."** — It is the opposite by default. You ship a container that runs as a warm, long-lived process; scale-to-zero is an opt-in mode. If you actually want per-request economics, that is Cloud Run or Vercel Functions, not Railway with a sleep setting.
2. **"Railway vs Vercel is the same decision with a different logo."** — Different deploy *units*, and that changes what you can write. Railway keeps a process alive, so WebSockets, long-running jobs, in-process caches and background workers just work. Vercel bundles your build output into functions: Fluid compute reuses instances and pre-warms them, but you still "pay nothing between requests," and long work has to be reshaped around `waitUntil` and configured max durations.
3. **"Container platforms can't scale to zero; serverless platforms can't stay warm."** — Both axes are free to combine. Cloud Run runs a container image with minimum instances defaulting to 0. Fly runs a container image as a Machine that auto-stops and bills no CPU/RAM while stopped. Fargate runs a container image that never scales to zero. Vercel runs functions but keeps them pre-warmed on production deployments. Ask the two questions separately.
4. **"Cold starts are a serverless problem."** — Render's free instances spin down after 15 minutes and take about a minute to come back. Heroku Eco dynos sleep. Railway's Serverless mode sleeps. Any container platform on a free or idle tier has the same first-request cliff; the word "serverless" is not what causes it.
5. **"Region choice is about user latency."** — For a normal request-per-page app it mostly decides how far your app sits from its **database**. A page issuing eight sequential queries pays the app↔DB hop eight times and the user↔app hop once. Put the service in the region its database lives in — which is exactly why Railway making region mutable matters more than it first sounds.

## Further Reading

1. **[Railway — Regions](https://docs.railway.com/reference/regions)** — the four Metal regions with identifiers, and the "changed at any time" rule plus the volume caveat.
2. **[Railway — Pricing Plans](https://docs.railway.com/reference/pricing/plans)** — Free / Trial / Hobby / Pro / Enterprise, included usage, and per-service resource limits.
3. **[Railway — Variables](https://docs.railway.com/guides/variables)** — service vs shared vs reference variables, environment scoping, and the sealed-variable rules.
4. **[Railway — Serverless (app sleeping)](https://docs.railway.com/reference/app-sleeping)** — the 5-minute inactivity rule, what counts as traffic, and what wakes a service.
5. **[AWS — Available Regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)** — the table proving `us-west-2` is Oregon and `us-west-1` is N. California.
6. **[Render — Regions](https://render.com/docs/regions)** — five regions, and the explicit "no changing region for an existing service" rule.
7. **[Render — Free instance types](https://render.com/docs/free)** — the 15-minute spin-down and roughly one-minute wake.
8. **[Heroku — Dyno Types](https://devcenter.heroku.com/articles/dyno-types)** — Eco $5 flat / 1,000-hour pool, Basic $7, Standard $25–$50, and which dynos sleep.
9. **[Fly.io — Automatically stop and start Machines](https://fly.io/docs/launch/autostop-autostart/)** — scale-to-zero for containers and no CPU/RAM billing while stopped.
10. **[Cloud Run — Minimum instances](https://docs.cloud.google.com/run/docs/configuring/min-instances)** — default 0, keeping instances warm, and what warm costs.
11. **[Vercel — What is Compute?](https://vercel.com/docs/fundamentals/what-is-compute)** — Fluid compute, the servers/serverless/Fluid comparison table, and Active CPU billing.
12. **[AWS — Fargate for Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)** — containers without managing clusters, task definitions, and Fargate Spot.
