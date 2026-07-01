# Your First Tailnet: What Tailscale Actually Is
> **Overlay mesh VPN**: every device gets a stable private IP and talks directly to every other device, no matter where in the world it is.

**Tier:** Beginner  ·  **Lesson handle:** Install Tailscale on two devices, log in with the same identity, and ping one from the other by its 100.x address — then read `tailscale status` and explain what each device row means.

---

## Intuition

Imagine you and a colleague both plug extension cords into the same power strip. Doesn't matter that you're in different cities, or that your colleague's building has a completely different electrical grid — the strip is a shared bus, and anything plugged into it reaches anything else on it.

That's Tailscale. It creates a **virtual private network** — not a physical cable, but a software layer — that makes your laptop in a coffee shop, your home server, your cloud VM in Frankfurt, and your phone on LTE all behave as if they share one private Ethernet segment. Each device gets a stable address in the `100.64.0.0/10` range (something like `100.73.41.22`), and that address never changes, no matter which Wi-Fi network the device is currently on.

Now contrast that with how most people picture a "VPN." The classic corporate VPN is a **hub-and-spoke** design: every device tunnels all its traffic to a central server (the hub), and that server routes it onward. If your laptop in London wants to reach a server in Dublin, the traffic physically travels London → New York hub → Dublin. The hub is a bottleneck, a single point of failure, and a latency tax. It also means someone has to operate that hub, keep it patched, and make sure it doesn't fall over when the whole company logs in Monday morning.

Tailscale is a **mesh**: London talks directly to Dublin, peer-to-peer. There is a central server — Tailscale's *coordination server* — but it only does bookkeeping: handing out cryptographic identities, publishing each node's public key, and distributing policy. Your actual data never touches it. The coordination server never sees your traffic; it only ensures that every node knows how to reach every other node. This distinction between the *control plane* (the coordination server) and the *data plane* (the actual encrypted tunnels between peers) is the single most important idea in Tailscale. You will see it again in every subsequent lesson.

The set of all devices that belong to the same Tailscale account is called a **tailnet**. Think of it as your private internet — a mini internet that exists only for the devices you choose to enroll.

---

## What's Actually Happening

### The address space

Tailscale allocates addresses from `100.64.0.0/10`, the CGNAT range reserved by RFC 6598. This is not routable on the public internet, which means your Tailscale IPs are invisible to external observers but also cannot accidentally collide with normal public traffic. The range gives roughly 4 million addresses, enough for any reasonable tailnet. Tailscale assigns each device one IPv4 address and one IPv6 address (in the `fd7a:115c:a1e0::/48` range); for day-to-day use you mostly interact with the `100.x.y.z` form.

Crucially, these addresses are **stable**. The same device always gets the same address, regardless of whether it is on home Wi-Fi, a corporate network, 4G, or sitting in a datacenter. This is different from DHCP addresses that change every day. It is also different from the public IPs your ISP assigns, which may be shared or rotated. Your Tailscale IP is yours for the lifetime of that device's enrollment.

### Identity via your existing SSO

Tailscale deliberately does not have its own username-and-password system. There are no Tailscale passwords. Instead, you authenticate through an existing **identity provider**: Google, Microsoft (Entra ID / Azure AD), GitHub, Okta, OneLogin, or any provider that speaks OpenID Connect (OIDC). When you run `tailscale up` on a device, it opens a browser tab, you log in with your Google account (or whichever provider your tailnet uses), and that login grants the device a cryptographic certificate tied to your identity.

The implications are significant. Your Tailscale identity *is* your Google identity (or GitHub identity, etc.). Revoke someone's Google Workspace account, and their Tailscale devices become unauthenticated — no separate deprovisioning step. This will matter a lot more once you reach Lesson 4 (auth keys, tags, and device lifecycle), but for now just internalize: **Tailscale identity = your SSO identity**.

### The coordination server's actual job

When a new device logs in, it generates a WireGuard key pair locally. The private key never leaves the device. The device sends its public key to Tailscale's coordination server, along with its current IP addresses. The coordination server distributes that public key to every other device in the same tailnet. Every other device now knows how to initiate an encrypted tunnel to the new device — and vice versa.

The coordination server also holds your **access policy**: the rules that say which devices can talk to which other devices on which ports. When you change a policy rule in the admin console, the coordination server pushes the new policy to all connected devices within seconds.

What the coordination server does *not* do: handle any of your application data. When your laptop pings your home server, the ICMP packets go directly from your laptop to your home server through an encrypted WireGuard tunnel. They do not pass through Tailscale's servers.

### WireGuard underneath

The encrypted tunnels themselves are WireGuard tunnels. WireGuard is a modern, lean VPN protocol that lives in the Linux kernel (and in userspace on other platforms). It uses contemporary cryptography (Curve25519, ChaCha20-Poly1305, BLAKE2s) and has an unusually small, auditable codebase. Tailscale builds on top of WireGuard and adds everything WireGuard deliberately leaves out: key distribution, peer discovery, NAT traversal, access control, and a user-friendly enrollment flow. You will go deep on WireGuard in Lesson 2; for now, just know that each `100.x ↔ 100.y` connection is a WireGuard tunnel, and WireGuard is the reason that tunnel is fast and cryptographically sound.

### Peer-to-peer vs relayed

Tailscale tries hard to establish a **direct** encrypted connection between any two nodes. Most of the time it succeeds, even across NAT and firewalls, using a combination of STUN (a protocol that lets a device learn its public IP and port) and hole-punching. When a direct path is genuinely impossible — both nodes are behind symmetric NAT that cannot be traversed — Tailscale falls back to its **DERP** relay servers (Designated Encrypted Relay for Packets). DERP connections are still end-to-end encrypted; the relay server can forward packets but cannot read them. Lesson 8 covers this machinery in depth.

---

## The Workflow (Copy This)

This procedure assumes you have two machines: call them **machine-A** (e.g., your laptop) and **machine-B** (e.g., a second laptop, a Raspberry Pi, a cloud VM, or your phone). Both need internet access. The procedure is identical on any platform; the install step differs by OS.

**Step 1 — Create a Tailscale account**

1. Go to [https://login.tailscale.com/start](https://login.tailscale.com/start).
2. Click "Sign up" and choose your identity provider (Google, GitHub, Microsoft, etc.).
3. Complete the OAuth flow. Tailscale creates a new tailnet associated with your identity.

You now have an empty tailnet and an admin console at [https://login.tailscale.com/admin](https://login.tailscale.com/admin).

**Step 2 — Install Tailscale on machine-A**

Choose the method for your OS:

- **macOS**: Download the Mac app from [tailscale.com/download](https://tailscale.com/download) or install via `brew install tailscale`. There are two macOS variants (app store version and a network extension variant); either works for this exercise.
- **Linux**: Run the official one-liner:
  ```bash
  curl -fsSL https://tailscale.com/install.sh | sh
  ```
  This adds Tailscale's package repository and installs the daemon. Check the current docs at [tailscale.com/docs/install/linux](https://tailscale.com/docs/install/linux) if you prefer manual steps or a specific distro package.
- **Windows**: Download the installer from [tailscale.com/download](https://tailscale.com/download). It installs a system service and a tray icon.
- **iOS / Android**: Install from the App Store or Google Play.

**Step 3 — Authenticate machine-A**

On Linux or macOS (CLI):
```bash
sudo tailscale up
```

Tailscale prints a URL. Open it in a browser on any device, log in with the same identity provider you used in Step 1, and click "Connect." On macOS with the GUI app, or on Windows, the app opens the browser automatically when you click "Log in."

Once authenticated, the terminal returns (or the tray icon changes to connected). Verify:
```bash
tailscale status
```

You should see one row — machine-A itself — with a `100.x.y.z` address and the state `active; direct …` or similar.

**Step 4 — Note machine-A's Tailscale IP**

```bash
tailscale ip -4
```

This prints just the IPv4 address, e.g., `100.73.41.22`. Write it down or copy it. You will use it from machine-B.

**Step 5 — Install and authenticate machine-B**

Repeat Steps 2 and 3 on machine-B using the **same identity provider and the same account**. If machine-B is a Linux server with no browser, `tailscale up` prints a URL — paste that URL into a browser on any device where you are already logged in, then click "Connect."

**Step 6 — Verify both machines appear in the admin console**

Go to [https://login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines). You should see both machine-A and machine-B listed with their `100.x` addresses and a green "Connected" indicator. If a machine shows as offline, it simply means its Tailscale daemon is not running — start it with `sudo tailscale up` (Linux) or launch the app (macOS/Windows).

**Step 7 — Ping machine-A from machine-B**

On machine-B, use the Tailscale-aware ping:
```bash
tailscale ping 100.73.41.22
```
(substitute machine-A's actual address)

You should see output like:
```
pong from machine-a (100.73.41.22) via DERP(nyc) in 42ms
pong from machine-a (100.73.41.22) via 203.0.113.55:41641 in 8ms
```

The first line shows an initial relay bounce (DERP) before the direct path was established. The second line shows the direct peer-to-peer WireGuard connection. Subsequent pings will consistently use the direct path.

You can also use regular ICMP ping:
```bash
ping 100.73.41.22
```

Both work. `tailscale ping` gives you extra diagnostic information (direct vs relayed, latency, which DERP region was used).

**Step 8 — Read `tailscale status` and understand it**

Run on either machine:
```bash
tailscale status
```

Expected output shape:
```
100.73.41.22   machine-a            ben@example.com  linux   active; direct 203.0.113.55:41641, tx 14820 rx 5240
100.91.8.15    machine-b            ben@example.com  linux   -
```

Each row is one device in your tailnet. The columns are:
- **Tailscale IP**: the `100.x.y.z` address assigned to that device.
- **Hostname**: the device name as registered (usually the machine's hostname at enrollment time; rename it in the admin console if you want something cleaner).
- **User**: the identity the device was authenticated as (your SSO email).
- **OS**: reported operating system.
- **Connection state**: for the local device, shows `active; direct <public-endpoint>` when a direct WireGuard path exists, `active; relay <DERP-region>` when using a relay, or `-` for peers where no connection has been established yet (which is fine — connections are on-demand).

---

## Produce the Artifact

Fill in this template for your tailnet. You should be able to complete every field after finishing the workflow above.

```
My tailnet summary
==================

Identity provider: _______________  (e.g., Google, GitHub)

Device 1 (machine-A)
  Hostname:          _______________
  Tailscale IPv4:    100.___.___.___ 
  OS:                _______________
  Connection state from machine-B's `tailscale status`:
                     _______________

Device 2 (machine-B)
  Hostname:          _______________
  Tailscale IPv4:    100.___.___.___ 
  OS:                _______________

Ping result (from machine-B → machine-A):
  First pong (relay):   via DERP(___) in ___ ms
  Second pong (direct): via ___:___ in ___ ms

Admin console URL of my machines page:
  https://login.tailscale.com/admin/machines
```

Once every field is filled in, you have completed the artifact for this lesson.

---

## Pitfalls

**The browser URL expires before you open it.**
When `tailscale up` prints an authentication URL on a headless server, the URL has a limited time window. If you wait too long, it will be rejected. Run `tailscale up` again to get a fresh URL. The device is not permanently blocked — just re-initiate enrollment.

**Machine-B cannot ping machine-A, even though both appear in the admin console.**
The most common cause is a local firewall on machine-A that blocks ICMP. On Linux, check `sudo ufw status` or `sudo iptables -L`. Tailscale traffic arrives on the `tailscale0` network interface; ensure your firewall accepts traffic on that interface. On Windows, Windows Defender Firewall may need a rule to allow ICMPv4 inbound.

**`tailscale status` shows the remote peer as offline or `-`.**
This is normal until you actually try to communicate with that peer. Tailscale establishes connections on demand, not proactively. Run `tailscale ping <peer-ip>` to initiate a connection, then re-run `tailscale status`.

**Machine stays in relay (DERP) and never goes direct.**
Give it a few seconds — the transition from relay to direct typically takes one to three seconds as Tailscale's path discovery completes. If it never goes direct after 30 seconds, it means both machines are behind NAT that Tailscale cannot traverse with hole-punching (symmetric NAT). The relay still works and is still end-to-end encrypted; you are not losing security, only some latency. Lesson 8 explains why this happens and what you can do about it.

**`tailscale up` says "already connected" but pings fail.**
The daemon may have a stale connection state. Try `sudo tailscale down && sudo tailscale up` to force re-authentication and reconnection. On macOS/Windows, quit the app and relaunch it.

**Both machines enrolled but under different identities.**
If you accidentally used a different Google account on machine-B than on machine-A, they will be in different tailnets and will not see each other at all. Log out of machine-B with `sudo tailscale logout`, then re-run `sudo tailscale up` and authenticate with the same account as machine-A.

**CGNAT conflict: your physical network is already using `100.64.x.x` addresses.**
Some ISPs use the CGNAT range for their infrastructure, and some home routers are configured to assign addresses from it. If your LAN already routes `100.64.0.0/10`, Tailscale addresses may be unreachable. Tailscale's documentation on CGNAT conflicts explains the options, which include configuring your router to use a different private range. Check `tailscale.com/docs/reference/troubleshooting/network-configuration/cgnat-conflicts` for current remediation steps.

**Machine removed from tailnet after idle timeout.**
Tailscale's default key expiry (set at the tailnet level) will eventually invalidate a device's credentials, causing it to show as expired in the admin console. You can re-authenticate with `tailscale up` and then approve it in the console, or disable key expiry for specific devices in the admin console. Lesson 4 covers key expiry and the device lifecycle in detail.

---

## Terms Used

**Tailnet**
The set of all devices enrolled under the same Tailscale account. Every device in a tailnet can potentially reach every other device, subject to access policy rules.

**CGNAT range**
Carrier Grade NAT, the IPv4 address block `100.64.0.0/10` defined by RFC 6598. Tailscale uses this range for its overlay addresses. The block is not routable on the public internet.

**Overlay network**
A virtual network built on top of an existing physical network (the internet). The overlay creates the illusion of a single flat private network even though the underlying physical paths vary.

**Mesh VPN**
A VPN topology where every node can communicate directly with every other node, rather than routing all traffic through a central hub. Tailscale is a mesh VPN.

**Hub-and-spoke VPN**
The traditional VPN topology: all client traffic is tunneled to a central server (the hub) which then routes it onward. OpenVPN and most corporate VPN appliances use this model.

**Coordination server**
Tailscale's central server, hosted at `controlplane.tailscale.com`. It distributes cryptographic public keys, access policy, and peer addresses. It is part of the *control plane* and never sees user data.

**Control plane**
The component responsible for configuration, key distribution, and policy. In Tailscale, this is the coordination server. It answers the question: "Who is allowed to talk to whom, and how do they find each other?"

**Data plane**
The component that carries actual user data. In Tailscale, this is the encrypted WireGuard tunnels between devices. It answers the question: "How does a packet travel from A to B?"

**WireGuard**
The VPN protocol underlying Tailscale's encrypted tunnels. WireGuard is lean, modern, and uses public-key cryptography. Each peer's private key stays on that device; only public keys are shared.

**DERP (Designated Encrypted Relay for Packets)**
Tailscale's relay servers, used when a direct WireGuard connection cannot be established due to NAT or firewalls. Traffic relayed through DERP remains end-to-end encrypted — the relay sees ciphertext only.

**Direct connection**
A peer-to-peer WireGuard path established directly between two nodes, without any relay. This is the preferred path; Tailscale always tries to achieve it.

**Identity provider (IdP)**
An external service that authenticates users via OAuth 2.0 / OIDC. Tailscale supports Google, GitHub, Microsoft Entra ID, Okta, OneLogin, and custom OIDC providers. There are no native Tailscale passwords.

**`tailscale up`**
The CLI command that starts the Tailscale daemon and initiates authentication. Running it on an unenrolled device generates a login URL; running it on an enrolled device reconnects.

**`tailscale status`**
The CLI command that shows every device in your tailnet visible to the local node, along with Tailscale IPs, owner identities, connection state, and bandwidth counters.

**`tailscale ping`**
A diagnostic command that probes a peer using Tailscale's DISCO protocol. Unlike plain ICMP ping, it reports whether the connection is direct or relayed, which DERP region is involved, and round-trip latency.

**`tailscale ip`**
A CLI command that prints the local device's Tailscale IP address(es). `tailscale ip -4` prints only the IPv4 address.

**Admin console**
The web UI at `login.tailscale.com/admin`. It shows all enrolled devices, lets you manage access policy, and is the authoritative view of your tailnet's state.

---

## Going Deeper

You now have a working two-node tailnet and a concrete mental model: Tailscale is an overlay mesh that gives each device a stable `100.x` address, authenticates through your existing SSO, and routes traffic peer-to-peer without a data-plane hub.

Several questions naturally arise. Why is WireGuard so much better than older VPN protocols? What does "key-based encryption" actually mean, and what does it guarantee? If there are no central servers carrying your data, how do two nodes even find each other and agree on encryption keys?

These questions are exactly what **Lesson 2 — The WireGuard Foundation and the Mesh Model** addresses. You will learn how WireGuard's public-key design works, why the mesh topology scales better than hub-and-spoke, and how Tailscale uses WireGuard as a primitive rather than as a finished product. The key insight of Lesson 2 is that each node holds its own private key and that the data plane is therefore end-to-end encrypted by construction — not by policy, not by configuration, but by the mathematics of the key exchange. Understanding that will make everything about Tailscale's security model (Lesson 10) click into place.
