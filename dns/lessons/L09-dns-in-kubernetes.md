# DNS in Kubernetes

> Kubernetes turned DNS into its live service registry — every pod carries a search-domain guess list, so short names resolve like magic inside the cluster while external names pay a hidden tax.

**Tier:** 9/10 - Cluster Nameplates | **Lesson handle:** `dns-in-kubernetes`

## Intuition

Everything you've learned so far treats DNS as a slow-moving public phone book: records edited by humans, cached for minutes or hours, delegated down a global tree. Kubernetes takes that same protocol and uses it for something almost opposite in character: a **service registry** that changes every time a pod is created or killed — which in a busy cluster is constantly.

Why would you use a 1980s phone-book protocol as a real-time registry? Because every programming language, every library, every legacy binary already speaks it. If your app can call `getaddrinfo("payments")`, it can discover services in Kubernetes with zero client changes. No SDK, no sidecar required, no registry client library. DNS is the lowest common denominator of "find me a thing by name," so Kubernetes made it the front door to everything in the cluster.

The trade Kubernetes makes to pull this off has two halves:

1. **A cluster-internal DNS server (CoreDNS)** that doesn't read zone files at all — it answers queries by looking at live cluster state (Services and Endpoints from the Kubernetes API). The "zone" `cluster.local` isn't a file anyone edits; it's a projection of the API server's current view of the world.
2. **A resolver configuration injected into every pod** (`/etc/resolv.conf` with search domains and `ndots:5`) that makes short names like `payments` work as if they were fully qualified — at the cost of making *external* names slower and weirder in ways that generate a disproportionate share of production mysteries.

The handle for this rung: **every pod carries a guess list.** When a pod asks for a name, the resolver doesn't ask "what is `payments`?" once — it tries `payments.default.svc.cluster.local`, then `payments.svc.cluster.local`, then `payments.cluster.local`, and so on, until something answers. That guess list is why in-cluster naming feels effortless and why "DNS is slow in Kubernetes" is one of the most common complaints in real clusters.

## What's actually happening

### The naming scheme: a private subtree of the DNS hierarchy

Kubernetes carves out a private DNS subtree, by convention rooted at `cluster.local`. It follows the same right-to-left hierarchy you know from rung 1, just with cluster concepts as the labels:

```
<service>.<namespace>.svc.cluster.local
```

- `payments.billing.svc.cluster.local` — the Service named `payments` in the namespace `billing`.
- Pods in the *same* namespace can say just `payments`.
- Pods in a *different* namespace can say `payments.billing` (or the full name).

This is split-horizon DNS (rung 8) in its purest form: `cluster.local` exists only inside the cluster. Ask any public resolver for it and you get NXDOMAIN. Every cluster in the world can use the same `cluster.local` suffix because none of them can see each other's — which is convenient right up until you try to make two clusters talk to each other by DNS name, at which point the name collision becomes your problem.

### CoreDNS: a DNS server with no zone file

CoreDNS is the default in-cluster DNS server in modern Kubernetes. It runs as a Deployment (typically two or more replicas) in the `kube-system` namespace, fronted by a Service usually named `kube-dns` (the name is kept for compatibility with its predecessor). Every pod's `/etc/resolv.conf` points its `nameserver` line at that Service's ClusterIP.

CoreDNS is built from plugins in a chain, configured by a file called a **Corefile**. The plugin that matters here is `kubernetes`: it watches the API server for Services and Endpoints and synthesizes DNS answers from that live state. There is no SOA serial being bumped, no zone transfer, no human editing records. A Service appears in the API → its A record exists. The Service is deleted → the record is gone. The Corefile also typically includes a `forward` plugin: anything *not* under `cluster.local` gets forwarded to the upstream resolver (usually whatever the node itself uses), and a `cache` plugin that caches those upstream answers briefly.

So CoreDNS is simultaneously:
- **Authoritative** for `cluster.local` (answers from cluster state), and
- **A forwarder/cache** for everything else (the rest of the internet).

One consequence worth internalizing: the answers CoreDNS gives for cluster names come with **short TTLs** (commonly 5 seconds by default via the `ttl` option of the kubernetes plugin). That's deliberate. In a registry where the truth changes every few seconds, long TTLs — the thing you *want* in public DNS — would be poison. This is the same TTL machinery from rung 4, tuned to the opposite end of the dial.

### ClusterIP services vs headless services: one number vs the whole list

This is the single most important distinction in Kubernetes DNS, and it's controlled by one field.

**A normal (ClusterIP) Service** gets a stable virtual IP allocated from the cluster's service CIDR. DNS is boring on purpose:

- `A payments.billing.svc.cluster.local → 10.96.14.7` (the ClusterIP — one address, always the same)

That IP doesn't belong to any pod. It's a *virtual* IP: traffic sent to it is intercepted on each node (by kube-proxy via iptables or IPVS rules, or by an eBPF dataplane in some CNIs) and load-balanced across the Service's ready pods. The crucial insight: **DNS does the naming, but the load balancing happens at the packet layer, after resolution.** The client resolves once, gets one stable answer, and the dataplane spreads its connections. DNS caching is harmless here because the answer never changes while the Service exists — pods can churn all day and the ClusterIP stays put.

**A headless Service** is one where you explicitly set `clusterIP: None`. No virtual IP is allocated, and DNS behaves completely differently:

- `A payments.billing.svc.cluster.local → 10.244.1.12, 10.244.2.31, 10.244.3.9` (the actual IPs of every ready pod backing the Service)

Now the *client* sees the whole list and picks. This is what you want when the client needs to know about individual members rather than "any healthy backend": database drivers that must connect to every replica, clustered systems (Kafka, Cassandra, etcd-style quorums) where peers address each other individually, or client-side load balancing (gRPC's DNS resolver is the classic case).

Headless Services pair with **StatefulSets** to produce stable per-pod names:

```
<pod-name>.<service>.<namespace>.svc.cluster.local
e.g. kafka-0.kafka.streaming.svc.cluster.local
```

That's how `kafka-0` can advertise a name that survives the pod being rescheduled to a different node with a different IP — the name is stable, the A record behind it tracks the current pod IP.

The trap with headless Services: now DNS caching **matters again**. The answers are pod IPs, pods churn, and any client that resolves once and holds the result forever (rung 4's "app runtimes that never re-resolve" — the JVM's default cache is the classic offender) will keep dialing a dead pod's IP. With a ClusterIP Service that failure mode is impossible; with headless, it's the default failure mode.

| | ClusterIP Service | Headless Service (`clusterIP: None`) |
|---|---|---|
| DNS A record answer | One stable virtual IP | All ready pod IPs |
| Who load-balances | Dataplane (kube-proxy/eBPF), per connection | The client, per resolution |
| Answer changes when pods churn | No | Yes — every time |
| Client DNS caching | Harmless | Dangerous if the client caches too long |
| Per-pod stable names | No | Yes (with StatefulSets) |
| Typical use | Stateless services, "just give me a backend" | Databases, quorum systems, client-side LB |

**Table takeaway: ClusterIP hides the pod list behind one stable IP and lets the network load-balance; headless hands the raw pod list to the client and makes caching your problem.**

### SRV records: named ports as DNS data

Rung 3 introduced SRV records as "service + protocol + port" rows. Kubernetes actually uses them: for each named port on a Service, CoreDNS synthesizes

```
_<port-name>._<protocol>.<service>.<namespace>.svc.cluster.local
```

e.g. `_metrics._tcp.payments.billing.svc.cluster.local`, whose SRV answer carries the port number and the target name. In practice most application code ignores SRV and hardcodes ports, but infrastructure that must *discover* ports — service meshes, some monitoring stacks, clustered databases finding peers — uses these. It's one of the few places in the wild where SRV earns its keep.

### The guess list: search domains and ndots:5

Here is the machinery behind "short names just work" — and behind most Kubernetes DNS pain. Kubernetes writes something like this into every pod's `/etc/resolv.conf` (for a pod in namespace `billing`):

```
nameserver 10.96.0.10
search billing.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

Two mechanisms interact:

- **search**: if a name lookup fails (or the name is "not qualified enough" — see next), the resolver retries it with each search domain appended, in order.
- **ndots:5**: a name containing **fewer than five dots** is treated as *relative* — the resolver tries the search-domain expansions **first**, and only tries the name as-is (absolute) after all of them fail.

For in-cluster names this is exactly what you want. A pod in `billing` looks up `payments`:

1. `payments.billing.svc.cluster.local` → **hit.** Done in one query pair (A + AAAA).

But now look up `api.stripe.com` — three dots, fewer than five, so it's treated as relative:

1. `api.stripe.com.billing.svc.cluster.local` → NXDOMAIN
2. `api.stripe.com.svc.cluster.local` → NXDOMAIN
3. `api.stripe.com.cluster.local` → NXDOMAIN
4. `api.stripe.com` (finally, as-is) → answer

Four name attempts — and since most stacks query A and AAAA for each attempt, that's on the order of **eight queries to resolve one external hostname**, six of which are guaranteed failures that CoreDNS must answer (and, per rung 4, negative-cache). Multiply by every pod, every connection that re-resolves, and CoreDNS ends up spending much of its capacity manufacturing NXDOMAINs. This is not a bug; it's the designed cost of making `payments` work unqualified. Why 5 and not the traditional default of 1? Because in-cluster names that pods legitimately use can themselves contain several dots (`payments.billing.svc` has two; cross-namespace forms go higher), and Kubernetes chose to make *all* of those resolvable via search-list expansion rather than force developers to know the boundary.

```mermaid
sequenceDiagram
    participant App as App in pod (ns: billing)
    participant Stub as Pod stub resolver<br/>(resolv.conf: ndots:5)
    participant CDNS as CoreDNS
    participant Up as Upstream resolver

    Note over App,Up: Lookup 1: "payments" (0 dots → expand first)
    App->>Stub: getaddrinfo("payments")
    Stub->>CDNS: payments.billing.svc.cluster.local?
    CDNS-->>Stub: A 10.96.14.7 (from cluster state)
    Stub-->>App: 10.96.14.7  ✓ one attempt

    Note over App,Up: Lookup 2: "api.stripe.com" (3 dots < 5 → expand first)
    App->>Stub: getaddrinfo("api.stripe.com")
    Stub->>CDNS: api.stripe.com.billing.svc.cluster.local?
    CDNS-->>Stub: NXDOMAIN
    Stub->>CDNS: api.stripe.com.svc.cluster.local?
    CDNS-->>Stub: NXDOMAIN
    Stub->>CDNS: api.stripe.com.cluster.local?
    CDNS-->>Stub: NXDOMAIN
    Stub->>CDNS: api.stripe.com?
    CDNS->>Up: api.stripe.com?
    Up-->>CDNS: A 203.0.113.20
    CDNS-->>Stub: A 203.0.113.20
    Stub-->>App: 203.0.113.20  ✗ four attempts
```

**Caption: ndots:5 makes cluster-internal short names resolve in one attempt while every external lookup burns through the whole search list first — the "external name tax."**

The escape hatch is beautiful and obscure: the **trailing dot** from rung 1. `api.stripe.com.` (with the dot) is a fully qualified name by definition — the resolver skips the search list entirely and asks once. Few teams actually litter their configs with trailing dots, but it's the cleanest demonstration that the FQDN concept you learned at rung 1 has real operational teeth. The other levers: set a lower `ndots` per pod via `dnsConfig` in the pod spec (fine when that pod only talks to external services or always uses full names), or rely on caching layers to absorb the storm.

> **Common misconception:** "Kubernetes DNS load-balances across my pods." For a normal ClusterIP Service, it does not — DNS returns one virtual IP every time, and load balancing happens afterward, in the packet-forwarding layer (kube-proxy/IPVS/eBPF) as connections are made. Corollary misconception in the other direction: with a *headless* Service, DNS returns all pod IPs and nothing load-balances for you — if your client picks the first IP and caches it forever, one pod gets everything and dead pods keep receiving dials. Know which kind of Service you're talking to before you reason about traffic distribution.

### Why cluster DNS flakes: UDP, conntrack, and NodeLocal DNSCache

At handle level, the second famous Kubernetes DNS pathology: intermittent lookup timeouts (classically surfacing as multi-second delays — resolution stalls, then the stub retries and succeeds).

The chain of causes, qualitatively: pod DNS queries are UDP packets that traverse the node's connection-tracking (conntrack) and NAT machinery on their way to a CoreDNS pod elsewhere in the cluster. UDP is stateless, but conntrack still creates entries for it, and under load — especially when a pod fires several near-simultaneous queries over the same source port, which is exactly what A + AAAA in parallel does — races in conntrack insertion can cause a packet to be silently dropped. The stub resolver's only recourse is its timeout (default 5 seconds) and retry. From the app's perspective: "DNS randomly takes 5 seconds sometimes." Kernel fixes and workarounds (like forcing sequential A/AAAA lookups with the `single-request-reopen` resolver option) reduce it, but the structural fix is:

**NodeLocal DNSCache**: a DNS cache running as a DaemonSet — one instance on every node — that pods talk to via a link-local address on their own node. Queries to it don't cross the network and (configured as intended) don't traverse the racy conntrack/NAT path; cache misses are forwarded upstream to CoreDNS over TCP. Three wins at once: no cross-node UDP hop to drop, a big cut in query load reaching CoreDNS (all those ndots NXDOMAINs get negative-cached per node), and lower latency for hits. Handle: **move the cache to the same node as the asker, and the flaky part of the path disappears.**

```mermaid
flowchart TD
    P[Pod's DNS query] --> N{NodeLocal<br/>DNSCache on node?}
    N -- yes --> L[Node-local cache<br/>link-local addr, no conntrack race]
    L -- hit --> A1[Answer immediately]
    L -- miss --> C2[Forward to CoreDNS over TCP]
    N -- no --> U[UDP across cluster network<br/>through conntrack/NAT] --> C[CoreDNS pod]
    C --> Q{Name under<br/>cluster.local?}
    C2 --> Q
    Q -- yes --> K[Answer from live cluster state<br/>Services and Endpoints]
    Q -- no --> F[Forward to upstream resolver] --> R[Rest of the DNS tree<br/>rungs 2 and 5 apply from here]
```

**Caption: every pod query either hits a node-local cache or crosses the cluster network to CoreDNS, which splits the world in two — cluster names answered from API state, everything else forwarded upstream into the ordinary DNS tree.**

### The same pattern everywhere else

Kubernetes didn't invent DNS-based service discovery; it industrialized a pattern you'll see across the ecosystem, and recognizing it transfers:

- **HashiCorp Consul** exposes registered services on a DNS interface under a private suffix (the well-known form is `<service>.service.consul`, with datacenter-qualified variants), answered from its live registry — same idea as CoreDNS's kubernetes plugin: DNS answers synthesized from a health-checked catalog, not from zone files.
- **Cloud private zones** (AWS Route 53 private hosted zones, GCP Cloud DNS private zones, Azure Private DNS) are split-horizon zones attached to your VPC/VNet: names that resolve only from inside your network, often auto-populated by the platform for internal resources.

In all three cases the shape is identical: **a private DNS subtree, authoritative answers derived from live infrastructure state, short TTLs, visible only from inside the boundary.** Once you see that shape, "how does service discovery work here?" becomes a question you can answer in any environment by finding the private suffix and asking who synthesizes it.

## The workflow (copy this)

When a name isn't resolving (or is resolving slowly) inside a Kubernetes cluster, walk this ladder in order. It's rung 6's dig doctrine adapted to the cluster.

**Step 1 — Get a shell with DNS tools inside the cluster.** Your laptop is on the wrong side of the split horizon; you must ask from a pod.

```
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- sh
```

(busybox has `nslookup`; for `dig`, use an image like `nicolaka/netshoot`.)

**Step 2 — Read the pod's resolver config first.** Almost every cluster DNS mystery is explained by this file.

```
cat /etc/resolv.conf
```

Note the `nameserver` (should be the cluster DNS Service IP, or the node-local address if NodeLocal DNSCache is in play), the `search` list, and `ndots`.

**Step 3 — Test the layers separately, fully qualified, with the trailing dot** so the search list can't confuse your experiment:

```
nslookup kubernetes.default.svc.cluster.local.   # control: does cluster DNS work at all?
nslookup <svc>.<ns>.svc.cluster.local.           # the name you actually care about
nslookup example.com.                            # control: does forwarding upstream work?
```

The three outcomes triangulate: control-1 fails → cluster DNS itself is broken (go to step 5). Your name fails but control-1 works → the Service/Endpoints are the problem (step 4). Only external fails → the forward path/upstream is the problem.

**Step 4 — If a cluster name fails or returns nothing, check what CoreDNS is projecting.** Remember: CoreDNS answers from Services and Endpoints, so absent records mean absent cluster state, not a "DNS problem."

```
kubectl get svc -n <ns> <svc>
kubectl get endpoints -n <ns> <svc>
```

Empty Endpoints with a healthy-looking Service is the classic: selector doesn't match pod labels, or no pods are Ready (readiness probes failing). A headless Service that returns no A records = no ready pods. **This is the most common "DNS is broken" report that is not DNS at all.**

**Step 5 — If cluster DNS itself is down or slow, inspect the DNS deployment:**

```
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
```

Look for crash loops, upstream forward errors, or throttling. For slowness rather than failure, suspect the ndots amplification (count the dots in the names your app looks up) and the UDP/conntrack path (intermittent multi-second stalls that succeed on retry are its signature); check whether NodeLocal DNSCache is deployed.

**Step 6 — For slow external lookups specifically:** confirm the tax by comparing `time nslookup api.stripe.com` vs `time nslookup api.stripe.com.` (trailing dot) from the test pod. A large gap = search-list expansion is eating you; fix with FQDNs/trailing dots in config, a per-pod `dnsConfig` with lower ndots, or node-local caching.

## Produce the artifact

Do this on any cluster you can touch (kind or minikube on your own machine is fine — `kind create cluster` gives you everything below in a minute). Produce a short text file, `k8s-dns-lab.txt`, containing your observed outputs and one-line explanations:

1. **Deploy a target:** `kubectl create deployment web --image=nginx --replicas=3` and expose it twice — once as a normal Service (`kubectl expose deployment web --port=80 --name=web`) and once headless (create a second Service manifest identical but with `clusterIP: None`, named `web-headless`).
2. **From a netshoot/busybox test pod**, capture and explain:
   - `/etc/resolv.conf` — identify nameserver, search list, ndots.
   - `nslookup web.default.svc.cluster.local.` → one IP. Confirm it matches `kubectl get svc web` ClusterIP and appears in **no** `kubectl get pods -o wide` output (it's virtual).
   - `nslookup web-headless.default.svc.cluster.local.` → three IPs. Confirm they match the pod IPs exactly.
   - Scale to 5 replicas, re-run both lookups. Write down which answer changed and which didn't, and why.
3. **Demonstrate the ndots tax:** look up `example.com` (no trailing dot) and `example.com.` and compare. If your tooling shows the individual queries (netshoot has `tcpdump -ni eth0 port 53` — run it in a second shell on the same pod during the lookup), count the NXDOMAINs for the undotted version and list the exact expanded names tried, in order.
4. **Break it on purpose:** edit the `web` Service's selector to something that matches nothing (`kubectl patch svc web -p '{"spec":{"selector":{"app":"nope"}}}'`), re-run the lookup for `web`, then check `kubectl get endpoints web`. Record what DNS returned for the ClusterIP Service (hint: the A record survives — the ClusterIP still exists — but connections now go nowhere) vs what the headless lookup would show in the same situation, and write two sentences on why "DNS resolves but nothing answers" and "DNS returns nothing" point to different failure layers.

You're done when your file lets you answer, from your own captured evidence: *which of the two Service types changes its DNS answer when pods churn, and where exactly the ndots tax shows up on the wire.*

## Pitfalls

- **Assuming DNS load-balances a ClusterIP Service.** It returns one virtual IP. Distribution happens in the dataplane per connection — so one long-lived connection (or gRPC channel) to a ClusterIP pins to one pod regardless of how many replicas you add. If you need per-request spread over HTTP/2, you need a headless Service + client-side LB or a mesh/proxy, not more DNS.
- **Client caches + headless Services.** Headless answers are pod IPs with short TTLs for a reason. Runtimes that cache resolutions indefinitely (rung 4) will dial dead pods after any churn. Check your language runtime's DNS cache behavior before shipping a headless-Service client.
- **Blaming DNS for missing Endpoints.** "nslookup returns nothing for my service" is usually a selector/readiness problem. CoreDNS projects cluster state; empty state, empty answers. Always `kubectl get endpoints` before touching DNS config.
- **The ndots tax on chatty external callers.** A pod making thousands of connections/sec to `api.external-vendor.com` without a trailing dot or local cache is manufacturing thousands of guaranteed-NXDOMAIN queries/sec against CoreDNS. This is a real overload pattern, and it looks like "CoreDNS is underprovisioned" when it's actually "our resolv.conf is doing what we told it to."
- **Forgetting you're behind a split horizon.** `cluster.local` names in config files that escape the cluster (CI jobs, laptops, other clusters) resolve nowhere. Conversely, testing DNS from your laptop tells you nothing about what pods see. Debug from inside.
- **Intermittent 5-second stalls dismissed as "network blips."** That specific signature — stall, then success — is the UDP/conntrack drop + stub-resolver retry pattern. It has known mitigations (NodeLocal DNSCache chief among them); it is not weather.
- **Treating CoreDNS as untouchable magic.** It's a Deployment with a ConfigMap (the Corefile) in `kube-system`. You can read it, scale it, and add plugins — and a bad Corefile edit takes down name resolution for the whole cluster, which per rung 10 means it takes down approximately everything. Change it like you'd change a load balancer, not like a label.

## Terms used

- **Service discovery** — how software finds the network location of other software by name, without hardcoded addresses.
- **CoreDNS** — the plugin-based DNS server used as the default cluster DNS in Kubernetes; answers `cluster.local` from live API state and forwards the rest.
- **Corefile** — CoreDNS's configuration file (held in a ConfigMap in-cluster) defining the plugin chain per zone.
- **ClusterIP** — a stable virtual IP allocated to a normal Service; not bound to any pod, load-balanced in the dataplane.
- **Headless Service** — a Service with `clusterIP: None`; DNS returns the ready pods' actual IPs instead of a virtual IP.
- **Endpoints** — the cluster's live list of ready pod IP:port pairs backing a Service; the state CoreDNS projects into answers.
- **StatefulSet** — a workload controller giving pods stable ordinal identities (`kafka-0`), which pair with headless Services for stable per-pod DNS names.
- **kube-proxy** — the node component programming the packet rules (iptables/IPVS) that make ClusterIP virtual IPs actually route to pods.
- **search domains** — suffixes the stub resolver appends to a name when retrying an unqualified lookup.
- **ndots** — resolver option: names with fewer dots than this are tried through the search list *before* being tried as-is; Kubernetes sets 5.
- **conntrack** — the kernel's connection-tracking table, used by NAT; races in it under load are the root of classic UDP DNS drops in clusters.
- **NodeLocal DNSCache** — a per-node DNS cache DaemonSet that pods query locally, bypassing the cross-node UDP path and shielding CoreDNS.
- **SRV record** — DNS record carrying target + port for a named service; synthesized by Kubernetes for named Service ports.
- **Private/split-horizon zone** — a DNS subtree visible only inside a network boundary (cluster.local, `.consul`, cloud private zones).

## Going deeper

- Kubernetes docs: *DNS for Services and Pods* — the canonical spec of every name form the cluster synthesizes, including the pod and SRV forms glossed here.
- CoreDNS docs: the `kubernetes`, `forward`, and `cache` plugin pages — reading a real Corefile after this lesson is a ten-minute exercise that demystifies the whole layer.
- Kubernetes docs: *Using NodeLocal DNSCache in Kubernetes Clusters* — the architecture and the exact failure modes it addresses.
- The widely circulated engineering postmortems on Kubernetes DNS latency (search "kubernetes 5 second dns timeout conntrack") — worth reading one to see the diagnosis chain done for real.
- Consul docs: *DNS interface* — see the same synthesized-from-registry pattern outside Kubernetes.
- Rung 10 is next: DNS as the outage epicenter — where the cluster patterns from this rung and the public-DNS patterns from rungs 4-5 collide in real postmortems.

## Check yourself

1. A ClusterIP Service and a headless Service both front the same 3 pods. What does an A-record lookup return for each, and who performs load balancing in each case?
2. A pod in namespace `shop` looks up `db.internal.corp.example` (3 dots). Under `ndots:5` with the standard three-entry search list, list the exact queries the stub resolver sends, in order.
3. Your app reports "cannot resolve `payments`" from a pod in namespace `shop`, but `kubectl get svc -n shop payments` shows the Service exists. What do you check next, and why might DNS be innocent?
4. What specific problem does NodeLocal DNSCache solve, and what is the signature symptom of that problem in application logs?
5. Why does CoreDNS use very short TTLs for `cluster.local` answers when rung 4 taught that short TTLs increase load and fragility in public DNS?

<details><summary>Answers</summary>

1. ClusterIP: one stable virtual IP; load balancing happens in the dataplane (kube-proxy/IPVS/eBPF) per connection after resolution. Headless: all ready pod IPs; the client itself must choose (client-side load balancing), and nothing balances for it.
2. Three dots is fewer than five, so search expansion comes first, starting with the pod's own namespace entry: (1) `db.internal.corp.example.shop.svc.cluster.local`, (2) `db.internal.corp.example.svc.cluster.local`, (3) `db.internal.corp.example.cluster.local`, then finally (4) `db.internal.corp.example` as-is. (Each typically as an A and AAAA pair.) A trailing dot on the original name would skip straight to step 4.
3. Check `kubectl get endpoints -n shop payments`. If Endpoints is empty, the Service selector doesn't match any pod labels or no pods pass readiness — CoreDNS is faithfully projecting empty cluster state, and DNS is innocent. Also confirm the app is actually in namespace `shop` (short names resolve via the pod's own namespace first).
4. It removes the cross-node UDP hop through conntrack/NAT where packets get dropped under racy concurrent inserts, by giving every node a local cache pods reach without that path (and forwarding misses over TCP). The signature symptom: intermittent multi-second DNS stalls (classically ~5 s, the stub resolver timeout) that then succeed on retry.
5. Because `cluster.local` answers reflect live registry state that changes with every pod churn — a long TTL would serve dead pod IPs (fatal for headless Services). The load cost is acceptable because the "resolver" (CoreDNS) is local, horizontally scalable, and answering from memory, not walking a global tree. TTL strategy always follows the rate of truth-change and the cost of staleness.

</details>

## TL;DR

- Kubernetes uses DNS as its service registry because everything already speaks DNS: `service.namespace.svc.cluster.local`, a private split-horizon subtree.
- CoreDNS has no zone file — it synthesizes answers from live Services/Endpoints state and forwards non-cluster names upstream.
- ClusterIP Service → one stable virtual IP in DNS; load balancing happens later, in the packet layer. DNS caching harmless.
- Headless Service (`clusterIP: None`) → all ready pod IPs in DNS; the client picks; stale caches now dial dead pods. Pairs with StatefulSets for stable per-pod names like `kafka-0.kafka...`.
- SRV records exist for named ports; mostly consumed by infrastructure, not app code.
- Every pod's resolv.conf carries search domains + `ndots:5`: short internal names resolve in one attempt, but every external name burns through the whole guess list first (the ndots tax — multiple guaranteed NXDOMAINs per lookup).
- Trailing dot = fully qualified = skips the search list. Cheapest fix for the tax.
- Intermittent ~5 s DNS stalls are the UDP/conntrack drop signature; NodeLocal DNSCache is the structural fix (per-node cache, no racy cross-node hop).
- "DNS returns nothing" for a cluster name usually means empty Endpoints (selector/readiness), not broken DNS — check `kubectl get endpoints` first.
- Same pattern everywhere: Consul's `.consul` names and cloud private zones are the identical shape — private suffix, answers synthesized from live infrastructure state, short TTLs.
