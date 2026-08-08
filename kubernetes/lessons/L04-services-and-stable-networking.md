# L04 — Services and Stable Networking

> **Pod IPs are disposable**: the moment you start addressing Pods directly, you are building on sand — use a Service and address it by name forever.

**Tier:** Novice  ·  **Lesson handle:** A ClusterIP Service in front of a multi-replica Deployment, reached by in-cluster DNS name from another Pod; delete a backing Pod and show traffic continues via remaining replicas.

---

## Intuition

Picture a restaurant with a published phone number. That phone number is printed on menus, plastered on Yelp, and baked into the muscle memory of every regular customer. It never changes. But the staff behind the scenes? They rotate constantly. A cook calls in sick and a replacement shows up. A server finishes their shift and heads home. New hires start. The restaurant might even expand — two locations now, both reachable by the same number through a central dispatch that routes to whoever picks up.

You, the customer, do not care. You dial the number. You reach a human who takes your order. The internal churn is completely invisible.

A Kubernetes **Service** is that published phone number. The Pods behind it are the staff — constantly coming and going as they crash, scale, reschedule, and restart. Each Pod arrival brings a new IP address (its equivalent of a new phone extension), but the Service's virtual IP and DNS name stay rock-solid. Any workload in your cluster that wants to reach your application uses the Service name, not a Pod IP. It dials the number and reaches whoever's on shift.

This is the central insight of rung 4: **never talk to a Pod directly**. Address the Service. Let Kubernetes figure out which Pod answers.

---

## What's actually happening

### Why Pod IPs are ephemeral — and why that matters

When Kubernetes schedules a Pod onto a node, the node's CNI plugin assigns that Pod an IP address from a pool managed by the cluster network. That IP address is valid only as long as the Pod is alive on that node. The moment the Pod is deleted — for any reason at all — the IP goes back into the pool. If a replacement Pod is created (which a Deployment's ReplicaSet will do automatically), the replacement gets a *new* IP drawn from the pool. That new IP is unpredictable.

The reasons a Pod can vanish and reappear with a new IP are numerous and mundane:

- **Crash and restart.** A container process dies, the kubelet restarts the container — but if the kubelet cannot revive it, the Pod may be evicted and a new one scheduled. New IP.
- **Scale-down then scale-up.** You run `kubectl scale deployment my-app --replicas=0` and then back to 3. Three brand-new Pods, three brand-new IPs.
- **Node failure or maintenance.** A node goes offline. The control plane reschedules all its Pods onto surviving nodes. New IPs on the new nodes.
- **Rolling update.** As you'll see in rung 7, a rolling update creates new Pods (new IPs) and terminates old ones. The entire IP landscape of your Deployment shifts with every deploy.

If you have a second service — say, a frontend application — and it has the Pod IPs of your backend baked into its configuration, it will break every single time any of those events occur. This is not a theoretical failure mode; it is a guaranteed one. The question is not *if* the IPs change, but *when*.

This is the gap the Service exists to fill.

### What a Service provides

A Service is a Kubernetes object, defined in YAML and stored in etcd just like a Pod or Deployment. It does three things simultaneously:

**1. A stable virtual IP (the ClusterIP).** When you create a Service, Kubernetes allocates a virtual IP from a reserved range (separate from Pod IPs). This IP does not belong to any node or any container. It is a fiction maintained by the cluster's networking layer. It never changes as long as the Service object exists.

**2. A stable DNS name.** The cluster's in-cluster DNS server automatically creates a DNS record for every Service. The full name is `<service-name>.<namespace>.svc.cluster.local`. Within the same namespace, the short name `<service-name>` resolves to the same address. Any Pod in the cluster can resolve this name and get the Service's virtual IP back — reliably, consistently, regardless of what the Pods behind the Service are doing.

**3. Load balancing across healthy backends.** The virtual IP does not sit idle — it actively distributes incoming connections across the set of Pods that match the Service's label selector. Round-robin-ish distribution, at the network level. No single Pod shoulders all the traffic.

### Endpoints and EndpointSlices: the selector keeps watch

Here is the mechanical link between the Service declaration and the living, breathing set of Pods it routes to.

When you create a Service with a `selector`, Kubernetes' **Endpoints controller** (part of the controller-manager) immediately begins watching all Pods in the cluster. Whenever a Pod appears or disappears, the controller re-evaluates: does this Pod's labels match this Service's selector? If yes and the Pod is ready, add it to the Endpoints list. If no, or if the Pod is not ready, remove it.

The **Endpoints** object (or **EndpointSlices** in more recent clusters — a scalability improvement that shards the list) is the real-time manifest of which Pod IPs should receive traffic. You can inspect it directly:

```
kubectl get endpoints my-service
```

You will see a list of `IP:port` pairs — one per backing Pod. This list is the ground truth that `kube-proxy` acts on to program actual routing rules. Watch it change in real time as Pods come and go.

One detail worth internalizing: readiness gates the Endpoints list. A Pod that exists but has not yet passed its readiness check is *not* added to Endpoints. This means the Service naturally drains traffic away from unhealthy instances. You will study readiness probes deeply in rung 6; for now, know the forward reference: readiness and Services are partners, not independent features.

### kube-proxy: the enforcement layer

On every node in the cluster runs a component called **kube-proxy**. Its job is to watch Endpoints and translate the Service's virtual IP into rules that the node's kernel uses to forward packets. In most clusters this happens via `iptables` or `IPVS` rules installed on each node. When a Pod sends a packet to the Service's virtual IP, the kernel intercepts it and rewrites the destination to one of the actual Pod IPs in the Endpoints list — picking roughly at random.

kube-proxy is a node agent, not a proxy in the traditional sense (it does not sit in the data path after setup — it programs the kernel, then gets out of the way). The deep anatomy of how iptables or IPVS chains are assembled is rung 10 territory. What matters now is the conceptual model: virtual IP → node kernel rules (maintained by kube-proxy) → real Pod IP.

Because this all happens at layer 4 (TCP/UDP), the load balancing is not session-aware by default. Two requests from the same client are as likely to hit different Pods as the same one. There is no built-in concept of sticky sessions at the Service level. If your application needs request-level routing, sticky sessions, or path-based dispatch, that belongs in an Ingress controller (rung 7), not a Service.

### In-cluster DNS: talking by name

The DNS system deserves its own dedicated attention because it is what makes Services actually usable in practice.

Every Kubernetes cluster runs a DNS server (historically kube-dns, more commonly CoreDNS today) as a Deployment in the `kube-system` namespace. Every Pod in the cluster has its `/etc/resolv.conf` automatically configured to use this server. The result: any Pod can resolve any Service by name.

The full DNS name for a Service follows a predictable schema:

```
<service-name>.<namespace>.svc.cluster.local
```

Breaking it down:
- `<service-name>` — the `metadata.name` of the Service object
- `<namespace>` — the namespace the Service lives in
- `svc` — a fixed segment indicating this is a Service
- `cluster.local` — the cluster's DNS domain (configurable, but almost universally `cluster.local`)

So if you have a Service named `user-api` in the `backend` namespace, its full DNS name is `user-api.backend.svc.cluster.local`.

**Short names work within a namespace.** If your frontend Pod is also in the `backend` namespace, it can resolve `user-api` directly — the search domain in `/etc/resolv.conf` fills in the rest. This is why you see application configs like `DB_HOST=postgres` rather than full FQDNs — they work as long as the caller and the Service are in the same namespace.

**Cross-namespace calls require at least `<service>.<namespace>`.** If your frontend is in the `frontend` namespace and needs `user-api` in `backend`, it must use `user-api.backend` (or the full FQDN). Using just `user-api` will fail — it will search the `frontend` namespace and find nothing.

This cross-namespace confusion is a common gotcha that trips up practitioners at every level. You will hit it, so note it now.

### Service types: choosing the right exposure

A Service's `type` field controls how and where it is reachable. There are four types; three matter immediately.

#### ClusterIP (the default)

```yaml
spec:
  type: ClusterIP
```

ClusterIP is what you get when you omit the `type` field entirely. The Service receives a virtual IP that is reachable **only from inside the cluster** — from other Pods and from nodes. Nothing outside the cluster can reach a ClusterIP Service directly.

This is the right type for the vast majority of internal traffic: a frontend Pod talking to a backend Pod, a microservice calling another microservice, an application connecting to its database. In-cluster DNS makes this seamless — `my-database.default` resolves to the ClusterIP, and everything works.

ClusterIP is also a security default in the right direction: by not exposing a Service externally unless you explicitly ask, it reduces the cluster's attack surface.

#### NodePort

```yaml
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080   # optional; omit to let Kubernetes pick from 30000-32767
```

NodePort builds on ClusterIP: it still creates the internal virtual IP and DNS name, but additionally opens a **fixed port on every node** in the cluster. Traffic arriving at `<any-node-IP>:<nodePort>` gets forwarded into the Service and then to a backing Pod.

This lets external traffic reach your application without needing a cloud load balancer — useful in environments where you are running bare-metal or in a development setup without cloud infrastructure. It also works as a low-level building block that higher-level mechanisms (like some Ingress controllers) sit on top of.

In practice, NodePort has real drawbacks for production use: every service consumes a port from a limited range across all nodes; clients need to know a node IP (which can change if nodes are replaced); and there is no intelligent health-checking at the node layer. Using NodePort directly to expose production traffic is generally a smell — you probably want LoadBalancer or Ingress instead.

#### LoadBalancer

```yaml
spec:
  type: LoadBalancer
```

LoadBalancer also builds on NodePort, and additionally instructs the cluster to provision an **external load balancer** from the underlying infrastructure provider. On AWS this means an ELB/ALB/NLB. On GCP a Network Load Balancer. On Azure a standard LB. The cloud provisions the resource, connects it to the NodePort on your nodes, and the Service's `status.loadBalancer.ingress` field is populated with the external IP or hostname you can point DNS at.

This is the straightforward way to expose a single service to the internet. The downside is cost and sprawl: each LoadBalancer Service provisions a dedicated cloud load balancer, which typically has a fixed cost per hour. If you have twenty microservices that all need external access, using LoadBalancer-per-service is expensive and operationally messy. The right answer in that scenario is a single Ingress controller (itself often a LoadBalancer Service) with path and host routing — but that is rung 7 territory.

#### ExternalName (brief mention)

The fourth type, `ExternalName`, creates a Service that resolves to an external DNS name rather than backing Pods. It is a DNS alias inside the cluster — useful for pointing in-cluster workloads at external databases or third-party APIs by a cluster-local name. It does not involve kube-proxy or iptables at all; CoreDNS handles it with a CNAME record. It comes up rarely enough that rung 4 just names it and moves on.

### The ports trifecta

Service manifests have three port-related fields that confuse beginners:

- **`port`** — the port the Service listens on (what other Pods connect to)
- **`targetPort`** — the port on the Pod that traffic is forwarded to (what your container actually listens on)
- **`nodePort`** — only for NodePort/LoadBalancer; the port opened on every node

It is perfectly normal — and common — for `port` and `targetPort` to differ. You might expose a Service on port 80 while your container listens on port 8080. `targetPort` can also be a named port (the name defined in the Pod spec's `containerPort`), which is a nice practice because it decouples the manifest from hard-coded port numbers.

### The full picture: from a Pod calling a Service

Let's trace a request from scratch so every component clicks into place:

1. Pod A (frontend) wants to talk to the `user-api` Service in the same namespace.
2. Pod A's process calls `user-api:80`. The OS looks up `user-api` via DNS.
3. CoreDNS resolves `user-api` to, say, `10.96.45.22` — the Service's ClusterIP.
4. The frontend Pod sends a TCP packet to `10.96.45.22:80`.
5. The Linux kernel on that node intercepts the packet (via iptables/IPVS rules installed by kube-proxy) and rewrites the destination to one of the Endpoints — say `10.244.3.11:8080` (a real Pod IP/port).
6. The packet is routed to the node running that Pod and delivered.
7. The backend Pod processes the request and replies. The reply path is similarly handled.

At no point did Pod A need to know any Pod IPs. It only needed the Service name.

```mermaid
sequenceDiagram
    participant A as Pod A (frontend)
    participant DNS as CoreDNS
    participant Kernel as Node kernel (kube-proxy rules)
    participant B as Pod B (backend)

    A->>DNS: resolve user-api
    DNS-->>A: ClusterIP 10.96.45.22
    A->>Kernel: TCP to 10.96.45.22 port 80
    Kernel->>B: rewritten to Pod IP 10.244.3.11 port 8080
    B-->>Kernel: response
    Kernel-->>A: response
```

*Pod A never learns a Pod IP — DNS resolves the Service name, and kube-proxy's kernel rules do the rest.*

---

## The workflow (copy this)

This workflow walks you through creating a Service, verifying it, testing it via DNS from another Pod, and proving that deleting a backing Pod does not interrupt traffic.

**Step 1 — Deploy a multi-replica application.**

Apply a Deployment with at least 2 replicas so you have multiple backends to prove load balancing and continuity:

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: echo-server
  template:
    metadata:
      labels:
        app: echo-server
    spec:
      containers:
        - name: echo
          image: ealen/echo-server:latest
          ports:
            - containerPort: 80
```

```
kubectl apply -f deployment.yaml
kubectl rollout status deployment/echo-server
```

**Step 2 — Create a ClusterIP Service.**

The selector must match the Pod labels exactly:

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: echo-service
spec:
  selector:
    app: echo-server
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

```
kubectl apply -f service.yaml
```

**Step 3 — Inspect the Service and Endpoints.**

```
kubectl get service echo-service
kubectl get endpoints echo-service
```

The `get service` output shows the ClusterIP and port. The `get endpoints` output should list three IP:port entries — one per Pod. If the Endpoints list is empty, your selector does not match your Pod labels (the most common mistake at this stage).

**Step 4 — Launch a throwaway Pod and test by DNS name.**

```
kubectl run test-client --image=curlimages/curl:latest --rm -it --restart=Never \
  -- curl http://echo-service/
```

This spins up a single Pod, runs `curl http://echo-service/`, prints the response, and removes the Pod on exit. If you get a response, DNS resolution and Service routing both work.

Run it a few times and watch the response body — an echo server will show you which backend Pod handled the request. You should see different Pod IPs in the response across calls, illustrating the round-robin distribution.

**Step 5 — Delete a backing Pod and prove continuity.**

In one terminal, run repeated requests:

```
kubectl run test-client --image=curlimages/curl:latest --rm -it --restart=Never \
  -- sh -c 'while true; do curl -s http://echo-service/ | grep Hostname; sleep 0.5; done'
```

In a second terminal, delete one of the Pods:

```
kubectl delete pod <one-of-the-echo-server-pod-names>
```

Watch the first terminal. You will see the deleted Pod's name disappear from responses — traffic was redistributed to the two surviving Pods within seconds. The ReplicaSet will then create a replacement Pod; eventually a third name appears in the rotation with a new IP. The Service tracked all of it without you touching anything.

**Step 6 — Inspect the Endpoints again.**

```
kubectl get endpoints echo-service
```

During the brief window between deletion and replacement, you should see only two entries. After the replacement Pod is ready, three entries return. This is the Endpoints controller at work.

---

## Produce the artifact

### Annotated ClusterIP Service manifest

```yaml
apiVersion: v1
kind: Service
metadata:
  name: echo-service          # The DNS name: echo-service.<namespace>.svc.cluster.local
  namespace: default          # Omit to use the current kubectl context namespace
spec:
  type: ClusterIP             # Default; omit the type field for the same result
  selector:
    app: echo-server          # Must match labels on the Pod template exactly — no typos
  ports:
    - name: http              # Named ports are optional but useful for clarity
      port: 80                # Port this Service listens on (what callers connect to)
      targetPort: 80          # Port on the backing Pod containers (what your app listens on)
      protocol: TCP           # Default; omit unless you need UDP
```

### Service type decision table

| Need | Type | Notes |
|---|---|---|
| Service-to-service inside the cluster | **ClusterIP** | Default, always reach by DNS name |
| Quick local dev / testing from outside cluster | **NodePort** | Use `<node-ip>:<nodePort>`; not for production |
| Expose a single service to the internet (cloud) | **LoadBalancer** | One LB per service; costly at scale |
| Expose many services via one LB with HTTP routing | **Ingress** (rung 7) | Ingress controller sits behind one LoadBalancer |
| Alias an external DNS name inside the cluster | **ExternalName** | DNS CNAME only; no load balancing |

### "Is my Service wired up?" checklist

- [ ] `kubectl get endpoints <service>` shows N entries matching your replica count
- [ ] Labels on the Pod template match `spec.selector` on the Service — character for character
- [ ] `port` and `targetPort` are correct (targetPort matches the container's actual listen port)
- [ ] Pods are in `Running` state and passing readiness (if probes are configured)
- [ ] DNS name resolves from inside the cluster: `kubectl run` + `nslookup <service>` confirms it
- [ ] If cross-namespace: using `<service>.<namespace>` or full FQDN, not just `<service>`

---

## Pitfalls

**Pitfall 1: Hardcoding Pod IPs in configuration**
The tell: an application config contains a literal IP like `10.244.3.11` pointing at a Pod, and the app breaks mysteriously every time a Pod is replaced or the cluster is modified.
Fix: Never store a Pod IP anywhere. Always use the Service DNS name. If you find yourself needing a Pod's IP in application code or config, that is a strong signal you are missing a Service.

**Pitfall 2: Selector mismatch — empty Endpoints, connection refused**
The tell: `kubectl get service my-service` shows a ClusterIP, but `kubectl get endpoints my-service` shows `<none>` under the addresses column. Callers get `connection refused` or hang.
Fix: Run `kubectl describe service my-service` and look at the `Selector` field. Then run `kubectl get pods --show-labels` and compare. A single character difference — `app: myapp` vs `app: my-app` — is enough to break the match. Spelling and hyphenation are exact.

**Pitfall 3: One LoadBalancer per Service instead of an Ingress**
The tell: you have eight microservices, each with `type: LoadBalancer`, and your cloud bill is growing from eight load balancers that are each mostly idle.
Fix: Put a single Ingress controller (which uses one LoadBalancer) in front of all of them and use hostname or path routing to fan out to the right ClusterIP Service. This is the standard architecture once you have more than one or two publicly accessible services. Wait for rung 7 to implement it.

**Pitfall 4: Expecting sticky sessions**
The tell: a stateful operation breaks because two consecutive requests from the same user land on different Pods, which do not share session state.
Fix: Services are L4 round-robin by default — they do not maintain client affinity across connections. If you need session stickiness, the first and best fix is to make your application stateless (store session data in Redis, a database, or a cookie). If you must have affinity, `spec.sessionAffinity: ClientIP` is available on Services and routes traffic from the same source IP to the same Pod, but it is a blunt tool with significant limitations. True sticky session logic belongs in an Ingress controller or a service mesh — not a plain Service.

**Pitfall 5: Cross-namespace DNS confusion**
The tell: a Pod in namespace `frontend` tries to call `user-api` and gets a DNS resolution failure or — worse — silently resolves to a different service named `user-api` in the `frontend` namespace that happens to exist.
Fix: When calling a Service in a different namespace, always use at minimum `user-api.backend` (service.namespace form). The fully qualified name `user-api.backend.svc.cluster.local` is unambiguous and safe anywhere. Make this a team convention for all cross-namespace calls.

**Pitfall 6: Using NodePort in production**
The tell: your production system exposes services directly via `<node-ip>:3xxxx` URLs, and you are nervous every time a node is replaced or the IP changes.
Fix: NodePort is a development convenience and a building block, not a production exposure strategy. For production, use LoadBalancer if you need a dedicated external IP, or (better) put an Ingress controller in front of ClusterIP services and expose only the Ingress controller via LoadBalancer. Node IPs change; Service names and cloud LB hostnames do not.

---

## Terms used

- **Service** — A Kubernetes object that gives a stable virtual IP and DNS name to a set of Pods, tracking healthy backends by label selector and load-balancing across them. The solution to ephemeral Pod IPs.

- **ClusterIP** — The default Service type. Allocates a virtual IP reachable only from inside the cluster. The canonical way to expose one workload to another within the cluster.

- **NodePort** — A Service type that additionally opens a fixed port on every cluster node, allowing external traffic to reach the Service via any node's IP. Useful for development; not recommended for production.

- **LoadBalancer (Service type)** — A Service type that asks the cloud provider to provision an external load balancer and point it at the Service. The simple path to internet exposure for a single service.

- **ExternalName** — A Service type that creates a DNS CNAME alias to an external hostname rather than routing to Pods. Lets in-cluster workloads reach external services by a cluster-local name.

- **Endpoints / EndpointSlices** — The continuously updated list of Pod IP:port pairs backing a Service. Managed by the Endpoints controller; gated by Pod readiness. What kube-proxy actually reads to program routing rules.

- **DNS (in-cluster)** — The cluster DNS server (typically CoreDNS) that gives every Service a resolvable name in the format `<service>.<namespace>.svc.cluster.local`. All Pods have their `resolv.conf` pointed at it automatically.

- **kube-proxy** — A node agent that reads Endpoints and programs kernel-level rules (iptables or IPVS) on every node so that packets destined for a Service's virtual IP are forwarded to real Pod IPs.

- **Label / Selector** — Labels are key-value tags on objects. A Service's `spec.selector` specifies which label key-value pairs a Pod must have to be included in the Service's Endpoints. The matching must be exact.

- **CNI (Container Network Interface)** — The plugin that assigns Pod IPs and connects Pods across nodes. The reason Pod IPs exist at all — and the reason they change when Pods are recreated on different nodes.

- **Replica** — One of the identical Pod instances managed by a ReplicaSet. When a replica is deleted and replaced, the replacement gets a new IP — one of the core motivations for using a Service instead of addressing Pods directly.

- **Reconciliation loop** — The control loop that keeps the Endpoints list in sync with reality. As Pods appear and disappear, the loop updates Endpoints so the Service always routes to live, healthy Pods.

---

## Going deeper

**Read:**
- The official Kubernetes docs page on Services covers the full `spec` reference including `sessionAffinity`, `externalTrafficPolicy`, and dual-stack IPv4/IPv6 configurations — worth skimming to know what options exist even if you do not need them yet.
- The Endpoints and EndpointSlices documentation explains why EndpointSlices were introduced (scalability beyond a few hundred Pods) and how they interoperate with Endpoints.

**Practice:**
- Deploy two separate applications (a frontend and a fake backend) in the same namespace, wire a ClusterIP Service in front of the backend, and have the frontend call it by DNS name. Confirm it works. Then move the backend to a different namespace and fix the DNS name in the frontend's config.
- Try `spec.sessionAffinity: ClientIP` and observe how it changes routing behavior compared to the default. Notice what happens when the Pod it is pinned to is deleted.
- Run `kubectl describe endpoints <service>` and `kubectl get endpointslices` and compare what you see. Understand the relationship.

**Bridge to rung 5:**
Right now, your application's configuration is baked into its container image — database hostnames, feature flags, API keys. That is fragile: changing config requires rebuilding and redeploying the image. Rung 5 introduces **ConfigMaps** and **Secrets** — objects that externalize config and sensitive values so you can change them without rebuilding. You will also meet **Namespaces** as a way to partition your cluster, and **resource requests and limits** as the mechanism that tells the scheduler how much CPU and memory your Pods need — and that prevents one runaway Pod from starving its neighbors. The DNS short-names you learned here (`user-api` within a namespace) make much more sense once you understand namespaces as the boundary they operate within.
