# Deploy and Operate: Runtime, Pipeline, Observability

> Building a correct, well-tested Mule application is only half the job — the other half is choosing where it runs, how it gets there safely and repeatedly, and how you know it's healthy at three in the morning without reading application logs by hand.

**Tier:** Expert
**Lesson handle:** Take one application and write its full path to production: target (and why), replica sizing approach, how properties and secrets differ per environment, three MUnit tests that would catch a real regression, the Maven command CI runs, two Runtime Manager alerts you'd configure, and which runtime version you're targeting with its support end date.

---

## Intuition

Picture three ways to run a restaurant kitchen.

The first is a food-hall stall: you rent a fully equipped, professionally managed kitchen bay inside a larger building. The landlord handles the walk-in cooler, the fire suppression system, the health inspections, the electrical panel. You bring your recipes and your staff. In exchange for that convenience you accept the landlord's rules: no gas ranges (electric only), no expanding your bay's square footage after signing the lease, and if the building's power grid has a rule against a certain appliance, you don't get to bring it in no matter how much you'd like to. This is CloudHub 2.0 — a managed, opinionated kitchen. You get speed and someone else's operational muscle, and you accept a fixed set of constraints in return.

The second is renting your own commercial kitchen space and installing your own equipment inside a building whose plumbing, electrical and structural bones you don't own but whose interior you control completely — the freezer size, the range brand, the layout. You bought the industrial refrigeration unit yourself and you maintain it. This is Runtime Fabric on your own Kubernetes cluster: you own the orchestration layer, MuleSoft's software runs inside it, and the operational ceiling and floor are both yours.

The third is building a kitchen from bare concrete in your own building, wiring the gas line yourself, choosing every brick. Total control, total responsibility. This is standalone on-premises Mule.

None of these is "correct." The food-hall stall is right for a pop-up that needs to open next week and doesn't need a walk-in the size of a swimming pool. The self-installed kitchen is right for a regional chain with real ops staff and rules — data residency, air-gapped networks — that a shared building can't satisfy. The bare-concrete kitchen is right when regulation or paranoia demands that nothing about the building itself is shared with anyone.

Once the kitchen is chosen, a second, unrelated question appears: how does a new dish get from a chef's notebook to the menu safely? A professional kitchen doesn't let a line cook wing a new recipe straight into dinner service. There's a tasting first (MUnit), an ingredients-and-quantities card that's reviewed before it's cooked at scale (the packaged, versioned artifact), a smaller run in the private dining room before it goes on the public menu (deploy to sandbox, then promote), and a manager watching the pass to know instantly if plates are coming back wrong (Runtime Manager alerts, Anypoint Monitoring). None of that machinery cares which kitchen you rented — it's the same discipline whether you're in the food hall or the bare-concrete room.

And underneath both of those decisions sits a calendar problem every kitchen owner also has: the health code itself gets revised on a schedule, older versions eventually stop being supported, and if you're still operating under a code version whose grace period has expired, that's a risk you chose, knowingly or not. That's the LTS-versus-Edge story — which is where this lesson ends.

---

## What's actually happening

### The deployment fork: three real targets

Mule applications run somewhere, and "somewhere" is a genuine, consequential decision with exactly three current shapes.

**CloudHub 2.0** is MuleSoft's current managed runtime target and the default choice for new applications. It is container/Kubernetes-based under the hood, and two structural changes distinguish it from its predecessor:

- **Private spaces replace VPCs.** Instead of provisioning your own virtual private cloud construct the way CloudHub 1.0 did, you get a private space — a network boundary CloudHub 2.0 manages for you, inside which your applications and their private connectivity live.
- **Replicas with fractional vCore sizing replace workers.** CloudHub 1.0 sized capacity in whole "workers." CloudHub 2.0 sizes capacity in replicas, and those replicas can be sized in fractional vCore increments rather than only whole units — a finer-grained knob for matching capacity to an application's actual load.

CloudHub 2.0 buys convenience, but it is not a superset of CloudHub 1.0's capability — it is a different, more constrained environment, and every one of the following constraints has to be an input to your design, not a surprise discovered in production:

- **No Mule runtime versions before 4.3.0.** If you are carrying an older application forward, that alone can force an upgrade before you can even target CH2.
- **No persistent queues.** CloudHub 1.0's persistent VM queues are gone. If your design leaned on them for durable in-flight messaging, the replacement is **Anypoint MQ** — a managed message queue you integrate explicitly, not an ambient feature of the runtime.
- **No VPC peering or Direct Connect.** Point-to-point private network connections to other clouds or on-prem networks work differently: CH2 uses **transit gateway attachments** instead. This is a real network-topology change, not a renamed setting, and it needs to be designed into any private-connectivity requirement up front.
- **No CloudHub Connector.** If a prior design used the CloudHub Connector to have one Mule application manage or introspect other CloudHub applications, that mechanism isn't available.
- **No custom notifications** in the CloudHub 1.0 sense.
- **No JVM parameter overwriting.** You don't get to hand-tune JVM flags the way you could on a worker you fully controlled.
- **No TLS 1.0.** If a legacy consumer or system genuinely cannot negotiate anything newer, CH2 is not where that application can live.
- **Applications cannot change region after deployment.** Region is a decision you make once, at creation, not a setting you revisit later.
- **Insights is discontinued.** Whatever operational visibility you got from CloudHub 1.0's Insights product, the replacement is **Anypoint Monitoring**, covered below — this is not optional tooling, it is the only place left to look.

None of this means CloudHub 2.0 is a downgrade — the container/Kubernetes foundation, private spaces and fractional replica sizing are real capability gains. It means the constraint list has changed shape, and an architecture ported blindly from CloudHub 1.0 will hit at least one of these on day one. **CloudHub 1.0 still exists.** MuleSoft ships an in-app upgrade tool that helps move applications from CH1 toward CH2, but there is no confirmed end-of-life date for CH1 to plan against — do not treat it as sunsetting on any particular timeline; treat "still exists, upgrade path available" as the whole of what's known.

**Runtime Fabric (RTF)** is the customer-hosted option: you run MuleSoft's software (RTF 3.0.x as of mid-2026) on Kubernetes infrastructure that you own or that your cloud provider manages for you — EKS, AKS, GKE, or self-managed OpenShift. This is the choice when data residency, network isolation, or existing platform-team ownership of Kubernetes makes a MuleSoft-managed environment the wrong fit. One directional signal worth knowing: MuleSoft has stated it is **ceasing investment in the RTF appliance model** — the flavor of RTF that installs directly onto VMs or bare metal rather than onto an existing managed Kubernetes cluster — and steering customers toward managed Kubernetes or self-managed OpenShift instead. No dated end-of-life has been announced for the appliance model; the direction is confirmed, the calendar is not. If you're standing up new RTF infrastructure today, plan for it to live on managed Kubernetes rather than bare metal.

**Standalone on-premises Mule** remains available for the cases that demand it — full physical control, no cloud dependency at all, or environments where neither a MuleSoft-managed nor a customer-managed cloud target is acceptable.

```mermaid
flowchart TD
  A["New application needs a deployment target"] --> B{"Data residency or network isolation<br/>requires customer-owned infrastructure?"}
  B -->|No| C{"Team wants MuleSoft to own<br/>the operational layer?"}
  C -->|Yes| D["CloudHub 2.0"]
  C -->|No| E["Standalone on-prem Mule<br/>(full physical control needed)"]

  B -->|Yes| F{"Existing team already owns<br/>and operates Kubernetes?"}
  F -->|Yes| G["Runtime Fabric on<br/>managed Kubernetes / OpenShift"]
  F -->|No| E

  D --> D1{"Any CH2 constraint blocks this app?<br/>persistent queues, VPC peering,<br/>pre-4.3.0 runtime, TLS 1.0, ..."}
  D1 -->|"Yes, hard blocker"| H["Reconsider target,<br/>or redesign around Anypoint MQ /<br/>transit gateway / runtime upgrade"]
  D1 -->|No| I["Proceed with CloudHub 2.0<br/>size replicas by fractional vCore"]

  G --> G1["Note: MuleSoft is steering away from<br/>the RTF appliance model on VMs/bare metal<br/>toward managed Kubernetes"]
```

**Handle:** For one real or hypothetical application, walk the flowchart honestly. If you land on CloudHub 2.0, name the specific constraint most likely to bite you (persistent queues? a pre-4.3.0 runtime version still in service? a private network peering requirement?) and say what you'd do about it before deployment, not after.

### The control plane: Runtime Manager and Anypoint Monitoring

Whichever target you chose, one thing stays constant: **Runtime Manager** is the control plane. It's where you deploy an application, configure its properties, scale it, restart it, and set alerts — the single console across CloudHub 2.0, Runtime Fabric and (to the extent it's registered) standalone deployments.

**Anypoint Monitoring** is where operational visibility actually lives now that Insights is gone: metrics, logs and traces in one place. A concrete, dated capability worth knowing: **Mule 4.12 added OpenTelemetry metrics to the Direct Telemetry Stream** — which matters directly if your organization already has an observability stack (traces and metrics from other services) built around OpenTelemetry, because it means Mule's telemetry can join that same pipeline rather than living in a MuleSoft-only silo.

The operational habit this section is really teaching: know, for any application you run, which console shows you it's still breathing, and which one tells you why it stopped. If your honest answer is "I'd check the application log," you are one rung below where this lesson expects you to be.

### The pipeline: what separates an engineer from a clicker

Anyone can deploy an application by hand from an IDE once. What separates a repeatable, trustworthy release process from a one-off is a pipeline with four specific pieces.

**MUnit (3.7.x)** is the test framework built for Mule flows specifically. It lets you write flow-level tests where connectors are mocked — you assert that a flow given a particular input produces a particular output and calls the right connectors with the right arguments, without actually hitting the database or the SOAP endpoint. This matters because DataWeave transformations and error-handling branches are exactly the kind of logic that silently breaks under refactoring, and a suite of MUnit tests is what catches that before a human does.

The **Mule Maven Plugin (4.10.x)** is what turns "an application that runs in my IDE" into "an artifact CI can package and deploy." It's invoked from a build pipeline to package the application (bundling flows, DataWeave scripts, and dependencies into a deployable artifact) and, from the same or a later pipeline stage, to deploy that artifact to a target environment.

**Environment-specific properties, with secrets excluded from the artifact.** A single packaged artifact should be able to run correctly in sandbox and in production without being rebuilt — what changes between environments is a properties file, not the code. Values that differ per environment (endpoint URLs, connection pool sizes, feature flags) live in environment-specific property files. Values that are secret (database passwords, API keys, client secrets) get **secure property encryption** applied so the plaintext secret never lives in the artifact or in a properties file that might be committed or archived unencrypted — the encrypted value is safe to ship, and only the runtime holds the key to decrypt it at startup.

**Promotion of one artifact through environments.** The discipline this all serves is: build the deployable artifact exactly once, then promote that same binary from sandbox to a staging-like environment to production, changing only its properties and its attached API Manager policies at each hop. What you tested in sandbox is bit-for-bit what runs in production — the alternative, rebuilding per environment, means you're never entirely sure the thing you tested is the thing that shipped.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant Repo as Git repo
  participant CI as CI pipeline
  participant MUnit as MUnit suite
  participant Mvn as Mule Maven Plugin
  participant Sbx as Sandbox (CloudHub 2.0 / RTF)
  participant AM as API Manager
  participant Prod as Production

  Dev->>Repo: commit flow change plus new MUnit test
  Repo->>CI: trigger pipeline
  CI->>MUnit: run flow tests with mocked connectors
  MUnit-->>CI: pass or fail
  CI->>Mvn: package artifact, mule-maven-plugin
  Mvn-->>CI: versioned deployable artifact
  CI->>Sbx: deploy artifact plus sandbox properties, encrypted secrets
  Note over Sbx: same artifact,<br/>sandbox-specific config only
  CI->>AM: register API instance, attach sandbox policies
  Note over Dev,AM: manual or gated approval before promotion
  CI->>Prod: promote the SAME artifact
  CI->>Prod: apply production properties, encrypted secrets
  CI->>AM: attach production policies, stricter rate limit
  Prod-->>Dev: Runtime Manager alert if health check fails
```

**Handle:** For one application, write the three MUnit tests that would actually catch a real regression — not "the flow runs," but something specific: a DataWeave transformation edge case, an `on-error-continue` branch that must not silently swallow a real failure, a connector call that must receive a particular argument. Then write the Maven command your CI would run to package it, and name one property that must differ between sandbox and production and one secret that must never appear unencrypted in the repo.

### Version and support awareness: the pipeline's calendar problem

Every Mule runtime version has a support clock attached to it, and knowing where you stand on that clock is an operational responsibility, not a footnote.

Mule ships on **two channels**. **LTS (Long-Term Support)** releases roughly once a year, around February, and carries a minimum of 18 months of standard support plus at least 6 more months of extended support — the channel to pick when stability and a long support runway matter more than having the newest capability immediately. **Edge** releases more frequently — up to three times a year — and each Edge release's standard-support window is shorter, running until roughly a month after the *next* Edge release ships, followed by about 3 months of extended support. Edge is the channel for teams that want current capability and can absorb a faster upgrade cadence.

As of August 2026, here is where the channels actually stand: **4.9 is the current LTS** (released February 2025; standard support runs through August 2027, extended through February 2028). **4.12.0 is the newest Edge release** (shipped June 2, 2026), with its latest patch line at 4.12.2. **4.11 is an Edge release from February 2026.** Notably, **no new LTS version shipped in 2026** — the February 2026 release was the 4.11 Edge, not a new LTS — so "the current LTS" is still 4.9, not something newer. And **4.6 LTS's standard support window ends in August 2026** — if an application in your estate is still on 4.6, its standard-support clock is running out right now, and that's exactly the kind of fact that belongs in an operational review, not something discovered when a support ticket gets an unexpected answer.

The version you choose is a real design decision, symmetrical with the deployment-target decision earlier in this lesson: LTS if you want the longest runway before you're forced to act again, Edge if you need a specific recent capability and your team can sustain more frequent upgrades. Either way, knowing your current version's support end date — and not just its version number — is what separates "the app runs" from "the app is a supported, plannable asset."

```mermaid
stateDiagram-v2
  [*] --> Released
  Released --> StandardSupport: GA date
  StandardSupport --> ExtendedSupport: standard support window ends
  ExtendedSupport --> EndOfLife: extended support window ends
  EndOfLife --> [*]

  note right of StandardSupport
    LTS: 18+ months
    Edge: until ~1 month after
    the NEXT Edge release
  end note

  note right of ExtendedSupport
    LTS: 6+ months
    Edge: ~3 months
  end note

  note left of Released
    LTS: ~1 release per year, February
    Edge: up to 3 releases per year
  end note
```

**Handle:** Identify (or hypothesize) the runtime version an application in your estate is actually on. State which channel it's from, whether it's currently in standard or extended support, and — if you know the dates — how much runway is left. If the answer is "I don't know," that's the finding: write down how you'd find out, and who owns tracking it going forward.

---

## The workflow (copy this)

1. **Pick the deployment target from constraints, not defaults.** Walk the CloudHub 2.0 constraint list against your application's real requirements — runtime version floor, persistent-queue usage, private-network topology, TLS floor, region stability. If nothing blocks it, CH2 is the default. If something does, decide explicitly between Runtime Fabric on managed Kubernetes and standalone on-prem, and write down why.
2. **Size capacity in the target's native unit.** CloudHub 2.0: replicas, fractional vCore. Don't reason in "workers" out of habit — that unit belongs to CloudHub 1.0.
3. **Design the properties and secrets split before writing any config.** Decide which values are environment-specific (go in a properties file per environment) and which are secret (get secure property encryption, never land in the artifact or an unencrypted properties file in source control).
4. **Write MUnit tests that target real regressions, not smoke tests.** At minimum: one DataWeave edge case, one error-handling branch (`on-error-continue` vs `on-error-propagate` doing the right thing), and one connector-call assertion (right arguments, right number of calls).
5. **Wire the Maven-driven pipeline to package once, deploy many times.** CI runs the Mule Maven Plugin to produce one versioned artifact. That same artifact is what gets deployed to sandbox and, later, promoted to production — never rebuilt per environment.
6. **Attach environment-appropriate API Manager policies at each promotion hop**, not baked into the code — sandbox can run looser policy, production stricter, on the identical underlying artifact.
7. **Point yourself at Runtime Manager and Anypoint Monitoring before you need them.** Set at least the alerts that would catch a stalled or failing deployment, and confirm you know where OpenTelemetry-based metrics land if your org has an existing observability stack.
8. **Name your runtime channel and know its clock.** LTS or Edge, current version, and — specifically — its standard-support end date. If you don't know it, that's an action item, not an acceptable unknown.

---

## Produce the artifact

Fill this out for one real application. It is the deliverable this lesson's handle asks for.

```
## Deploy & Operate Plan: <Application Name>

### Deployment target
Target:              < CloudHub 2.0 | Runtime Fabric | Standalone on-prem >
Why:                  <One or two sentences tying the choice to a real constraint
                        — data residency, existing K8s ownership, a CH2 blocker, etc.>
CH2 constraint check: <If CH2: confirm none of the following block this app —
                        runtime < 4.3.0, persistent queues, VPC peering/Direct Connect,
                        CloudHub Connector, custom notifications, JVM param overrides,
                        TLS 1.0, cross-region move after deploy. If one DOES block it,
                        say what you're doing instead (e.g. Anypoint MQ, transit gateway).>

### Capacity
Sizing unit:  < replicas, fractional vCore (CH2) | pod/node sizing (RTF) | host spec (on-prem) >
Starting size: <value and reasoning>

### Properties and secrets
Environment-specific properties: <list a few real ones — endpoint URLs, pool sizes, flags>
Secrets (secure property encryption): <list a few — DB password, client secret, API key>
Rule: no secret ever committed unencrypted; no property change requires a rebuild.

### MUnit coverage (three tests that would catch a real regression)
1. <DataWeave transformation edge case>
2. <error-handling branch: propagate vs continue doing the correct thing>
3. <connector call assertion: right arguments, right invocation count>

### CI/CD pipeline
Package command:   <the Mule Maven Plugin goal your CI runs to package>
Deploy command:     <the goal/target used to deploy to sandbox>
Promotion approach: <same artifact promoted sandbox -> production; what changes at each hop
                      — properties, secrets, API Manager policies>

### Runtime Manager alerts (at least two)
1. <e.g. deployment health check failure -> page on-call>
2. <e.g. application restart count exceeds threshold in a rolling window>

### Anypoint Monitoring
What you'd check first on a production incident: <metrics/logs/traces path>
OpenTelemetry: <yes/no — does your org's broader observability stack consume it?>

### Runtime version and support window
Current version: <e.g. 4.9.x LTS | 4.12.x Edge>
Channel:         < LTS | Edge >
Support status:  < standard | extended > support, ending <date, if known>
Action if stale: <e.g. plan upgrade before standard support window closes>
```

---

## Pitfalls

**Pitfall 1: Porting a CloudHub 1.0 design onto CloudHub 2.0 unchanged**
The tell: a deployment fails, or deploys but breaks at runtime, because the design assumed persistent VM queues, VPC peering, or CloudHub Connector usage that simply isn't available on CH2. This is discovered in a deployment window, not a design review, because nobody re-checked the constraint list against an existing architecture.
Fix: before migrating or building new on CH2, walk the full constraint list explicitly against the application's actual dependencies — don't assume CH2 is a drop-in superset of CH1.

**Pitfall 2: Treating "no persistent queues" as "no queues"**
The tell: an application silently loses in-flight messages during a redeploy or scale event because it was relying on CloudHub 1.0-style persistent VM queue behavior that CH2 does not provide.
Fix: any durable queuing need on CloudHub 2.0 goes through Anypoint MQ explicitly — it is a designed-in dependency, not an ambient runtime feature you can lean on implicitly.

**Pitfall 3: Baking secrets into the packaged artifact**
The tell: a security review (or a leaked build artifact) reveals a plaintext database password or API key sitting in a properties file that shipped inside the deployable artifact or got committed to source control.
Fix: apply secure property encryption to every secret before it ever touches a properties file or the artifact. The encrypted value can live safely in the repo and the artifact; only the runtime, with the decryption key, can read it.

**Pitfall 4: Rebuilding the artifact per environment**
The tell: a bug is "fixed" in sandbox but the exact same bug reappears in production, or a config difference between environments produces behavior nobody can explain, because sandbox and production were actually built from slightly different code paths or dependency resolutions rather than the same binary.
Fix: package once, promote the same artifact through every environment, and let only properties and API Manager policy differ per hop. If you find yourself running `mvn package` separately per environment, that's the defect.

**Pitfall 5: MUnit coverage that only proves the happy path**
The tell: test suite is green, coverage percentage looks respectable, and a real production incident still happens because an error-handling branch silently swallowed a failure (`on-error-continue` marking a failed downstream call as success) and nothing in the suite ever exercised that path.
Fix: deliberately write MUnit tests that assert error-handling behavior under mocked failure conditions, not only success-path input/output pairs.

**Pitfall 6: No alerting beyond "someone notices the app is slow"**
The tell: an outage is discovered by a customer complaint or a downstream team, not by Runtime Manager or Anypoint Monitoring, because no alert was ever configured for the failure modes that actually happen — deployment health check failures, restart loops, sustained error rates.
Fix: configure Runtime Manager alerts for the specific failure signatures you can anticipate, and confirm Anypoint Monitoring is where you'd actually look during an incident, not the application log tail.

**Pitfall 7: Not knowing your runtime version's support clock**
The tell: a support request or security question surfaces that the application is running a version whose standard-support window has already closed, and nobody planned the upgrade because nobody was tracking it.
Fix: record the runtime version, its channel (LTS or Edge), and its support end date as a tracked operational fact for every application — not tribal knowledge, not something looked up only when something breaks.

---

## Terms used

- **CloudHub 2.0 (CH2)** — MuleSoft's current managed, container/Kubernetes-based deployment target and the default for new applications; replaces VPCs with private spaces and workers with fractional-vCore replicas, and carries a specific set of feature constraints relative to CloudHub 1.0.
- **CloudHub 1.0 (CH1)** — the prior managed deployment target; still exists, with an in-app upgrade tool toward CH2, and no confirmed end-of-life date.
- **Private space** — the CloudHub 2.0 network boundary construct that replaces the VPC concept from CloudHub 1.0.
- **Replica** — the CloudHub 2.0 unit of deployed capacity, sized in fractional vCore increments, replacing the CloudHub 1.0 "worker."
- **Transit gateway attachment** — the CloudHub 2.0 mechanism for private network connectivity to other clouds or on-prem networks, replacing VPC peering and Direct Connect.
- **Anypoint MQ** — MuleSoft's managed message queue service; the required replacement for durable queuing on CloudHub 2.0, which has no persistent VM queues.
- **Anypoint Monitoring** — the current metrics/logs/traces observability product, replacing the discontinued Insights product; as of Mule 4.12, its Direct Telemetry Stream includes OpenTelemetry metrics.
- **Runtime Fabric (RTF)** — the customer-hosted Kubernetes deployment option; MuleSoft has said it is ceasing investment in the RTF appliance model on VMs/bare metal in favor of managed Kubernetes or self-managed OpenShift.
- **Runtime Manager** — the control plane for deploying, configuring, scaling, restarting and alerting on Mule applications across deployment targets.
- **MUnit** — the Mule-specific test framework for writing flow-level tests with mocked connectors.
- **Mule Maven Plugin** — the Maven plugin used in CI to package a Mule application into a deployable artifact and to drive deployment.
- **Secure property encryption** — encrypting secret configuration values so they can safely live in a properties file or artifact without exposing plaintext, decrypted only by the runtime.
- **Promotion** — deploying the same built artifact through successive environments (e.g., sandbox to production), varying only its properties and attached policies.
- **LTS (Long-Term Support) channel** — the Mule runtime release channel shipping roughly once a year (around February) with a minimum 18-month standard support window plus at least 6 months of extended support.
- **Edge channel** — the Mule runtime release channel shipping up to three times a year, with shorter standard-support windows tied to the next Edge release, followed by roughly 3 months of extended support.
- **Standard support / extended support / end of life** — the successive phases of a runtime version's support lifecycle; standard support is the full-service window, extended support is a longer-tail window with reduced service, and end of life means the version is no longer supported at all.

---

## Going deeper

This lesson deliberately stayed inside confirmed facts. A few things worth actively watching rather than assuming, because they were explicitly not confirmed at the time of writing: whether CloudHub 1.0 has any planned end-of-life date at all (none was found — don't plan around one appearing), the Java/JDK support matrix for the Mule *runtime* itself on 4.9/4.11/4.12 (only Anypoint Studio's own JDK 17 requirement is confirmed, and that is a separate fact from what the runtime supports), and whether a 4.10 release exists as a distinct, dated version — some material references "4.10 and later" without the release-notes index confirming its channel or date, so treat any claim about 4.10 specifically as unverified until you check current release notes yourself.

The durable habit this lesson is trying to install is not "memorize 4.9 is LTS" — that fact will be stale within a year. It's the standing question: for any application you're responsible for, can you state its deployment target and why, its pipeline from commit to production, and its runtime version's support end date, without having to go look any of it up under pressure. That's what separates operating an integration estate from having once deployed something that still happens to be running.

This is also where the ladder's final rung, [L10 — Integration Architecture Judgment](./L10-integration-architecture-judgment.md), picks up: everything in this lesson assumed the application should exist and should be deployed somewhere. L10 is where you learn to question that assumption itself — including, sometimes, concluding that the operationally cheapest answer is not building the thing at all.
