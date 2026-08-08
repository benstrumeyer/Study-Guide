# Lesson 7 — Rolling Updates, Rollbacks, and Ingress

> **Deploying is the dangerous part**: Deployments turn the most fragile moment in software operations into a gradual, reversible, readiness-gated operation — and Ingress collapses a thicket of load balancers into one routing layer.

**Tier:** Advanced  ·  **Lesson handle:** A zero-downtime rolling update with tuned `maxSurge`/`maxUnavailable`; a broken-image deploy that stalls on readiness and rolls back cleanly; two Services routed behind one Ingress with host/path rules and TLS, with the Ingress controller confirmed present.

---

## Intuition

Picture a pit crew swapping tires on a race car — while the car is still moving.

That sounds impossible, but it is exactly the mental model for a rolling update. The car is your live service. The tires are your Pods. You never take all four tires off at once (Recreate strategy would do that — full stop, swap, restart). Instead you lift one corner, swap that tire, lower it, confirm it holds the car's weight and grips the track, then move to the next corner. The car slows slightly through the swap but never stops. Drivers never notice a full halt.

The critical piece is the "confirm it holds weight" step. In Kubernetes that is the readiness probe. Before an old Pod is pulled off the track, the new Pod must signal that it is ready to carry load. If the new tire is flat — if the new Pod fails its readiness check — the pit crew stops. They do not pull the remaining old tires. The car keeps running on three old tires and one new one, impaired but not wrecked, while the crew diagnoses the problem. That stall is a feature, not a bug.

`maxSurge` controls how many new tires the crew is allowed to bring to the pit lane simultaneously (extra Pods above the desired count). `maxUnavailable` controls how many corners they are allowed to have in the air at the same time (Pods that may be down). Push both high and the swap is fast but the car wobbles. Pull both low and the car is stable but the swap crawls.

Now extend the analogy: your race car is doing laps on a circuit with many turns (paths: `/api`, `/static`, `/admin`) and different pit teams for each section of the car (different Services). You want one pit wall radio frequency that dispatches all teams — that is Ingress. Instead of each team shouting on its own frequency, there is a single dispatcher who routes messages to the right crew based on what is being asked for. Ingress is that dispatcher: one entry point, one TLS handshake, many backends.

The catch: a radio dispatcher that has no one listening is silence. An Ingress object in the cluster with no Ingress controller running does absolutely nothing. It is a sign held up in an empty stadium.

---

## What's actually happening

### The Deployment update lifecycle

When you change the Pod template in a Deployment — a new image tag, a new environment variable, a new resource limit — the Deployment controller notices the template hash has changed. It does not patch the existing ReplicaSet. It creates a brand-new ReplicaSet with the updated template, then conducts a handoff:

1. New ReplicaSet starts at zero replicas.
2. Controller scales the new RS up by some increment (governed by `maxSurge`).
3. As new Pods become Ready, controller scales the old RS down by a matching increment (governed by `maxUnavailable`).
4. Steps 2–3 alternate until the new RS has all desired replicas and the old RS sits at zero.

The old ReplicaSet is not deleted. It is kept at zero replicas, holding its Pod template in its spec. That is your rollback target. By default Kubernetes retains ten revision snapshots this way (the `revisionHistoryLimit` field on the Deployment).

### maxSurge and maxUnavailable

Both fields accept either an absolute integer or a percentage of the desired replica count, and they work as a pair.

`maxSurge` is how many Pods above the desired count the controller is allowed to create at once. If your Deployment wants five replicas and `maxSurge` is 1, at most six Pods may exist during a rollout. If `maxSurge` is 2, at most seven. Higher surge means faster rollout but more temporary resource consumption.

`maxUnavailable` is how many Pods below the desired count are permitted to be not-Ready at any moment. If your Deployment wants five replicas and `maxUnavailable` is 1, at least four Pods must be Ready throughout the rollout. If `maxUnavailable` is 0, all five must be Ready at all times — the safest setting, but only possible if `maxSurge` is at least 1 (otherwise the controller can never make progress).

A common production default is `maxSurge: 1, maxUnavailable: 0`. This means: always scale up first, only scale down after confirming readiness, never sacrifice live capacity. It is conservative and correct for most stateless services.

A common speed-oriented setting is `maxSurge: 25%, maxUnavailable: 25%` (the Kubernetes default when you do not specify). It is faster but permits a capacity dip.

Setting both to zero is invalid — the controller rejects it because progress would be impossible.

### Why readiness is the safety gate

This is the direct payoff from Rung 6. A Pod does not count as Ready until its readiness probe passes. The Deployment controller uses Ready status, not mere existence, when it calculates whether it is safe to proceed with the next step of the rollout.

If you deploy a broken image — wrong binary, misconfigured environment, bad startup logic — the new Pods will start, fail their readiness probes, and sit in a non-Ready state. The controller will refuse to scale down the old ReplicaSet further because `maxUnavailable` would be violated. The rollout stalls. Your old Pods keep serving. The service stays alive.

Without a readiness probe, Pods are treated as Ready the moment their main container starts running — which is seconds after the process launches, long before most applications are actually ready to handle requests. A rollout without probes is a rollout that does not check the tires; it will happily pull the old ones off while the new ones are flat.

### Observability and control during a rollout

`kubectl rollout status deployment/<name>` streams live progress. It blocks until the rollout completes or fails, making it usable in CI pipelines as a gating step. You will see lines like "Waiting for deployment ... rollout to finish: 2 out of 5 new replicas have been updated."

`kubectl rollout pause deployment/<name>` freezes the rollout mid-flight — the old RS stops scaling down and the new RS stops scaling up. Useful when you want to do a partial canary check: pause after a few new Pods are running, examine metrics, then decide whether to proceed or abort.

`kubectl rollout resume deployment/<name>` releases the pause.

`kubectl rollout history deployment/<name>` lists all retained revisions with their change-cause annotation (set by `--record` or via the `kubernetes.io/change-cause` annotation). Each row is a revision number you can roll back to.

`kubectl rollout undo deployment/<name>` rolls back to the immediately previous revision. `kubectl rollout undo deployment/<name> --to-revision=3` rolls back to a specific revision number. The undo is itself a new rollout — it scales up the old RS and scales down the current one through the same readiness-gated process.

### Recreate vs RollingUpdate

`strategy.type: Recreate` kills all existing Pods before starting any new ones. This causes an intentional downtime window. It is appropriate for workloads where two versions cannot safely coexist — a database schema migration that is not backward-compatible, a singleton process that must not have two instances running. For anything that tolerates brief extra load, RollingUpdate is almost always preferable.

Blue-green and canary are deployment patterns, not Kubernetes strategy types. They are layered on top of the primitives: blue-green by managing two Deployments and toggling a Service selector, canary by running a small second Deployment with a shared Service and watching metrics before scaling. These patterns exist outside the `strategy` field and are typically orchestrated by higher-level tooling. They are worth knowing exist; they are out of the deep scope of this lesson.

### The broken-deploy scenario in detail

Here is what the sequence looks like when you push a bad image:

1. You run `kubectl set image deployment/my-app app=my-repo/my-app:broken`.
2. A new ReplicaSet is created. The controller scales it up toward `maxSurge`.
3. New Pods start, their containers launch, the readiness probe fires — HTTP 500, or the TCP port never opens. Pods stay not-Ready.
4. `kubectl rollout status` reports "Waiting for deployment ... rollout to finish: 1 out of 5 new replicas have been updated" — and stays there.
5. `kubectl get pods` shows the new Pods in a `Running` state but with `0/1` Ready.
6. Old Pods remain `1/1` Ready and keep serving traffic.
7. You run `kubectl rollout undo deployment/my-app`.
8. The controller scales the old RS back up and scales down the stuck new RS.
9. `kubectl rollout status` completes as the old Pods take over and the broken RS hits zero.

Depending on your `progressDeadlineSeconds` (default ten minutes), Kubernetes will also automatically mark the Deployment as "failed" if the rollout makes no progress within that window, surfacing this in the Deployment's conditions. You can tune this deadline or monitor it in alerting.

```mermaid
sequenceDiagram
    participant Dev as You
    participant Deploy as Deployment controller
    participant NewRS as New ReplicaSet
    participant OldRS as Old ReplicaSet
    participant Pod as New Pod

    Dev->>Deploy: kubectl set image (broken tag)
    Deploy->>NewRS: create and scale up
    NewRS->>Pod: create Pod
    Pod-->>Deploy: readiness probe fails
    Deploy->>OldRS: hold at current count, no scale down
    Dev->>Deploy: kubectl rollout undo
    Deploy->>OldRS: scale back up
    Deploy->>NewRS: scale down to zero
```

*A failing readiness probe stalls the rollout before old Pods are touched, so undo simply reverses the scale direction.*

### Ingress: why it exists

Every Service of type LoadBalancer provisions a separate cloud load balancer. In most cloud environments, that means a separate external IP address, a separate DNS entry you manage, a separate TLS certificate you provision, and separate per-hour billing for the load balancer resource. A cluster with twenty externally-exposed Services has twenty load balancers. This is expensive, operationally messy, and ignores the fact that HTTP traffic has a rich semantic structure — host headers and paths — that can do the routing work without requiring twenty doors into your application.

Ingress folds all of that into a single external entry point. One load balancer, one IP, one TLS certificate, one DNS name (or a small set of names) — and rules that dispatch incoming requests to different Services based on the Host header, the URL path, or both.

A simple path-based rule: requests to `/api/*` go to the `api-service`, requests to `/*` go to the `frontend-service`. A simple host-based rule: requests for `app.example.com` go to the `app-service`, requests for `admin.example.com` go to the `admin-service`. These two can be combined.

TLS termination happens at the Ingress: the external HTTPS connection is decrypted there, and the request is forwarded to the backend Service over plain HTTP inside the cluster. The TLS certificate is stored as a Kubernetes Secret and referenced in the Ingress spec.

### The inert-Ingress gotcha

An Ingress object is a declaration of intent, not a running process. The API server accepts it, stores it in etcd, and does nothing further with it unless an Ingress controller is running in the cluster and watching for Ingress objects.

An Ingress controller is a deployment (usually, though the exact shape varies) of a component — often NGINX-based, Traefik-based, HAProxy-based, or a cloud-native implementation like the AWS ALB controller or GKE's native controller — that watches Ingress objects and programs a real proxy to honor their rules. Without it, your Ingress object is a perfectly valid YAML document that has no effect on network traffic whatsoever. Traffic continues to hit nothing, or falls through to whatever your DNS pointed at before. No error is surfaced in the Ingress object itself.

The way you declare which controller should own an Ingress is via the `ingressClassName` field, which references an IngressClass object. Most controllers create an IngressClass on installation and you refer to it by name. If you omit the class, behavior depends on whether a default IngressClass is annotated in the cluster — a configuration detail you must verify for your specific environment.

This means the setup order matters: install the controller first, confirm it is running and its IngressClass is registered, then create Ingress objects that reference it.

### Gateway API

Gateway API is the evolving, role-oriented successor to Ingress. Where Ingress flattens all routing configuration into a single object owned by any operator, Gateway API splits responsibility across several resource types — GatewayClass, Gateway, HTTPRoute, and others — each scoped to a different role: infrastructure provider, cluster operator, application developer. This makes it a better fit for multi-team clusters where different groups own different concerns.

Gateway API has reached a stable release for its core resources, though the breadth of implementation varies by provider. If you are starting a new cluster deployment today, it is worth checking the current maturity of your preferred controller's Gateway API support alongside its Ingress support. For most production clusters currently in operation, Ingress remains the dominant pattern and is what this lesson teaches in depth. Treat Gateway API as the direction the ecosystem is heading.

---

## The workflow (copy this)

### Phase 1: Tune the rollout strategy

**Step 1.** Add or verify the `strategy` block in your Deployment manifest. For a typical stateless service:

```yaml
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

**Step 2.** Confirm your Deployment has both a readiness probe and a liveness probe on its main container. Without a readiness probe, the rollout has no safety gate. Refer to Rung 6 for probe configuration detail.

**Step 3.** Apply the manifest: `kubectl apply -f deployment.yaml`

**Step 4.** Verify the strategy is in effect: `kubectl describe deployment <name> | grep -A5 Strategy`

### Phase 2: Perform a clean rolling update

**Step 5.** Update the image to a new (good) version:

```bash
kubectl set image deployment/<name> <container-name>=<repo>/<image>:<new-tag>
```

Or edit and re-apply the manifest with the new tag.

**Step 6.** Watch the rollout:

```bash
kubectl rollout status deployment/<name>
```

This command exits 0 on success, non-zero on failure, making it directly usable in a CI gate.

**Step 7.** Confirm Pod states during and after: `kubectl get pods -l app=<label> -w`

**Step 8.** Inspect revision history: `kubectl rollout history deployment/<name>`

### Phase 3: Simulate a broken deploy and recover

**Step 9.** Update the image to a tag that does not exist or produces a failing readiness probe:

```bash
kubectl set image deployment/<name> <container-name>=<repo>/<image>:does-not-exist
```

**Step 10.** Observe the stall:

```bash
kubectl rollout status deployment/<name>
# Will show: Waiting for deployment ... rollout to finish
kubectl get pods -l app=<label>
# New Pods show 0/1 READY
```

**Step 11.** Roll back:

```bash
kubectl rollout undo deployment/<name>
```

**Step 12.** Confirm recovery:

```bash
kubectl rollout status deployment/<name>
kubectl get pods -l app=<label>
# All Pods show 1/1 READY with the old image
```

**Step 13.** To roll back to a specific revision: `kubectl rollout undo deployment/<name> --to-revision=<N>`

### Phase 4: Install and confirm an Ingress controller

**Step 14.** This step is environment-specific. For a local cluster (kind/minikube), a common option is the NGINX ingress controller. Follow the current installation guide for your chosen controller — do not skip this step and assume a controller is present.

**Step 15.** Confirm the controller is running:

```bash
kubectl get pods -n ingress-nginx
# (namespace name varies by controller)
```

**Step 16.** Confirm the IngressClass is registered:

```bash
kubectl get ingressclass
```

Note the name in the `NAME` column — you will use it in your Ingress manifest.

### Phase 5: Create an Ingress routing two Services

**Step 17.** Ensure both backend Services (`svc-a` and `svc-b`) are deployed and their Pods are Ready.

**Step 18.** Create a TLS Secret for your hostname (for local testing, a self-signed cert is sufficient):

```bash
kubectl create secret tls my-tls-secret \
  --cert=path/to/cert.pem \
  --key=path/to/key.pem \
  -n <namespace>
```

**Step 19.** Apply your Ingress manifest (see artifact section below).

**Step 20.** Confirm the Ingress received an address:

```bash
kubectl get ingress <name>
# ADDRESS column should show an IP or hostname, not be empty
```

An empty ADDRESS means the controller has not picked up the Ingress — recheck controller status and ingressClassName.

**Step 21.** Test routing with `curl -H "Host: app.example.com" http://<ADDRESS>/api/` and `curl -H "Host: app.example.com" http://<ADDRESS>/` — responses should come from the respective backend services.

---

## Produce the artifact

### Deployment strategy block with probes (embed in your Deployment spec)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  annotations:
    kubernetes.io/change-cause: "v1.2.0: add feature X"
spec:
  replicas: 5
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # at most 6 Pods exist during rollout
      maxUnavailable: 0    # no live capacity sacrificed
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: my-repo/my-app:v1.2.0
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /healthz/live
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
```

### Ingress manifest routing two Services with TLS

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: production
  annotations:
    # controller-specific annotations go here, e.g. rewrite rules
spec:
  ingressClassName: nginx   # must match the IngressClass NAME from kubectl get ingressclass
  tls:
    - hosts:
        - app.example.com
      secretName: my-tls-secret   # Secret must exist in the same namespace
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

### Rollout/rollback runbook checklist

```
PRE-DEPLOY
  [ ] Strategy block present: type: RollingUpdate, maxSurge and maxUnavailable set
  [ ] Readiness probe configured and verified in staging
  [ ] change-cause annotation updated with version and summary
  [ ] revisionHistoryLimit adequate (default 10 is usually fine)
  [ ] New image tag exists in registry and is pullable

DEPLOY
  [ ] Apply manifest or kubectl set image
  [ ] kubectl rollout status deployment/<name>  -- watch to completion
  [ ] kubectl get pods -l app=<label>  -- confirm all 1/1 READY
  [ ] Smoke test key endpoints

IF ROLLOUT STALLS
  [ ] kubectl get pods -l app=<label>  -- identify 0/1 READY pods
  [ ] kubectl describe pod <stuck-pod>  -- read Events section
  [ ] kubectl logs <stuck-pod>  -- read app startup errors
  [ ] Determine: image pull failure (ImagePullBackOff) or readiness failure
  [ ] kubectl rollout undo deployment/<name>
  [ ] kubectl rollout status deployment/<name>  -- confirm recovery
  [ ] Verify all Pods 1/1 READY with previous image

POST-UNDO
  [ ] kubectl rollout history deployment/<name>  -- note revision numbers
  [ ] Root-cause the broken image before retrying

INGRESS SETUP
  [ ] kubectl get pods -n <controller-namespace>  -- controller running
  [ ] kubectl get ingressclass  -- class name noted
  [ ] TLS Secret present in same namespace as Ingress
  [ ] Ingress manifest: ingressClassName matches registered class
  [ ] kubectl apply -f ingress.yaml
  [ ] kubectl get ingress <name>  -- ADDRESS populated (not empty)
  [ ] curl tests confirm host/path routing
  [ ] curl https test confirms TLS termination
```

---

## Pitfalls

**Pitfall 1: Rolling update with no readiness probe**
The tell: you push a broken image and `kubectl rollout status` completes successfully. Pods are "Ready" because Kubernetes has no probe to fail — it assumed Ready on container start. Traffic immediately routes to broken Pods. Users see errors.
Fix: always configure a readiness probe that hits an endpoint your application can only serve when it is genuinely ready to handle requests. The probe should fail during startup, fail if a critical dependency is down, and pass only in steady-state healthy operation.

**Pitfall 2: maxUnavailable too high relative to replica count**
The tell: during a rollout, `kubectl get pods` shows more Pods not-Ready than you intended, and your service's error rate spikes or requests start timing out. You set `maxUnavailable: 50%` on a 4-replica Deployment, which permits 2 Pods to be down simultaneously — a 50% capacity reduction that your traffic volume could not absorb.
Fix: for production services under real load, start with `maxUnavailable: 0` and `maxSurge: 1`. Only raise `maxUnavailable` after you have measured headroom in your capacity — your remaining Pods must be able to serve the load that the transitioning Pods were carrying.

**Pitfall 3: Ingress with no controller (the silent no-op)**
The tell: you apply an Ingress manifest, `kubectl get ingress` shows it as accepted, but the ADDRESS column is empty, and curl to your expected hostname returns nothing or hits something unexpected. No error surfaces in the Ingress object itself.
Fix: before creating any Ingress, run `kubectl get ingressclass` and `kubectl get pods -n <expected-controller-namespace>`. Confirm the controller is running and the class is registered. The Ingress object is inert until a controller reads it and programs a real proxy.

**Pitfall 4: TLS Secret missing or in the wrong namespace**
The tell: the Ingress controller logs show errors like "secret not found" or "failed to fetch certificate," and HTTPS connections fail or fall back to a default certificate that does not match your hostname. The Ingress object itself may show no error in `kubectl describe`.
Fix: the TLS Secret must exist in the same namespace as the Ingress object. Create it before or alongside the Ingress. Confirm the `secretName` in the Ingress `tls` block exactly matches the Secret's `metadata.name`. If you use cert-manager or a similar operator, confirm its certificate resource has completed issuance before applying the Ingress.

**Pitfall 5: Assuming rollback restores data or external state**
The tell: you roll back after a deploy that included a database migration. The application is back to the old version, but the old code is now trying to read from a schema that the migration already altered. You get runtime errors or data corruption.
Fix: `kubectl rollout undo` restores the Deployment spec — the Pod template, the image, the environment variables. It does not touch anything outside the cluster's compute layer: not your database, not your message queue, not any external state. Data migration rollback is a separate application-level concern that must be planned before deploying. Forward-only migrations with backward-compatible schema changes are the standard solution.

**Pitfall 6: ingressClassName mismatch**
The tell: the controller is running, the IngressClass is registered, you created the Ingress — but the ADDRESS column stays empty and the controller logs show no activity for your Ingress. Your Ingress silently belongs to no controller.
Fix: run `kubectl get ingressclass` and note the exact string in the NAME column. Your Ingress spec's `ingressClassName` field must match that string character-for-character. Also check whether the IngressClass is annotated as the cluster default — if it is, omitting the field is fine, but if it is not the default, you must specify the name explicitly.

---

## Terms used

- **Deployment** — The controller that owns the Pod template and manages rolling updates and rollbacks by creating and scaling ReplicaSets.
- **ReplicaSet** — The controller that maintains a desired number of Pod replicas; the Deployment creates one per revision and keeps old ones at zero for rollback.
- **Rolling update** — A Deployment update strategy that gradually replaces old Pods with new ones, gated by readiness so a broken version stalls rather than causing an outage.
- **maxSurge / maxUnavailable** — Rolling-update tuning fields controlling how many extra Pods may exist and how many may be unavailable during a Deployment update, trading rollout speed against capacity.
- **Readiness probe** — A health check that, on failure, removes a Pod from its Services' endpoints without restarting it; the readiness gate is what makes a rolling update safe.
- **Rollback (rollout undo)** — Reverting a Deployment to a previous revision from its stored history with a single command when a deploy goes wrong.
- **Ingress** — An object declaring host- and path-based HTTP routing and TLS termination across multiple Services; it is inert without an Ingress controller running to enact it.
- **Ingress controller** — The running component that reads Ingress objects and actually routes external HTTP traffic; examples include NGINX-based and cloud-native implementations.
- **TLS termination** — Decrypting HTTPS traffic at the Ingress so backend Services receive plain HTTP, configured via the Ingress and a TLS Secret.
- **Gateway API** — The evolving, role-oriented successor to Ingress for configuring HTTP and other traffic routing; maturity and features should be checked against current docs.
- **Service** — An object providing a stable virtual IP and DNS name in front of a set of Pods, tracking healthy backends by selector and load-balancing across them.
- **Label / Selector** — Key-value tags on objects (labels) and the queries that match them (selectors); the mechanism by which controllers and Services find the Pods they manage.
- **Manifest** — A YAML file declaring a Kubernetes object's desired state, submitted via `kubectl apply`.
- **kubectl** — The command-line tool for talking to the cluster's API server to apply manifests and inspect or manipulate objects.
- **Secret** — An object for sensitive values, injectable as env vars or mounted files; used here for TLS certificate data referenced by the Ingress.
- **Namespace** — A logical partition of a cluster; TLS Secrets must reside in the same namespace as the Ingress that references them.

---

## Going deeper

**Read:**
- The Kubernetes documentation on Deployments covers the full strategy spec, `progressDeadlineSeconds`, `minReadySeconds`, and the Deployment conditions that surface rollout failures — these are worth reading in full once you are comfortable with the basics in this lesson.
- The Ingress documentation covers all path types (`Exact`, `Prefix`, `ImplementationSpecific`) and the IngressClass defaulting mechanism in detail.
- The Gateway API documentation at gateway-api.sigs.k8s.io describes current resource maturity and which controllers have conformant implementations — read this before starting a new cluster deployment rather than defaulting to Ingress.

**Practice:**
- Deploy a five-replica service, pause the rollout after one new Pod appears, inspect metrics manually, then resume. Get comfortable with pause/resume as an explicit canary checkpoint.
- Set `progressDeadlineSeconds: 60` and deliberately stall a rollout to see the Deployment condition flip to `ProgressDeadlineExceeded`. Wire an alert to this condition in your mind.
- Install an Ingress controller in a local cluster (kind or minikube both have documented setups), route two services, confirm TLS termination with a self-signed certificate, then break the `ingressClassName` intentionally and observe the silence.

**Bridge to Rung 8 — Scaling, Scheduling, and Resource Governance:**
This lesson treated replica count as a fixed number you set manually. Rung 8 introduces the HorizontalPodAutoscaler, which adjusts that count automatically in response to metrics — CPU utilization, request rate, custom signals from your monitoring stack. The rolling update mechanics you learned here continue to apply when HPA changes replica counts, so the readiness gating and surge/unavailable controls remain relevant. Rung 8 also goes deeper into how the scheduler decides which node a Pod lands on — requests, taints, affinity, and anti-affinity — and how QoS class determines which Pods get evicted first when a node runs low on memory. Those mechanisms interact with Ingress routing indirectly: if your Pods are scheduled poorly (all on one node, no zone spread) then your Ingress is routing to a fragile backend regardless of how clean your update strategy is.
