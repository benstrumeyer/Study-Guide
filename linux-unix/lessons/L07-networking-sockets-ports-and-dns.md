# Networking: Sockets, Ports, and DNS
> **The network is a file descriptor and a name lookup, and both lie to you differently**: most production network bugs are not TCP bugs, they are queue bugs and resolver bugs wearing a TCP costume.

**Tier:** Advanced  ·  **Lesson handle:** Force a TCP accept-queue overflow on purpose, watch `ss -lnt` Recv-Q climb and `TcpExtListenOverflows` increment, and explain why the client saw a timeout instead of a refusal.

---

## Intuition

Think of a listening service as a nightclub with one bouncer and a rope line. There are two distinct waiting areas, and almost everyone thinks there is one. The first is the sidewalk: people who walked up and said "I'd like to come in" but haven't been checked. The kernel calls this the SYN queue — half-finished handshakes. The second is the space just inside the rope: people fully verified, wristbanded, waiting for a host to walk them to a table. That is the accept queue. The kernel completed their handshake entirely on its own, without your application being involved at all.

Here is the part that matters. Your application is the host who walks people to tables. Every time your code calls `accept()`, you take one person out of the second area. The kernel filled that area while your code was busy parsing JSON, waiting on Postgres, or running a GC pause. The handshake and your `accept()` loop are decoupled — the kernel will happily complete handshakes for connections your app has not looked at and may not look at for seconds.

So what happens when the inside-the-rope area fills up because your host is slow? The intuitive answer is "the bouncer turns people away." That is wrong, and the wrongness is the whole lesson. By default the kernel does something quieter: it drops the customer's final "yes, I'm coming in" acknowledgment on the floor and pretends it never arrived. The customer stands there believing they are inside — from their point of view the handshake completed. They start talking. Nobody answers. Eventually they leave and report "the club never responded," not "the club turned me away."

That asymmetry is the most useful diagnostic instinct here. **Refused is loud. Overloaded is silent.** Connection refused means nothing was listening and the kernel sent an RST immediately — fast, honest, unambiguous. A timeout means somebody accepted the packet and then nothing happened: a firewall swallowed it, a route black-holed it, or a queue silently ate it. When dashboards show "random client timeouts under load" with no server-side errors and a service that looks healthy, you are almost certainly looking at a full accept queue. Your application cannot log an error for a connection it was never handed.

The second half is names. Before any of that runs, something turned `api.internal` into an address, and that path — `getaddrinfo` → nsswitch → hosts → DNS → resolv.conf → some resolver — is where the maddening bugs live. It has more branches than the TCP path, it differs by libc and by runtime, and the tool you reach for (`dig`) deliberately skips most of it. "It works with dig but not from my app" is not a paradox. It is `dig` telling you about a road your application never drives on.

---

## What's actually happening

### A socket is an fd, and that is the entire point

Everything from L03 applies unamended. `socket()` returns the lowest free file descriptor, indexing the same per-process fd table as an open file. `read()`, `write()`, `close()`, `dup2()`, `fcntl()`, and `O_NONBLOCK` all work on it. It survives `fork()` and `execve()` unless `FD_CLOEXEC` is set.

```bash
ls -l /proc/$(pgrep -f myserver)/fd | head
# lrwx------ 1 ben ben 64 ... 3 -> socket:[3841923]
```

That uniformity is why bash can `exec 3<>/dev/tcp/host/80`, why `nc` is a plumbing tool, and why systemd can bind a port and hand your process the ready-made fd. Windows does not do this — see below.

The server path is `socket()` → `bind()` (claim addr:port) → `listen()` (fd becomes passive, two queues appear) → `accept()` (a **new** fd per connection); the client path is `socket()` → `connect()`. The listening fd never carries data, which is why `ss -lnt` (listeners) and `ss -tn` (connections) show different objects.

### The two queues behind listen()

`listen(fd, backlog)` creates two separate kernel structures:

```
                    incoming SYN
                         v
        +--------------------------------+
        |   SYN QUEUE (incomplete)       |  sized by
        |   half-open, kernel sent        |  net.ipv4.tcp_max_syn_backlog
        |   SYN-ACK, awaiting final ACK   |
        +--------------------------------+
                         |  client's final ACK arrives
                         v
        +--------------------------------+
        |   ACCEPT QUEUE (completed)     |  sized by
        |   handshake DONE. Kernel did   |  min(backlog, net.core.somaxconn)
        |   it. App has not seen these.  |
        |   [c1][c2][c3][ ][ ][ ][ ]     |
        +--------------------------------+
                         |  app calls accept()
                         v
              new connected fd -> read()/write()

  ACCEPT QUEUE FULL + final ACK arrives:
     -> kernel DROPS the ACK (tcp_abort_on_overflow=0, the default)
     -> TcpExtListenOverflows++ , TcpExtListenDrops++
     -> entry stays in SYN queue; server retransmits SYN-ACK
     -> CLIENT already thinks it is ESTABLISHED and may send data
     -> client stalls, then times out. Server logs nothing.
```

Read that failure path twice. The client's TCP considers the connection open the moment it *sends* its ACK — there is nothing to confirm. So it sends its HTTP request into a connection the server never completed. The server retransmits SYN-ACKs, the client re-ACKs, nothing progresses. The symptom is a hung request with zero server-side evidence.

A common retelling says the server "drops the SYN-ACK." It does not — it drops the client's **final ACK**. The distinction matters in a packet capture: you will see repeated SYN-ACKs *from the server*, which looks like the server is the one being ignored.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Server kernel
    participant A as App accept loop

    C->>K: SYN
    K->>C: SYN-ACK
    Note over K: half-open, queued in SYN queue
    C->>K: ACK
    Note over K: accept queue is already full
    K-->>C: that ACK is silently dropped
    Note over C: client already believes it is ESTABLISHED
    C->>K: HTTP request sent into the void
    K->>C: retransmitted SYN-ACK
    Note over C: client stalls, then times out
    Note over A: accept() was never called for this connection,<br/>so the app logs nothing
```
*Refused is loud, overloaded is silent — the client never learns the accept queue was full.*

### somaxconn versus the backlog argument

The effective accept queue is `min(backlog, net.core.somaxconn)`. The smaller wins, silently.

```bash
sysctl net.core.somaxconn          # default 4096 since Linux 5.4; 128 before
sysctl net.ipv4.tcp_max_syn_backlog
```

Both halves fail independently. Ask for `listen(fd, 65535)` with `somaxconn=128` and you get 128, no warning. Raise `somaxconn` to 65535 while your framework hardcodes `listen(fd, 128)` and you get 128, no warning. Fix whichever is smaller — and you cannot know which without measuring. Node's `server.listen()` defaults to 511; Kestrel to 512; Go's `net.Listen` does not expose a backlog and passes `somaxconn`. Sysctls are namespaced, so a container has its **own** `somaxconn` and does not inherit host tuning: raising it on the node does nothing for the pod.

### Observing both queues

```bash
ss -lnt                       # LISTEN: Recv-Q = current depth, Send-Q = capacity
ss -lntp                      # ...plus owning process (root for others')
ss -tn state established
ss -tn state time-wait
ss -s                         # summary by state
nstat -az TcpExtListenOverflows TcpExtListenDrops
```

`Recv-Q`/`Send-Q` mean **different things** per socket state — the most under-known detail in `ss`:

| State | Recv-Q | Send-Q |
|---|---|---|
| `LISTEN` | connections waiting in accept queue | accept queue capacity |
| `ESTAB` | bytes received, unread by app | bytes sent, unacked by peer |

Nonzero `Recv-Q` on a LISTEN socket means your app is not calling `accept()` fast enough; `Recv-Q` at or above `Send-Q` means you are overflowing right now.

`ss` is the tool. `netstat` (net-tools) has been deprecated for over a decade, is absent from most modern base images, and line-parses `/proc/net/tcp` in O(n); `ss` uses the `sock_diag` netlink interface. Likewise `ip a` / `ip r` replace `ifconfig` / `route`.

### Addresses versus interfaces, and the 127.0.0.1 container trap

`bind()` does not pick a "port to listen on." It picks an **address plus port**, and the address selects which interfaces can match. `127.0.0.1` is loopback only — packets from outside the machine (or outside the netns) can never match. `0.0.0.0` is every IPv4 address on every interface. `::` is every IPv6 address, and with `net.ipv6.bindv6only=0` (default) also accepts IPv4-mapped traffic.

A container has its own network namespace and its own loopback. Its `127.0.0.1` is **not** the host's — different interfaces in different namespaces sharing a number. So a service on `127.0.0.1:3000` inside a container is reachable from that container and nowhere else. `docker run -p 3000:3000` faithfully forwards to the container's eth0, where nothing is listening: connection refused.

```bash
ss -lnt
# LISTEN 0  4096   127.0.0.1:3000   <-- unreachable from outside
# LISTEN 0  4096     0.0.0.0:3000   <-- reachable
```

This is the most common "my container doesn't work" cause. Many frameworks default to localhost for dev safety: Rails, Flask's dev server, `vite preview`, and `dotnet run` (bind `ASPNETCORE_URLS=http://0.0.0.0:8080`). Bind `0.0.0.0` and let the namespace boundary be your isolation — that is what a netns is. The mechanics of *how* the namespace, veth pair, and bridge move that packet belong to L09; see also [Docker](../../docker/_index.md) and [Kubernetes](../../kubernetes/_index.md) for their networking models.

### Ephemeral ports and exhaustion

Outbound `connect()` without an explicit `bind()` draws a source port from the ephemeral range (`sysctl net.ipv4.ip_local_port_range`, commonly `32768 60999`, ~28k). A connection is identified by the 4-tuple `(src_ip, src_port, dst_ip, dst_port)`, so the limit is per-destination, not global — 28k connections to *each* distinct destination. Exhaustion surfaces as `connect()` returning `EADDRNOTAVAIL` ("cannot assign requested address"), which reads like a config error and is a capacity error. Widening the range buys ~2x and moves the cliff. If you are exhausting ports against one destination, you are opening connections you should be reusing: that is a pooling bug.

### TIME_WAIT: whose problem it actually is

The side that calls `close()` **first** — sends the first FIN — enters `TIME_WAIT` for 2×MSL (60s on Linux, not tunable without a recompile). It exists to absorb delayed duplicates from the dead connection so they cannot be delivered into a new one reusing the same 4-tuple, and to retransmit the final ACK if the peer's FIN is retransmitted.

The critical fact: **in normal HTTP the server closes first, so TIME_WAIT accumulates on the server, where it is nearly free** (those sockets share the listener's port and cost a little memory). **But a service making many outbound calls is the client, closes first, and accumulates TIME_WAIT on itself — each entry pinning an ephemeral port.** That is the one that hurts. Seeing 20,000 TIME_WAIT sockets in `ss -tn state time-wait` is usually **normal** and not the bug. Read it in this order:

1. Inbound (to your listening port) or outbound (to an upstream)? Inbound → ignore, it is free.
2. Outbound → you are churning connections. Enable keep-alive and pooling. Fix the cause.
3. Only then consider `net.ipv4.tcp_tw_reuse=1`, which lets the kernel reuse a TIME_WAIT socket for a **new outbound connection** when TCP timestamps prove the new one is newer. Client-side only; no effect on inbound.

`net.ipv4.tcp_tw_recycle` **does not exist**. It was removed in Linux 4.12 (2017) after per-connection timestamp randomization in 4.10 broke it, and it was always dangerous: it tracked timestamps per source IP, so it dropped connections from multiple clients behind one NAT. Any guide recommending it was written for a kernel you are not running — treat that as a signal the rest of its advice is stale too.

The real fix is nearly always in your HTTP client. **Node**: `new Agent({ keepAlive: true, maxSockets: N })` — the global agent has `keepAlive: true` since v19, but every `undici`/`fetch`/library agent is its own decision. **.NET**: reuse one `HttpClient` or use `IHttpClientFactory`; a `new HttpClient()` per request is the canonical way to manufacture socket exhaustion, because the pool lives in the handler, not the client. **Go**: reuse `http.Client`, raise `http.Transport.MaxIdleConnsPerHost` above its default of 2, and always drain and close response bodies or the connection never returns to the pool.

### SO_REUSEADDR versus SO_REUSEPORT

**`SO_REUSEADDR`** lets you `bind()` a port with lingering TIME_WAIT sockets — it fixes "Address already in use" on restart, and Go and Node set it for you. **`SO_REUSEPORT`** (Linux 3.9+) lets *multiple* sockets bind the *same* addr:port, kernel load-balancing connections across them by 4-tuple hash: N processes, each with its own listener fd and its own accept queue, no shared lock, no thundering herd, and zero-downtime restarts by binding the new process before killing the old. This is how you scale `accept()` across cores. The catch: removing a `SO_REUSEPORT` listener rehashes, so connections sitting in the departing socket's accept queue are dropped. Drain before you close.

### Keepalive versus application heartbeats

TCP keepalive is off by default and its defaults are useless: `tcp_keepalive_time` 7200 (first probe after **2 hours**), `tcp_keepalive_intvl` 75, `tcp_keepalive_probes` 9 — so a dead peer is detected in ~2h11m. Meanwhile NATs and cloud load balancers drop idle flows after 60–350s **without an RST**, so both endpoints still believe the connection is fine and the next write goes into a void.

Keepalive proves *the kernel on the other side is alive*. It says nothing about your application, which may be deadlocked or GC-thrashing while its kernel cheerfully answers probes. That is why WebSocket has ping/pong, gRPC has HTTP/2 PINGs, and Redis has `PING`. Use both: keepalive (~30s) to stop middleboxes reaping the flow, and an app heartbeat to prove the app is processing.

### Blocking, non-blocking, and epoll — where your runtimes live

A blocking `read()` parks the thread; one thread per connection is simple and collapses at scale (~8MB of virtual address space each, plus context switches). `O_NONBLOCK` makes `read()` return `EAGAIN` instead of sleeping, which alone is useless — you would spin. You need a readiness notifier:

- **`select()`** — 1024 fd limit (`FD_SETSIZE`), rescans the whole set per call. Historical.
- **`poll()`** — no fd limit, still O(n): you pass the entire array every call.
- **`epoll`** — O(1). Register fds once via `epoll_ctl` into a kernel-side structure; `epoll_wait` returns *only* the ready ones. This is what makes 100k connections on one thread viable.

**Level-triggered** (epoll default): "ready **now**" — unread data is reported again next call, which is forgiving. **Edge-triggered** (`EPOLLET`): "something **changed**" — notified once per arrival, so you must loop reading until `EAGAIN` or the remainder produces no further notification and that connection hangs forever. Faster, and an excellent way to write a bug that only appears under load when reads become partial.

Connect this to what you ship. **Node**: libuv runs a **level-triggered** epoll loop on Linux (kqueue on macOS, IOCP on Windows); your `socket.on('data')` is a callback libuv invokes after `epoll_wait` reported that fd readable, and the "event loop" is `epoll_wait` in a `for(;;)`. Blocking it with sync CPU work means you are not calling `epoll_wait` — so you are not calling `accept()` either, and *that* is how a CPU-bound Node handler produces accept-queue overflow and client timeouts while logging nothing. **.NET**: on Linux, `System.Net.Sockets` runs a dedicated epoll engine (`SocketAsyncEngine`) whose events complete the `ValueTask`s from `await socket.ReceiveAsync(...)` — your `async`/`await` is a completion-style API on a readiness-style primitive, bridged by the runtime; on Windows the same API sits on IOCP natively. **Go**: the netpoller is epoll, and your "blocking" `conn.Read()` parks a goroutine the scheduler resumes on the epoll event. You almost never call `epoll_ctl` yourself, but every "why is my server slow under load" answer bottoms out in whether the loop gets back to `epoll_wait`.

### The DNS resolution path

More failure modes than everything above combined, because there are three or four independent caches and configs and no single tool sees all of them.

```
  app: getaddrinfo("api.internal", ...)
   |     (Node: dns.lookup | .NET: Dns.GetHostAddressesAsync | Go: net.Resolver)
   v
  +-------------------------------------------------------+
  | /etc/nsswitch.conf :  hosts: files dns                |
  |   the ORDER and the SOURCES. dig never reads this.    |
  +-------------------------------------------------------+
       | "files"                      | "dns"
       v                              v
  +---------------+      +-------------------------------------+
  | /etc/hosts    |      | /etc/resolv.conf                    |
  | exact match   |      |   nameserver 10.0.0.10              |
  | -> DONE, no   |      |   search svc.cluster.local ...      |
  |    DNS at all |      |   options ndots:5                   |
  +---------------+      +-------------------------------------+
                                      |
                     dots in name < ndots ?
                    /                        \
                  yes                         no
        try each search domain FIRST:    try name as-is FIRST, then
        api.internal.svc.cluster.local   search domains (glibc; musl
        api.internal.cluster.local       does NOT fall back to search
        api.internal.ec2.internal        at or above ndots)
        ...then api.internal                       |
                   +------------+------------------+
                                v
              nameserver: 127.0.0.53 (systemd-resolved stub)
                    -> own cache, own upstreams
                       (resolvectl statistics / flush-caches)
               OR   real upstream (CoreDNS, VPC resolver)
                                v
                    UDP :53, truncate -> TCP :53 fallback
```

**`nsswitch.conf` is the branch point, and `dig` skips it entirely.** `dig` is a DNS protocol tool: it reads `resolv.conf` for a nameserver and sends a packet. It ignores `/etc/hosts`, nsswitch, mDNS, and systemd-resolved's cache. Your app calls `getaddrinfo`, which uses all of them. When `dig` and your app disagree, `dig` is the one that is wrong about your application's reality. Use **`getent hosts`** to ask the question your app actually asks — it goes through NSS.

```bash
getent hosts api.internal     # the truth for your app
dig +short api.internal       # the truth about DNS, which may differ
dig +trace example.com        # full delegation from the root, bypasses caches
resolvectl query api.internal # if systemd-resolved is in play
resolvectl statistics         # cache hits/misses
```

**`ndots:5` in Kubernetes.** The default pod `resolv.conf` has ~4 search domains and `options ndots:5`. Any name with fewer than 5 dots — every name you will ever type, including `api.stripe.com` at 2 — is tried against **every search domain first**: `api.stripe.com.ns.svc.cluster.local` (NXDOMAIN), `.svc.cluster.local` (NXDOMAIN), `.cluster.local` (NXDOMAIN), `.ec2.internal` (NXDOMAIN), then finally `api.stripe.com`. Five round trips, four guaranteed failures, doubled to ten by A+AAAA — real latency on every connection and real load on CoreDNS. Fixes: a trailing dot (`api.stripe.com.`) forces FQDN and skips search; `dnsConfig.options` `ndots:2` on the pod; NodeLocal DNSCache.

**glibc versus musl.** Alpine uses musl, and the differences are real. musl queries A and AAAA **in parallel** on one socket where glibc historically sent them sequentially — faster, but some broken middleboxes mishandle two outstanding queries. musl gained **TCP fallback only in 1.2.4** (2023, Alpine 3.18+); before that a truncated UDP response — large record sets, many-endpoint services — simply failed. At the boundary, for names with **at least** `ndots` dots, musl tries the global namespace only and will **not** fall back to search domains where glibc would: same `resolv.conf`, different results. musl also ignores `search` lines over 256 chars, and has no NSS at all (`/etc/hosts` then DNS, hardcoded), so an NSS module silently does nothing on Alpine.

**Go's two resolvers.** Go ships a pure-Go resolver *and* a cgo one calling `getaddrinfo`, and picks at runtime. Pure-Go is preferred on Unix because a blocked lookup costs a goroutine instead of an OS thread — but Go falls back to cgo when `resolv.conf`/`nsswitch.conf` use features it does not implement, or when `LOCALDOMAIN`/`RES_OPTIONS`/`HOSTALIASES` are set. The same binary can resolve differently across environments. Force it and find out with `GODEBUG=netdns=go+2` (pure Go, verbose decision logging) or `GODEBUG=netdns=cgo+2` (libc `getaddrinfo`).

**Caching that isn't there.** glibc's `getaddrinfo` does **not** cache, and there is no OS-level DNS cache on a stock Linux box unless something provides one (systemd-resolved, nscd, dnsmasq). Node's `dns.lookup()` does not cache either, so every new socket re-resolves — use `cacheable-lookup`. The JVM caches and historically cached **forever** (`networkaddress.cache.ttl=-1`), the classic failure being a JVM that never notices an RDS or ELB failover; set `networkaddress.cache.ttl=30`. Go and .NET have no meaningful cache, but .NET's `SocketsHttpHandler` pins a resolved IP for the life of a pooled connection, so set `PooledConnectionLifetime` (2–5 min) or connections never follow a DNS change. Nothing here honors TTL correctly by default — either not caching at all, or caching past expiry.

### MTU/MSS black holes and conntrack, briefly

**PMTU black hole.** Ethernet MTU is 1500; a VPN/overlay (WireGuard, VXLAN, some CNIs) drops it to ~1400. An oversized packet with DF set should draw an **ICMP Fragmentation Needed** reply — which a firewall blocking "all ICMP" eats. Result: handshake works, small requests work, any response over ~1400 bytes hangs forever. Signature: "curl works, but only for small responses." Confirm with `ping -M do -s 1400 <host>`, fix by clamping MSS.

**conntrack exhaustion.** netfilter tracks every flow to do NAT and the table is finite (`sysctl net.netfilter.nf_conntrack_max` versus `/proc/sys/net/netfilter/nf_conntrack_count`). When it fills, new connections are dropped and `dmesg` says `nf_conntrack: table full, dropping packet`. On busy NAT gateways and Kubernetes nodes this looks like broad, random, cross-service packet loss with no application cause — check `dmesg` before believing anything else.

---

## The workflow (copy this)

The symptom names the layer. Do not skip steps.

1. **Classify the failure first.** `curl -v --max-time 5 http://host:port/` — `Connection refused` (immediate) means the port is closed and something sent an RST, go to 2; `Connection timed out` (hangs to the limit) means nothing answered at all, go to 4; `Could not resolve host` is DNS, go to 6; connects-then-hangs is accept-queue overflow, app deadlock, or PMTU, go to 5.

2. **Refused: is anything listening, and on which address?** `ss -lntp | grep :8080`. No row means the process is dead or listening elsewhere. A row showing `127.0.0.1:8080` when you connected from off-box is your answer: bind `0.0.0.0`. Refusal is *good news* — fast, honest, local.

3. **Refused remotely but fine locally?** Confirm inside first: `curl -v localhost:8080`. Local works and remote refused → loopback-bound, or something is RSTing in between. Local also fails → it is the app.

4. **Timeout: find where packets die.** `ip a` (do you have the address you think), `ip r get <dst>` (which interface and gateway), `mtr -T -P 8080 <host>` (where the path stops), `nc -vz <host> 8080` (bare TCP, no HTTP). Then check security groups / NACLs / nftables. A firewall set to DROP produces exactly this; REJECT would have given you step 2.

5. **Connects but hangs, or random timeouts under load: check the accept queue.**
   ```bash
   ss -lnt 'sport = :8080'                           # Recv-Q climbing toward Send-Q?
   nstat -az TcpExtListenOverflows TcpExtListenDrops # increasing?
   ```
   Rising `ListenOverflows` is proof. The queue is full because your app is not calling `accept()` fast enough — the fix is upstream (unblock the event loop, add workers, raise backlog *and* `somaxconn`), not in TCP. If the queue is clean, suspect PMTU: `ping -M do -s 1400 <host>`.

6. **DNS: ask the question your app asks, not the one dig asks.** `getent hosts api.internal` (the NSS path, identical to your app's) versus `dig +short api.internal` (DNS only). Disagreement is the diagnosis: `getent` works and `dig` fails → it is in `/etc/hosts`; `dig` works and `getent` fails → nsswitch, or a resolver never being asked; both work but the app fails → the app has its own resolver or cache (JVM, Go netdns, a sidecar).

7. **DNS slow but eventually works → search domains.** `cat /etc/resolv.conf`. High `ndots` plus multiple `search` entries means every lookup is N failed queries first. Confirm with `time getent hosts api.stripe.com.` (trailing dot) versus the bare name — fast with the dot and slow without means you found it.

8. **When nothing above explains it, watch the wire.** `tcpdump` does not lie.
   ```bash
   tcpdump -ni any -c 50 'tcp port 8080 and (tcp[tcpflags] & (tcp-syn|tcp-rst) != 0)'
   tcpdump -ni any -c 20 'udp port 53'   # every lookup, in order, with timing
   ```
   Repeated SYNs with no reply = dropped inbound. SYN then RST = refused. Repeated **SYN-ACKs from the server** = the accept queue ate the final ACK (step 5).

---

## Produce the artifact

A TCP server with a deliberately tiny, explicit backlog, so you can overflow it on purpose. Go's `net.Listen` does not expose the backlog, so drop to the syscalls — which also makes `socket`/`bind`/`listen`/`accept` concrete.

```go
// overflow.go — go mod init overflow && go get golang.org/x/sys/unix
package main

import (
	"fmt"
	"log"
	"net"
	"os"
	"time"

	"golang.org/x/sys/unix"
)

const (
	port       = 8080
	backlog    = 5               // tiny on purpose; real = min(this, somaxconn)
	slowAccept = 5 * time.Second // an app too busy to accept()
)

func must(what string, err error) {
	if err != nil {
		log.Fatalf("%s: %v", what, err)
	}
}

func main() {
	// socket() -> just an fd, like everything else in L03.
	fd, err := unix.Socket(unix.AF_INET, unix.SOCK_STREAM, 0)
	must("socket", err)

	// SO_REUSEADDR: rebind despite lingering TIME_WAIT sockets.
	// NOT SO_REUSEPORT (which would let a second process share the port).
	must("setsockopt", unix.SetsockoptInt(fd, unix.SOL_SOCKET, unix.SO_REUSEADDR, 1))

	// bind(0.0.0.0) — Addr stays zero. Set it to {127,0,0,1} to reproduce
	// the container trap: reachable from inside the netns only.
	must("bind", unix.Bind(fd, &unix.SockaddrInet4{Port: port})) // Addr{0,0,0,0}=0.0.0.0

	// listen() — the moment both queues come into existence.
	must("listen", unix.Listen(fd, backlog))
	fmt.Printf("listening 0.0.0.0:%d backlog=%d (effective = min(backlog, somaxconn))\n", port, backlog)

	ln, err := net.FileListener(os.NewFile(uintptr(fd), "listener"))
	must("FileListener", err)
	defer ln.Close()

	for {
		// The kernel has ALREADY completed handshakes while we sleep here.
		// Those connections sit in the accept queue, invisible to us.
		time.Sleep(slowAccept)

		conn, err := ln.Accept() // returns a NEW fd; the listener carries no data
		if err != nil {
			log.Printf("accept: %v", err)
			continue
		}
		fmt.Printf("accepted %s\n", conn.RemoteAddr())
		go func(c net.Conn) {
			defer c.Close()
			c.Write([]byte("HTTP/1.1 200 OK\r\nContent-Length: 3\r\n\r\nok\n"))
		}(conn)
	}
}
```

Run it, then observe and overflow it:

```bash
# --- terminal 1: the server
go run overflow.go

# --- terminal 2: baseline. Recv-Q=0 (empty), Send-Q=5 (capacity).
ss -lnt 'sport = :8080'
# State  Recv-Q Send-Q  Local Address:Port  Peer Address:Port
# LISTEN 0      5             0.0.0.0:8080       0.0.0.0:*

sysctl net.core.somaxconn        # if this is < 5, IT wins, not your backlog
nstat -az TcpExtListenOverflows TcpExtListenDrops   # snapshot BEFORE (cumulative)

# --- terminal 3: 100 connections as fast as possible, held open.
for i in $(seq 1 100); do (exec 3<>/dev/tcp/127.0.0.1/8080 && sleep 60) & done

# --- terminal 2: watch the accept queue saturate.
watch -n0.2 "ss -lnt 'sport = :8080'"
# LISTEN 6      5             0.0.0.0:8080       0.0.0.0:*
#        ^ Recv-Q EXCEEDS Send-Q -> overflowing right now

nstat -az TcpExtListenOverflows TcpExtListenDrops   # the proof
# TcpExtListenOverflows           94    0.0
# TcpExtListenDrops               94    0.0

# See the server retransmitting SYN-ACKs into the void:
tcpdump -ni lo -c 20 'tcp port 8080 and tcp[tcpflags] & tcp-syn != 0'
```

### Step-by-step trace

1. **`unix.Socket(AF_INET, SOCK_STREAM, 0)`** — kernel allocates a socket object and installs it at the lowest free fd (likely 3). Nothing on the network yet; `/proc/<pid>/fd` shows `socket:[inode]`.
2. **`SO_REUSEADDR`** — sets a flag `bind()` consults. Without it, restarting within 60s of a busy shutdown gives `EADDRINUSE` from TIME_WAIT sockets on that port.
3. **`unix.Bind(fd, 0.0.0.0:8080)`** — reserves the addr:port. `0.0.0.0` is a wildcard: match on any interface. Change it to `127.0.0.1` and the *identical program* becomes unreachable from outside its netns — the container trap, reproduced.
4. **`unix.Listen(fd, 5)`** — the pivot. The fd becomes passive: it can never carry data, only spawn new fds. The kernel allocates the SYN queue (`tcp_max_syn_backlog`) and the accept queue (`min(5, somaxconn)`). `ss -lnt` now shows `Send-Q 5`.
5. **A client SYNs** — kernel replies SYN-ACK; the entry lands in the **SYN queue**. Your app is asleep and knows nothing.
6. **Client's ACK arrives** — kernel moves it to the **accept queue**. The handshake is complete and the connection is ESTABLISHED on both sides. Your app *still* knows nothing. `Recv-Q` becomes 1.
7. **Five more clients** — `Recv-Q` reaches 5. The queue is full and your app has not run a line.
8. **Client #7's ACK arrives with the queue full** — the kernel **drops that ACK** (`tcp_abort_on_overflow=0`). `TcpExtListenOverflows++`. The entry stays in the SYN queue; the server retransmits its SYN-ACK. **Client #7 already believes it is connected** — it sent its ACK and TCP gives it no reason to doubt. It writes its request into a connection the server never finished, gets nothing back, times out. Your server logs zero errors, because from the application's perspective client #7 never existed.
9. **`ln.Accept()` finally runs** — pops the oldest entry, returns a new connected fd, `Recv-Q` drops by one. Under sustained load you never catch up and the counter climbs forever.
10. **Now fix it wrong, then right.** Raise `backlog` to 4096 and re-run: the counter climbs more slowly but still climbs, because a queue only buys time. Remove the `time.Sleep` and it stops entirely. The backlog is a shock absorber for bursts; it cannot fix an accept rate structurally below the arrival rate. That is the lesson in one experiment.

---

## Pitfalls

**1. Binding 127.0.0.1 inside a container**

**Symptom:** `docker run -p 8080:8080`, then `curl localhost:8080` from the host is refused — but `docker exec ... curl localhost:8080` works perfectly.
**What happens:** The container's netns has its own loopback. Its `127.0.0.1` and the host's are different interfaces sharing a number. The port forward delivers to the container's eth0, where nothing is bound. Loopback-bound means "this namespace only."
**Fix:** Bind `0.0.0.0`. Verify with `docker exec <c> ss -lnt` — a `127.0.0.1` Local Address is the bug. For .NET, `ASPNETCORE_URLS=http://0.0.0.0:8080`. The netns boundary is your isolation; you do not need loopback for that.

---

**2. Accept-queue overflow presenting as random client timeouts**

**Symptom:** A small percentage of requests time out under load. Server CPU is fine, logs clean, no errors, not reproducible at low traffic.
**What happens:** The accept queue filled because your app was not calling `accept()` fast enough, so the kernel dropped clients' final ACKs. Those clients think they connected, send requests, and wait. Your app never learns they existed, so it cannot log them. The silence is structural, not a logging gap.
**Fix:** `ss -lnt` (Recv-Q approaching or exceeding Send-Q) plus `nstat -az TcpExtListenOverflows`. Then find *why* accept is slow — blocked Node event loop, thread-pool starvation, GC pause. Raise backlog **and** `somaxconn` (min wins; `somaxconn` is per-netns so the container needs its own) to absorb bursts, but treat a persistently full queue as an application problem.

---

**3. ndots:5 tax on every external call in Kubernetes**

**Symptom:** External API calls from pods are 20–100ms slower than from a VM, CoreDNS CPU is high, NXDOMAIN counts are enormous.
**What happens:** `options ndots:5` means any name with <5 dots tries all ~4 search domains first. `api.stripe.com` (2 dots) costs 4 guaranteed NXDOMAINs before the real query — 8–10 packets with A+AAAA.
**Fix:** Trailing dot (`api.stripe.com.`), or `dnsConfig: options: [{name: ndots, value: "2"}]` on the pod, or NodeLocal DNSCache. Prove it: `time getent hosts api.stripe.com` versus `time getent hosts api.stripe.com.`

---

**4. "dig works but my app doesn't"**

**Symptom:** `dig myservice` returns the right address; the app reports "no such host." Or the reverse — `/etc/hosts` has an override `dig` cannot see, and you conclude DNS is broken.
**What happens:** `dig` is a DNS protocol tool: reads `resolv.conf` for a server, sends a packet. It ignores `nsswitch.conf`, `/etc/hosts`, systemd-resolved's cache, and mDNS. Your app calls `getaddrinfo`, which uses all of them. They answer different questions.
**Fix:** Debug with `getent hosts <name>`, which goes through NSS exactly as your app does. Reach for `dig` only once you have confirmed the DNS leg specifically is at fault. If they disagree, read `/etc/nsswitch.conf` and `/etc/hosts`.

---

**5. Ephemeral port exhaustion from unpooled clients**

**Symptom:** Under load, outbound calls fail with `EADDRNOTAVAIL` / "cannot assign requested address," while inbound traffic is fine.
**What happens:** You burned the ~28k ports in `ip_local_port_range` against one destination, most sitting in TIME_WAIT for 60s. Nearly always a client opening a fresh connection per request — `new HttpClient()` per call in .NET, an agent with `keepAlive: false`, or a Go `http.Transport` whose response bodies are never drained.
**Fix:** Pool and reuse. `IHttpClientFactory` in .NET, `keepAlive: true` in Node, one `http.Client` with a raised `MaxIdleConnsPerHost` in Go. Widening `ip_local_port_range` roughly doubles headroom and postpones the incident; it is not the fix.

---

**6. Misdiagnosing TIME_WAIT**

**Symptom:** `ss -s` shows 25,000 TIME_WAIT sockets. Someone proposes `tcp_tw_recycle=1` or an "urgent" sysctl change.
**What happens:** TIME_WAIT is correct behavior on the side that closed first, and on a *server's* listening port it is nearly free. `tcp_tw_recycle` does not exist — removed in Linux 4.12 — and when it did it broke every client behind a NAT.
**Fix:** Determine direction first: `ss -tn state time-wait`. Inbound to your listener → ignore, not your problem. Outbound → pooling bug (pitfall 5). Only then consider `tcp_tw_reuse=1`, which is client-side only and safe.

---

**7. musl versus glibc resolver differences on Alpine**

**Symptom:** Identical code and identical `resolv.conf` resolve fine on Debian and fail on Alpine — especially for large record sets, or names at the `ndots` boundary.
**What happens:** musl is a different resolver, not a smaller glibc. TCP fallback arrived only in **1.2.4** (Alpine 3.18+), so before that any truncated UDP response failed. It queries A and AAAA in parallel on one socket. For names with **at least** `ndots` dots it will not fall back to search domains where glibc would. It has no NSS, so `nsswitch.conf` is effectively ignored.
**Fix:** Check with `apk info musl`. Use Alpine 3.18+ minimum. If DNS is load-bearing and subtle, use `debian-slim` or a distroless glibc base — the image-size saving is not worth a resolver you cannot reason about. For Go, `GODEBUG=netdns=go` sidesteps libc entirely.

---

**8. Missing DNS caching and ignored TTL**

**Symptom:** Either CoreDNS is melting under query volume from a handful of pods, or a service keeps hitting a database IP decommissioned an hour ago.
**What happens:** Two opposite bugs, one root. glibc does **not** cache — no OS DNS cache on stock Linux unless systemd-resolved/nscd/dnsmasq provides one — and Node's `dns.lookup` does not cache either, so every connection re-resolves. Meanwhile the JVM caches and historically cached *forever*, and .NET's `SocketsHttpHandler` pins a resolved IP for the life of a pooled connection. Nothing honors TTL by default.
**Fix:** Over-querying → NodeLocal DNSCache, or `cacheable-lookup` in Node. Stale IPs → `networkaddress.cache.ttl=30` on the JVM, and `PooledConnectionLifetime = TimeSpan.FromMinutes(2)` on .NET's `SocketsHttpHandler` so pooled connections re-resolve and follow failovers.

---

## Coming from Windows

**A Windows `SOCKET` is not a file descriptor, and that is a genuine architectural split.** Winsock was bolted on beside the Win32 handle world rather than built into it. A `SOCKET` is technically a kernel handle, but you cannot pass it to `ReadFile`/`WriteFile` in the general case — you use `recv`/`send`/`WSARecv`, a parallel API with its own error space (`WSAGetLastError`, not `GetLastError`), its own init (`WSAStartup`), and its own close (`closesocket`, not `CloseHandle`). Two kinds of thing, two vocabularies.

On Linux there is one kind of thing. A socket **is** an fd, so `read`, `write`, `close`, `poll`, `dup2`, `fcntl`, and `select` work on it unmodified. That is why you can pipe a socket into `tee`, why `exec 3<>/dev/tcp/host/80` works in bash, why systemd can bind the port and hand your process fd 3 ready to go, and why "everything is a file" is an engineering property rather than a slogan. Every tool that manipulates fds works on sockets for free.

**IOCP versus epoll — proactor versus reactor.** The deepest difference, and it explains why the same C# behaves differently per OS. **epoll (Linux) = readiness / reactor**: the kernel says "fd 7 is readable now," and *you* then call `read()` into *your* buffer — two steps, notification then your syscall. **IOCP (Windows) = completion / proactor**: you call `WSARecv` up front, handing the kernel your buffer; it returns immediately, the kernel does the transfer itself, and it posts a completion packet when the bytes are **already there** — one step, you are told it is done, not that it is possible. IOCP is arguably the cleaner model (no second syscall, kernel-managed thread pool, no `EAGAIN` loop), and it is why Windows never needed an epoll.

This is why `async`/`await` in .NET maps unevenly. On Windows, `await socket.ReceiveAsync(...)` is a near-perfect fit: IOCP completion → task completion. On Linux, .NET runs its own epoll loop (`SocketAsyncEngine`) that takes a readiness event, performs the `read()` on your behalf, and *then* completes the `ValueTask` — synthesizing completion semantics on top of readiness semantics. Same source, two kernel models, an emulation layer on one. libuv does the identical trick in reverse for Node, presenting one callback API over epoll, kqueue, and IOCP.

**`ss` replaces `netstat` / `Get-NetTCPConnection`.** Your muscle memory maps cleanly:

| Windows | Linux |
|---|---|
| `netstat -ano` | `ss -tunap` |
| `Get-NetTCPConnection -State Listen` | `ss -lntp` |
| `netstat -ano \| findstr :8080` | `ss -lntp 'sport = :8080'` |
| `Get-NetIPAddress` / `ipconfig` | `ip a` |
| `Get-NetRoute` / `route print` | `ip r` |
| `Test-NetConnection host -Port 443` | `nc -vz host 443` |
| `Resolve-DnsName` | `dig` / `getent hosts` |
| `ipconfig /flushdns` | `resolvectl flush-caches` (**if** resolved runs) |
| `ipconfig /displaydns` | no equivalent — usually no cache exists |

There is no Linux `netstat` row on purpose: it is deprecated and frequently absent from containers. Learn `ss` directly.

**The DNS cache difference will actually bite you.** Windows runs a **DNS Client service** (`dnscache`) that caches every lookup machine-wide, honoring TTL, always on. You have spent years with an OS-level DNS cache underneath everything. Stock Linux has **no DNS cache at all** — glibc's `getaddrinfo` does not cache, and unless systemd-resolved, nscd, or dnsmasq is present, *every lookup* is a network round trip. Concretely: a Node service doing 1000 req/s to one upstream with a non-caching agent issues 1000 DNS queries per second — and on Kubernetes with `ndots:5`, 5000/s, 4000 of them NXDOMAIN. On Windows the OS cache would have silently rescued that code; on Linux nothing rescues you. This is also why `ipconfig /flushdns` has no real counterpart: there is usually nothing to flush.

**Hosts file:** `C:\Windows\System32\drivers\etc\hosts` → `/etc/hosts`, same format and purpose. But on Linux it is consulted only because `/etc/nsswitch.conf` says `hosts: files dns` — the order is configuration, not a hardcoded rule, and on musl there is no nsswitch at all.

**Ports:** Windows' ephemeral range (`netsh int ipv4 show dynamicport tcp`) is 49152–65535, ~16k; Linux's `net.ipv4.ip_local_port_range` defaults to 32768–60999, ~28k. Ports below 1024 are privileged and need root or `CAP_NET_BIND_SERVICE` — which is why containers so often serve on 8080 rather than 80.

---

## Terms used

**Socket** — a kernel communication endpoint exposed as a file descriptor. Every fd operation from L03 applies.

**SYN queue** — half-open connections awaiting the client's final ACK. Sized by `net.ipv4.tcp_max_syn_backlog`.

**Accept queue** — fully-handshaked connections the kernel completed and your app has not yet `accept()`ed. Sized by `min(backlog, net.core.somaxconn)`.

**Backlog** — the argument to `listen()`. Silently capped by `somaxconn`; the smaller wins.

**ListenOverflows** — kernel counter (`nstat -az TcpExtListenOverflows`) incremented when a final ACK is dropped because the accept queue was full. Proof of overflow.

**Ephemeral port** — a source port auto-assigned to outbound `connect()` from `net.ipv4.ip_local_port_range`; exhaustion returns `EADDRNOTAVAIL`. Bounded per **4-tuple** (`src_ip, src_port, dst_ip, dst_port`), so the limit is per-destination, not global.

**TIME_WAIT** — the 60s (2×MSL) state entered by whichever side closes first; absorbs stray duplicates and enables final-ACK retransmission.

**SO_REUSEADDR / SO_REUSEPORT** — rebind a port despite TIME_WAIT sockets, versus letting multiple sockets share one addr:port with kernel load-balancing and a separate accept queue each.

**epoll** — Linux's O(1) readiness notifier; the primitive under libuv, Go's netpoller, and .NET's `SocketAsyncEngine`. **Level-triggered** re-reports until drained; **edge-triggered** reports once, so you must read to `EAGAIN` or hang.

**IOCP** — Windows I/O Completion Ports: a completion/proactor model where the kernel fills your buffer and reports done, versus epoll's readiness/reactor model.

**getaddrinfo** — the POSIX name resolution call. Goes through NSS: hosts file, DNS, whatever `nsswitch.conf` lists. What your app calls; not what `dig` does.

**nsswitch.conf** — configures which sources answer lookups and in what order (`hosts: files dns`). Ignored by `dig`; absent on musl.

**ndots** — the `resolv.conf` threshold; names with fewer dots try every `search` domain before being tried literally. Kubernetes defaults to 5.

**PMTU black hole** — path MTU discovery broken by a firewall dropping ICMP Fragmentation Needed. Handshakes and small responses work; anything larger hangs.

**conntrack** — netfilter's connection tracking table for NAT. When full, packets drop and `dmesg` reports `table full`.

---

## Going deeper

### Immediately relevant
- [listen(2) man page](https://www.man7.org/linux/man-pages/man2/listen.2.html) — the authoritative statement that backlog is silently capped by `somaxconn`, and that the default became 4096 in Linux 5.4.
- [tcp(7) man page](https://man7.org/linux/man-pages/man7/tcp.7.html) — every TCP sysctl in one place, including `tcp_tw_reuse` and the keepalive triad, with the kernel's own caveats.
- [ss(8) man page](https://man7.org/linux/man-pages/man8/ss.8.html) — the filter language (`sport = :8080`, `state time-wait`) that turns `ss` from a dump into a query tool.
- [SYN packet handling in the wild (Cloudflare)](https://blog.cloudflare.com/syn-packet-handling-in-the-wild/) — the definitive walkthrough of both queues and exactly what overflow drops; the source for the mechanism above.
- [Kernel IP sysctl reference](https://docs.kernel.org/networking/ip-sysctl.html) — the primary source to check before applying any sysctl advice from a blog post.

### Variations worth building
- Rerun the artifact with `SO_REUSEPORT` and four processes sharing `:8080`, each with its own accept queue. Kill one mid-load and watch the queued-but-unaccepted connections die — the drain problem, made visible.
- Set `tcp_abort_on_overflow=1` and rerun the overflow. Clients now get an RST — a fast, loud "connection reset" instead of a mysterious hang. Consider why the kernel does not default to the honest failure.
- Point the server at `127.0.0.1`, containerize it, and reproduce the trap end to end. Then fix it and diff `docker exec <c> ss -lnt` before and after.
- Add `search` domains and `options ndots:5` to a container's `/etc/resolv.conf`, then run `tcpdump -ni any 'udp port 53'` while curling an external name. Count the NXDOMAINs, add a trailing dot, count again.
- Build the same image on `alpine` and `debian-slim` and resolve a name with a large record set. The musl/glibc split stops being abstract.

### Further reading
- [Coping with the TCP TIME-WAIT state on busy Linux servers (Vincent Bernat)](https://vincent.bernat.ch/en/blog/2014-tcp-time-wait-state-linux) — still the best treatment of why TIME_WAIT is usually not your bug, and why `tcp_tw_recycle` was always a trap.
- [musl: functional differences from glibc](https://wiki.musl-libc.org/functional-differences-from-glibc.html) — from the musl authors: resolver, search-domain, and NSS differences stated plainly rather than as folklore.
- [musl TCP fallback commit](https://git.musl-libc.org/cgit/musl/commit/?id=51d4669fb97782f6a66606da852b5afd49a08001) — the actual 1.2.4 change that ended the truncated-response failure; useful for dating an Alpine base image against the bug.
- [Kubernetes ndots and application performance (Pracucci)](https://pracucci.com/kubernetes-dns-resolution-ndots-options-and-why-it-may-affect-application-performances.html) — the article that made the ndots:5 tax widely understood, with measurements.
- [Go net package docs — resolver selection](https://pkg.go.dev/net) — the exact runtime conditions under which Go abandons the pure-Go resolver for cgo, plus the `GODEBUG=netdns` flags.
- [getaddrinfo(3)](https://man7.org/linux/man-pages/man3/getaddrinfo.3.html) and [nsswitch.conf(5)](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) — the two pages that explain why `dig` and your application disagree.
- [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html) — read the "Level-triggered and edge-triggered" section; it contains the canonical starvation example.

### Bridge to L08
You now know the mechanisms and the counters. L08 is about **seeing** — the toolkit that answers "what is this process actually doing right now." `/proc/<pid>/` as the kernel's live API (`fd/`, `status`, `net/tcp` — the file `ss` replaced), `strace` to watch the `accept()`/`epoll_wait` loop from this lesson in real time on a live process, `lsof` to map fds back to sockets and files, `top`/`htop` for pressure, `dmesg` for the kernel's own complaints (the `nf_conntrack: table full` line lives there), and `journald` for the rest. When you can `strace -e trace=accept4,epoll_wait` a hung server and watch it *not* call `accept()`, the accept-queue overflow stops being a theory and becomes something you can point at.
