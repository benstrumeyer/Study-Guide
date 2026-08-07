# Immutable Infrastructure and Managed-Services-First
> Stop patching servers and stop running your own database — replace instances wholesale, and pay someone else to run the plumbing you don't differentiate on.

**Tier:** 8/10 - Advanced | **Lesson handle:** `immutable-infra-and-managed-services`

## Intuition

Picture two ways of keeping a car running forever. Method one: every time something's wrong, you pop the hood, find the part, fix it in place, and drive off. Over years the car accumulates a history nobody remembers — that gasket was replaced in a hurry at 2am three years ago, this wire was rerouted around a short that was never properly diagnosed. Nobody, including you, can fully explain why the car currently runs. Method two: the car is disposable. When something's wrong, you don't open the hood — you drive a new car off the lot, built from the same blueprint, and the old one goes to the junkyard. The blueprint is the only thing that matters, and the blueprint is version-controlled.

That's the difference between mutable and immutable infrastructure. Mutable infrastructure is servers you SSH into and change — `apt upgrade`, hand-edited config files, a patch applied at 2am that nobody wrote down. Immutable infrastructure is servers you never change after they're born — when something needs to be different, you build a new image or container from the blueprint, boot new instances from it, and kill the old ones. You already met the disposability half of this idea in Lesson 3 (cattle, not pets); this lesson is about applying that same discipline to the *build and deploy* step, not just the runtime step.

The second half of this lesson is a different but related instinct: stop building things nobody's paying you to build. Every cloud-native system needs a database, a message queue, a load balancer, a certificate authority, log aggregation, DNS. None of that is what makes your product valuable — your product's value is in the code that's unique to your business. The undifferentiated heavy lifting — Amazon's own phrase for this — is exactly the stuff that's tedious, has been solved a thousand times, and is genuinely hard to run well at 2am when it breaks. Managed-services-first means: assume you will *buy* that piece from a cloud provider unless you have a specific, articulable reason not to.

Both halves point the same direction: stop spending scarce engineering attention on infrastructure that isn't your differentiator, and stop trusting infrastructure state that only exists in someone's memory or an in-place patch history.

## What's actually happening

### Immutable infrastructure

In the mutable model, a server is provisioned once and then lives for years, accumulating configuration changes: OS patches, dependency upgrades, manually-tweaked config files, one-off fixes applied under pressure. This is called **configuration drift** — the running state of the server silently diverges from whatever's written down (if anything is written down at all). Two servers that were provisioned identically six months ago are, today, subtly different, and nobody can tell you exactly how without diffing them. When something breaks, debugging means logging into the specific broken box and archaeologically reconstructing what's different about it — the "pet" problem from Lesson 3, but specifically about *how it got that way*, not just what happens to it.

Immutable infrastructure inverts this. The unit of change is not "log into server X and edit a file" — it's "build a new image from source, deploy new instances from that image, delete the old instances." Nothing running is ever patched in place. If you need to bump a library version or change a config default, you change the source — the Dockerfile, the machine image definition, the Terraform module — rebuild, and replace. The old instance is never touched again; it's terminated.

This has a chain of consequences that make it worth the friction:

- **Every deployed instance is reproducible.** Given the same image/commit, you can always produce an identical instance. There's no "well it works on that one box" mystery, because there is no meaningful difference between boxes.
- **Rollback is just redeploying the previous image.** No mutable rollback story ("run these reverse migrations, undo these patches in the right order") — you point the orchestrator at the last known-good image and it recreates instances from it.
- **Drift is structurally impossible**, because nothing is ever mutated after birth. The only way state changes is a new build.
- **It forces you to externalize state** (Lesson 3) and **externalize config** (Lesson 4) — because if an instance can be killed and replaced at any second, nothing important can live only inside it.

The container (Lesson 5) is what makes immutable infrastructure practical at the process level — an image is immutable by construction, and "replace the container" is cheap and fast. But the same principle applies one layer down, to the VM or node itself: cloud providers let you build a machine image (an AMI, in AWS terms, or equivalent) and replace whole VMs the same way you replace containers. Immutability is a discipline that applies at every layer of the stack, not a container-specific trick.

> **Common misconception:** "Immutable infrastructure just means using containers." Containers make immutability easy to practice, but the *discipline* is what matters — you can run mutable, hand-patched containers (someone `docker exec`s into a running container and edits a file — this defeats the entire point) or you can run immutable VMs (rebuild the whole machine image and replace it, no container in sight). The technology doesn't guarantee the discipline.

### Managed-services-first

The second half of this lesson is an economic and attentional argument, not a technical one. Every piece of infrastructure you run yourself costs you three things: the time to build it, the time to operate it (patching, scaling, backing it up, handling its failure modes), and the on-call attention it demands when it breaks — usually at the worst time. None of that spend shows up in your product. A customer doesn't care whether your Postgres instance is self-hosted on a VM you patch by hand or a managed database service — they care whether their data is safe and the app is fast.

"Undifferentiated heavy lifting" is the plumbing every company of your kind needs and that a specialist provider can run better than you can, because running it well *is their whole product*: managed relational and NoSQL databases, managed message queues, managed Kubernetes control planes, managed certificate issuance and rotation, managed DNS, managed object storage, managed log/metric aggregation. These are commodity capabilities — nobody wins a market because their internal Kafka cluster is slightly better-run than a competitor's managed queue.

The managed-services-first posture says: default to buying these, and require a specific justification to build one yourself. Legitimate justifications exist — data residency requirements a provider can't meet, a cost profile at extreme scale where self-hosting is cheaper, a latency requirement a managed service's architecture can't hit, or genuinely being in the business of running that infrastructure (a database vendor self-hosts its own database, obviously). But "we think we could run it better" or "it seems more fun to build" are not, by themselves, good enough reasons — they're usually a sign of solving an interesting problem instead of the customer's problem.

This connects directly to immutable infrastructure: a managed database is, from your side, a *black box you never patch*. You don't SSH into it, you don't apply OS updates to it, you don't manage its failover by hand — the provider handles all of that, and what you interact with is a stable API surface and a connection string pulled from externalized config (Lesson 4). Managed-services-first is immutability applied to entire categories of infrastructure, not just your own application instances.

```mermaid
flowchart TD
    A["New requirement: need a message queue"] --> B{"Is this our\ncore differentiator?"}
    B -->|No, it's plumbing| C{"Does a managed\nservice meet our\nconstraints?"}
    B -->|Yes, it's our product| F["Build and own it —\nthis is where we compete"]
    C -->|Yes| D["Buy the managed service.\nWe never patch it,\nnever SSH into it."]
    C -->|No: cost, residency,\nlatency, or scale forces it| E["Self-host —\nbut document WHY,\nrevisit as scale/cost changes"]
```
**Default to buying undifferentiated infrastructure; self-hosting needs a stated, specific reason.**

### How the two ideas compose in a deploy

Put together, a cloud-native deploy looks like this: source changes, a build pipeline produces a new immutable image, the orchestrator (Lesson 5) replaces running instances with instances from that image using health/readiness probes (Lesson 6) to gate the rollout, and the whole time your application is talking to managed backing services (database, queue, cache) that you never touch directly — only their connection details, injected as externalized config.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CI as Build pipeline
    participant Reg as Image registry
    participant Orch as Orchestrator
    participant Old as Old instances
    participant New as New instances
    participant Mgd as Managed DB/queue

    Dev->>CI: push source change
    CI->>CI: build new immutable image
    CI->>Reg: push tagged image
    CI->>Orch: trigger rollout
    Orch->>New: create instances from new image
    New->>Mgd: connect via externalized config
    Orch->>New: wait for readiness probe pass
    Orch->>Old: terminate (drain first)
    Note over Old: never patched in place —\nonly ever replaced
```
**Nothing running is ever edited — only replaced, and the backing services are never yours to patch.**

## The workflow (copy this)

This is the mental checklist to run whenever you're about to make an infrastructure change, at any scale:

1. **Never SSH in to fix it.** If your instinct on seeing a broken instance is "let me log in and see what's wrong," stop. Look at logs/metrics/traces (Lesson 9) from outside, fix the source, and redeploy. If you genuinely cannot diagnose a fleet-wide issue without shelling into a live box, that's a signal your observability is incomplete, not a reason to make an exception.
2. **Every change goes through source, not through the running system.** Config, image contents, infrastructure topology — all defined in files (Dockerfile, Terraform/IaC, Helm charts) that get reviewed and versioned like code. If it's not in source control, it doesn't exist as far as the next deploy is concerned.
3. **Roll forward and roll back by replacing images, not by patching them.** A bad deploy is undone by redeploying the previous tagged image, never by hotfixing the current one in place.
4. **Before building any piece of infrastructure, ask: is this our differentiator?** If the honest answer is no — it's a database, a queue, a cert store, a log pipeline — look for a managed offering first. Write down the reason if you choose to self-host anyway, because that reason should be revisited as the company's scale and cost profile change.
5. **Treat "buy" as the default and "build" as the exception that needs a paragraph of justification**, not the reverse.

## Produce the artifact

Take one piece of infrastructure your project currently runs (or would need to run) — a database, a queue, a cache, anything that isn't your core product logic — and write a short decision doc, no more than half a page:

- **What it is** and what it's for.
- **Who currently patches/upgrades/backs it up** (or who would, if hypothetical).
- **Is there a managed equivalent?** Name it if you know one, or note "unknown, needs research" if not.
- **Decision: buy or build**, with the specific reason. If "build," the reason must be concrete (cost at our scale, a compliance constraint, a latency number) — "we might need control later" is not a concrete reason.

Then, separately, take one component of your deploy process and describe in one paragraph how you'd know if it were *not* immutable — what would someone have to do (an SSH session, a manual `apt` command, an in-place file edit) that would violate the discipline, and what you'd change about the pipeline to make that action impossible rather than just discouraged.

## Pitfalls

- **Treating "we use Docker" as proof of immutability.** A container someone `exec`s into and patches live is a pet wearing a container costume. The discipline is about the *process* (never mutate running instances), not the packaging format.
- **Self-hosting out of curiosity or resume-building, not necessity.** Running your own Kafka cluster because it's an interesting problem is a legitimate hobby and a bad default for a team that's supposed to be shipping product features.
- **"Buy" decisions made once and never revisited.** A managed service that made sense at your current scale might become genuinely worth self-hosting at 100x the traffic — and a self-hosted system that made sense at extreme scale might become an unjustifiable maintenance burden if you shrink. The decision doc from the artifact section should get revisited, not filed away forever.
- **Confusing "managed" with "zero operational responsibility."** You still own capacity planning, access control, backup verification, and cost — the provider owns patching the underlying software and hardware failure. Buying the service doesn't mean you stop thinking about it.
- **Forgetting that immutability requires externalized state and config first.** You cannot practice immutable infrastructure on an instance that holds local session data or has config baked into its filesystem — Lessons 3 and 4 are prerequisites, not optional extras, for this lesson to work.
- **Rebuilding the image for a one-line config tweak instead of using externalized config.** If a change should have been an environment variable (Lesson 4), don't rebuild and redeploy the whole image for it — that's using immutability as a sledgehammer where config injection was the right tool.

## Terms used

- **Immutable infrastructure** — a model where running instances are never modified after creation; changes happen by building a new image and replacing instances, never by patching in place.
- **Configuration drift** — the gradual, undocumented divergence of a running server's actual state from its intended/original configuration, caused by ad hoc in-place changes.
- **Undifferentiated heavy lifting** — infrastructure work (databases, queues, DNS, certs, etc.) that's necessary but doesn't distinguish your product from a competitor's, and is generally better bought from a specialist provider than built in-house.
- **Managed service** — a piece of infrastructure a cloud provider operates on your behalf (patching, scaling, failover), exposed to you as an API or connection endpoint rather than a machine you administer.
- **Machine image** — a frozen, bootable snapshot of an OS plus installed software (e.g., an AWS AMI) used to create new VM instances identically and repeatedly.
- **Infrastructure as Code (IaC)** — defining infrastructure topology (networks, instances, managed services) in versioned source files (e.g., Terraform, CloudFormation) rather than through manual console clicks or ad hoc commands.
- **Drain** — the process of letting an instance finish in-flight work and stop accepting new work before it's terminated, referenced here and covered fully in Lesson 6.

## Going deeper

- The Twelve-Factor App's build/release/run separation (Lesson 2) is the conceptual ancestor of immutable infrastructure applied to deploys — a build is immutable, only the release changes.
- AWS's own materials describe "undifferentiated heavy lifting" as a founding rationale for cloud services generally — it's worth reading how a provider frames the pitch, critically, since they obviously benefit from you buying.
- Martin Fowler and Kief Morris (author of *Infrastructure as Code*) have written extensively on immutable infrastructure as a discipline distinct from any specific tool.
- Lesson 9 (Observability Built In) is the other half of "never SSH in" — you can only give up shelling into boxes if you've built the ability to diagnose them from the outside.
- Lesson 10 will revisit managed-services-first from the other direction: when the CNCF stack of self-hosted, build-it-yourself tooling is *overkill* even when you could self-host it well.

## Check yourself

1. Why is "we use containers" not sufficient evidence that a team is practicing immutable infrastructure?
2. What's the difference between rollback in a mutable-infrastructure world versus an immutable-infrastructure world?
3. Give an example of a legitimate reason to self-host a piece of infrastructure instead of buying a managed version, and an example of an illegitimate one.
4. Why does immutable infrastructure depend on the ideas from Lessons 3 and 4 (statelessness, externalized config) already being in place?
5. What does "undifferentiated heavy lifting" mean, and why is it a useful lens for deciding what to build versus buy?

<details>
<summary>Answers</summary>

1. Containers make immutability *easy to practice* but don't guarantee it — someone can still `exec` into a running container and hand-edit it, which is the same drift problem in a different package. The discipline is about never mutating running instances, regardless of format.
2. In a mutable world, rollback means figuring out and reversing whatever patches/changes were applied in place, often in the wrong order or incompletely. In an immutable world, rollback is simply redeploying the previous known-good image — a clean, repeatable operation.
3. Legitimate: a specific data-residency law the managed provider's regions can't satisfy, or a documented cost analysis showing self-hosting is cheaper at your actual scale. Illegitimate: "it seems more fun to build" or "we might want more control someday" with no concrete constraint driving it.
4. Because an instance can be killed and replaced at any moment under immutability, nothing important can live only on that instance — if state or config were baked in locally, replacing the instance would lose or reset it. Externalized state and config are what make replacement safe.
5. It's infrastructure that's necessary for your product to run but doesn't differentiate you from a competitor (databases, queues, DNS, certs). It's useful because it reframes "should we build this?" as "does building this make our product better for the customer?" — and for commodity plumbing, the honest answer is usually no.

</details>

## TL;DR

Immutable infrastructure means you never patch a running instance — you rebuild from source and replace it, so drift is structurally impossible and rollback is just redeploying the last good image. Managed-services-first means you default to buying the undifferentiated heavy lifting (databases, queues, DNS, certs) from a specialist provider instead of running it yourself, reserving your engineering attention for what actually makes your product different. Both ideas are the same discipline applied at different layers: stop trusting hand-maintained state, whether it's a server you've been patching for years or a database you've been running yourself for no specific reason.
