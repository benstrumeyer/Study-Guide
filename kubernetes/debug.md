---
title: "Kubernetes — Container Orchestration: Debugging at Staff Level"
tags: [kubernetes, k8s, containers, orchestration, devops, study-guide, debugging]
---

# Kubernetes: Debugging at Staff Level

> Debugging a cluster is debugging a control loop you can't pause — the fault is almost never where the symptom appears, evidence garbage-collects in an hour, and the fastest path to resolution usually starts by stopping the debugging and stabilizing first.

The hard truth about Kubernetes debugging is that the platform is a distributed reconciliation engine, and a distributed reconciliation engine fails *indirectly*. The user sees a 503; the cause is a readiness probe timeout on Pods that only landed on one node because a taint pushed them there because a node ran out of memory because a HorizontalPodAutoscaler chased a bad request value. Every layer looks healthy in isolation. Staff-level debugging here is not knowing more commands — it's having an ordered method that resists the two failure modes junior operators fall into: fixing the symptom's layer instead of the fault's layer, and root-causing at length while users bleed.

---

## How this layer fails

Kubernetes has a characteristic *shape* of failure, and naming it is half the battle. These are the modes you'll actually meet, distinct from generic application bugs:

- **Scheduling failures — the Pod that never runs.** `Pending` forever because no node satisfies the Pod's requests, an untolerated taint repels it, node/pod affinity can't be satisfied, or a volume can't bind. The app is blameless; the placement math didn't work out. This is the single most common "why isn't it working" and it's entirely a control-plane story.
- **Probe-induced failures — the cluster killing or hiding a healthy app.** A liveness probe too aggressive for a slow app produces a self-inflicted `CrashLoopBackOff` restart loop. A missing or wrong readiness probe either sends traffic to Pods that can't serve (intermittent errors) or holds every Pod out of rotation (total outage with all Pods "Running"). The app is fine; the health contract is wrong.
- **Resource-governance failures — throttling, OOMKills, and eviction.** A container pinned at its CPU limit is silently throttled and slow — no crash, no error, just latency. A container that crosses its memory limit is `OOMKilled` (exit 137) and restarts. Under node pressure, low-QoS Pods are `Evicted`. All three trace back to requests/limits that don't match reality.
- **Networking and discovery failures — the Service that goes nowhere.** A Service with an empty endpoint list because its selector doesn't match any *ready* Pod. Cluster DNS resolution failing. A NetworkPolicy silently dropping traffic that "should" work. An Ingress object with no controller behind it, sitting inert. The connectivity looks configured and still fails.
- **Config and identity failures — the mount that isn't what you think.** A ConfigMap or Secret key name that doesn't match what the app reads, so the app boots with defaults or empty values. A ServiceAccount without the RBAC it needs, so the workload's API calls are forbidden. A Secret assumed encrypted that was only base64-encoded. The YAML applied cleanly; the *contents* are wrong.
- **Rollout failures — the deploy that stalls or ships broken.** A new revision whose Pods never pass readiness, stalling the rollout (the good case — it caught the problem). Or a Deployment with no readiness probe rolling broken Pods to everyone at once (the bad case — nothing gated it). Plus the update that succeeds at the Pod level but breaks the system via a migration or external side effect.
- **Node-level failures — the machine, not the workload.** A node gone `NotReady`, under memory/disk/PID pressure, with a full disk or a wedged kubelet or container runtime. One sick node makes every Pod on it look individually broken, fragmenting one root cause into a dozen false leads.

---

## The triage sequence

The first fifteen minutes decide whether you resolve this in twenty or ninety. Work outside-in, from the blunt sweep to the sharp autopsy, because each step tells you which layer the *next* step belongs in.

1. **Sweep object state first (`get`, wide, across the namespace).** Before you dig into anything, get the shape of the blast radius. Is it one Pod or all of them? One node or the whole fleet? One Service or many? Restart counts and ages separate a fast crash loop from a slow leak. You look here first because *scope determines strategy* — one broken Pod is a Pod problem; every Pod on node-3 broken is a node problem, and you'd waste the whole incident debugging the Pod.
2. **Autopsy the worst single object (`describe`, read the Events).** Pick the most-broken object the sweep found and read its events bottom-up. This is second because it converts a phase (`Pending`, `CrashLoopBackOff`) into a *reason* (`FailedScheduling: insufficient memory`, `Unhealthy: liveness probe failed`, `OOMKilled`). The reason names the layer. You do not theorize before you've read the events — they usually just tell you.
3. **Get the app's own account (`logs`, and `--previous` if it's crashing).** Third, because now you know whether the fault is Kubernetes-side (scheduling, probes, resources — you're done reading logs) or app-side (the events say the container exited non-zero and you need to know why). For a crash loop, `--previous` is the only source that survived the death. If the events already pinned it to a scheduling or resource cause, you may skip this entirely.
4. **Correlate in time if scope is wide (`get events`, sorted).** If step 1 showed multiple objects failing, a chronological, cross-object event stream reveals the single upstream action — a node going NotReady, an eviction storm, a scale event — that per-object autopsies made look like many separate bugs. This is why order matters: doing this *before* the sweep would drown you; doing it *after* you know the scope makes it surgical.

The through-line: **scope → reason → source → correlation.** You never skip to logs or theories before you know how big the fire is and what the cluster already told you about it.

---

## Localizing the fault

The search space in a cluster is layered — pod, controller, service, scheduler, node, control plane — and localization is about cutting that stack in half with one decisive test rather than crawling it a rung at a time.

- **Split app-layer from platform-layer with one exec.** The sharpest cut in cluster debugging: `exec` into the Pod and test the thing from *inside*. If the app can resolve its dependency's DNS and open the connection from within its own Pod, the platform networking is fine and the bug is in the app or its config — you've eliminated half the stack. If it can't, the app is blameless and you're now hunting Service selectors, endpoints, DNS, or NetworkPolicy. One command, half the space gone.
- **Split Service from Pods by reading endpoints.** When a Service fails, `get endpoints` is a binary fork. Empty list → the problem is *upstream* of networking entirely: no Pod is ready, so it's a selector mismatch or a readiness failure, and you go debug Pods. Populated list → the Pods are fine and ready, so the problem is *downstream*: DNS, policy, or the client. You never have to guess which side of the Service the fault is on.
- **Split Pod from node by pivoting on placement.** Take the failing Pods from your `get -o wide` and ask: are they all on one node? If yes, `describe node` that machine — pressure conditions, taints, allocatable exhaustion — and you've collapsed a dozen Pod investigations into one node investigation. If they're spread evenly across nodes, the node is exonerated and the fault is in the workload definition itself.
- **Split "my change" from "the world changed" by revision and time.** Line up the incident's start time against `rollout history` and the sorted event stream. If the degradation begins at a rollout's timestamp, bisect *there* — compare the new revision's template against the previous good one, field by field. If nothing deployed near the start time, stop looking at your Deployment and look at the environment: a node, a dependency, a cert, a quota.
- **Split config from code with a from-inside check.** When an app misbehaves on boot, `exec` in and read the actual env vars and the actual contents of mounted Secret/ConfigMap files. If what the process can see differs from what the YAML says, it's a config/mount/key-name bug and you never need to touch the code. If the config is correct at the point of consumption, it's the code.

---

## The hard bugs

Every domain has its nightmares — the bugs that resist the ordered method and need a specific corner. These are Kubernetes'.

- **The self-inflicted CrashLoopBackOff (probe, not app).** The classic heisenbug: the app is completely healthy but a liveness probe with too short a timeout or too few retries kills it during a slow moment — GC pause, cold cache, a heavy first request — and the restart makes the *next* startup slower, which trips the probe again. It looks exactly like an app crash. **Corner it** by reading `--previous` logs (if the app exited cleanly with no error, suspect the probe immediately), checking the exit reason in `describe` (probe kills look different from app panics), and testing the probe endpoint by hand via `exec` while the app is under load. The fix is loosening the liveness timing or adding a startup probe — *not* touching the app.
- **The empty-endpoints outage where everything says "Running."** Every Pod is `Running`, the Deployment is happy, and the Service serves nothing — because "Running" is not "Ready," and a Service only routes to *ready* endpoints. A readiness probe pointing at the wrong path/port, or a selector that doesn't match the Pod labels, produces a total outage in which every object looks green. **Corner it** by making `get endpoints` a reflex the instant a Service fails: an empty list here, next to a wall of `Running` Pods, is the unmistakable signature, and it points you straight at readiness or the selector instead of down a networking rabbit hole.
- **The node-pressure cascade masquerading as many bugs.** One node runs low on memory; the kubelet starts evicting its lowest-QoS Pods; those Pods reschedule onto other nodes, spiking *their* pressure; readiness flaps as things move; and now half a dozen Services look independently sick. **Corner it** by resisting the per-object view — sort events by time and watch for the *first* `Evicted`/`NodePressure`/`NotReady` event, then `describe` that node. The cascade always has a single origin node and a single first event; find them and the dozen symptoms collapse into one fix.
- **The intermittent failure from a partial rollout or one bad replica.** Requests fail roughly one time in N because one replica out of N is broken — a Pod that came up on a bad node, missed a config, or is the sole survivor of a half-finished rollout. Averages and single-Pod logs hide it because most Pods are fine. **Corner it** by tailing *all* replicas together by label selector with per-Pod prefixes, so the one misbehaving replica stands out against its healthy siblings, and by checking whether a rollout is stuck mid-way (old and new revision Pods coexisting) via `rollout status` and `get` on the ReplicaSets.
- **The rollback that didn't actually roll back.** The deploy broke the system, you `rollout undo`, the Pods revert to the old image — and the incident continues, because the bad version already ran a database migration, drained a queue, or mutated external state that reverting the Pod template does nothing to restore. **Corner it** by separating "the workload is back on the old version" (which undo guarantees) from "the system is back to the old behavior" (which it does not). The instant a rollback doesn't fix things, stop trusting the Deployment as the boundary and hunt the external side effect the old version left behind.

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confidently debugging the wrong layer.

- **`ImagePullBackOff` looks like a broken image; it's usually access or a typo.** The image is fine far more often than not — the real cause is a misspelled tag, a private registry with a missing or wrong imagePullSecret, or a rate-limited registry. Don't go rebuild the image; read the describe event, which names the actual pull error.
- **"All Pods are Running" is taken as "the app is healthy."** `Running` is a lifecycle phase, not a health verdict. Pods can be `Running` and failing readiness, throttled to uselessness, or serving errors. Never let a green `get pods` end an investigation — check readiness and endpoints.
- **`OOMKilled` gets blamed on a memory leak; often it's a limit set too low.** Exit 137 sends everyone hunting a leak, but frequently the app's normal working set simply exceeds a limit someone guessed. Read `top` and the actual usage curve before you assume the code is wrong — the fix may be a correct limit, not a code change.
- **A Service "not working" is assumed to be a networking problem.** Most Service failures are *not* network faults — they're empty endpoints from a bad selector or failing readiness, i.e. an upstream Pod/label problem wearing a networking costume. Check endpoints before you touch DNS, kube-proxy, or NetworkPolicy.
- **The Ingress "doesn't route," so people debug the rules.** An Ingress object is inert declarative intent; if no Ingress controller is installed and running, the rules do nothing no matter how correct they are. First confirm a controller exists — many first-Ingress failures are a missing controller, not a bad rule.
- **The most-recently-deployed service gets blamed for a shared-layer outage.** When a cluster-wide dependency (DNS, a node, an admission webhook, a cert) breaks, the team that deployed last assumes it's their change. Check the timeline and scope first: a failure hitting many unrelated Services at once is almost never any single team's deploy.

---

## When to stop debugging

The senior instinct that most separates staff from mid-level here is knowing that *root cause is not the goal during an incident — restored service is.* Kubernetes makes stabilizing cheap, which changes the math on when to stop investigating.

**Stop and stabilize when the clock, not the mystery, is the priority.** If users are impaired and a safe reversal exists, take it before you understand the bug. Concretely: if the incident began at a deploy, `rollout undo` first and diagnose the reverted-to-good version at leisure. If a single node is the origin of a cascade, cordon it (stop new Pods scheduling there) and drain it so its Pods reschedule onto healthy machines — you've removed the fault without knowing precisely why the node went bad. If an autoscaler or a bad config is thrashing, pin the replica count or revert the config to a known-good value. The judgment call is simple: *do you have a safe, fast lever that ends user pain?* If yes, pull it now; curiosity waits.

**But preserve evidence while you stabilize, because Kubernetes destroys it by default.** This is the part that separates a clean mitigation from one that erases its own cause. Before you undo a rollout or drain a node — both of which *delete Pods* — capture the evidence those Pods hold: pull the `--previous` and current logs of the failing Pods, `describe` them and the node to snapshot their events and conditions while events still exist (remember the ~one-hour GC window), and `get -o yaml` the broken objects to freeze their full status. When draining a node, cordon it *first* and grab its `describe` output before the drain scatters the evidence. A staff engineer rolls back and *then* still has everything needed for the post-incident root-cause — because they spent ninety seconds saving the wreckage before clearing the road.

**And know when to keep going.** If there's no safe lever — the fault predates any deploy, or a rollback would make things worse via external side effects — then stabilizing *is* root-causing, and you stay in the ordered method until you find the layer to intervene on. The skill is telling the two situations apart quickly, not defaulting to either.

---

## See also

- [Tools](./tools.md) — the instruments this playbook wields, each with its blind spot
- [Concepts ladder](./concepts.md) — the ten-rung model the failures above map onto
- [L06: health probes and self-healing](./lessons/L06-health-probes-and-self-healing.md) — the probe failures that cause the hardest bugs here
- [L09: rbac, security context, and the operational model](./lessons/L09-rbac-security-context-operational-model.md) — reading Pod phases and events as a system
- [Incident Response](../incident-response/_index.md) — the mitigate-first discipline this section leans on
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — evidence, blast radius, and stabilization as practice
- [Docker](../docker/_index.md) — the container layer beneath every Pod failure
