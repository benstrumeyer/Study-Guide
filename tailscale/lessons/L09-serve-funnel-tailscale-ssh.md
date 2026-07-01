# Exposing and Accessing Services: Serve, Funnel, and Tailscale SSH
> **Tailscale as a platform**: Publish services privately, optionally open them to the world, and replace scattered SSH keys with identity-driven access — all governed by the same policy file.

**Tier:** Expert  ·  **Lesson handle:** Use Serve to expose an internal web app over HTTPS to the tailnet, then decide whether Funnel is appropriate to make it public; separately, configure Tailscale SSH so access is governed by a policy rule keyed on identity and tags rather than distributed SSH keys.

---

## Intuition

Think of Tailscale's three application-layer features as three concentric circles of exposure.

The innermost circle is **Tailscale SSH**: it replaces the question "does this machine trust this SSH key?" with "does this node's identity satisfy a rule in the tailnet policy file?" No key files to distribute, no `authorized_keys` to audit, and the same grant model you already use for network access.

The middle circle is **Tailscale Serve**: it publishes a local port (or a file, or static text) to the rest of your tailnet — and *only* your tailnet — over automatic HTTPS. Think of it as an nginx reverse proxy that provisions its own TLS certificate, is visible only inside the mesh, and requires zero firewall config.

The outermost circle is **Tailscale Funnel**: it punches one small, deliberate hole through the edge so that anyone on the public internet can reach that same service. The traffic still flows through an encrypted Tailscale relay — the relay server never decrypts it — but the URL is publicly resolvable.

The concrete analogy: imagine you run a web app on your laptop.

- With **Serve**, you staple a sticky note on the inside of your apartment door. Everyone who has a key to your building (tailnet members) can read it; strangers outside cannot.
- With **Funnel**, you move that sticky note to the building's public lobby glass. Anyone walking by can read it, but the building's security cameras (Tailscale's relay) watch who enters and the content is still tamper-proof.
- With **Tailscale SSH**, you replace the lock on your apartment door with a face-recognition system that checks your company's HR directory. No more spare keys hiding under the mat.

Understanding which circle is appropriate for which problem — and the tradeoffs of each — is the expert skill this lesson builds.

---

## What's actually happening

### Tailscale Serve

When you run `tailscale serve 3000`, the Tailscale daemon starts a local TLS reverse proxy that:

1. Listens on port 443 at your device's MagicDNS name (e.g., `laptop.tailnet-name.ts.net`).
2. Forwards inbound HTTPS connections to `http://localhost:3000`.
3. Terminates TLS using a certificate provisioned through a DNS-01 ACME challenge. Your device generates a private key, the Tailscale control plane sets the necessary DNS TXT record, and Let's Encrypt (or Tailscale's configured CA) issues the cert. The private key never leaves your device.

Access is restricted to tailnet members by construction: the MagicDNS name resolves to your Tailscale IP, which is unreachable from the public internet. Your existing ACL/grants rules apply — if a tailnet node can't reach your device's Tailscale IP on port 443, it can't use Serve either.

Serve supports three source types beyond proxying a local port:

- **Port proxy** (`tailscale serve 3000`): reverse-proxies a local HTTP/HTTPS listener.
- **Static files/directory** (`tailscale serve /path/to/dir`): serves a directory tree over HTTPS.
- **Plain text** (`tailscale serve text:"hello"`): returns a literal string.

The daemon can run a Serve config persistently in the background with `--bg` (background). Without `--bg`, the serve terminates when the command exits. For production-style setups, `--bg` or a system service wrapping the CLI is the right approach.

You can inspect the current Serve state at any time:

```
tailscale serve status
```

And tear down a specific served port:

```
tailscale serve --https=443 --bg off
```

### Tailscale Funnel

Funnel extends Serve by making your endpoint publicly reachable. When you run `tailscale funnel 3000`, Tailscale's infrastructure:

1. Advertises your `device-name.tailnet-name.ts.net` hostname in public DNS, pointing to one of Tailscale's relay (Funnel) servers.
2. When a public client connects to that hostname on port 443 (or 8443 or 10000 — the only three allowed), the relay server opens an encrypted WireGuard-tunneled TCP connection back to your device.
3. Traffic transits as an opaque encrypted tunnel; the relay server acts as a TCP passthrough and cannot read the payload.
4. On your device, the Tailscale daemon decrypts and forwards to your local service.

Key constraints to internalize:

- **Three allowed ports only**: 443, 8443, 10000. You cannot expose arbitrary ports.
- **TLS is mandatory**: Funnel only works over TLS-encrypted connections; you cannot funnel raw TCP without TLS.
- **Your real IP is hidden**: the relay's IP appears in DNS, not your device's.
- **Policy file requirement**: your tailnet policy must include the `funnel` node attribute for the source tag/node. If it's absent, the CLI will prompt you or error.
- **Available on all plans** (check current docs for any per-plan bandwidth or session limits).

**PROXY protocol for real client IPs**

By default, your backend sees the relay server's IP as the client address, not the original visitor's IP. If your application needs the real source IP (for rate limiting, geo-blocking, logging), you can tell Funnel to prepend a PROXY protocol v1 header:

```
tailscale funnel --set-path / --proxy-protocol=v1 3000
```

Your backend must be configured to parse and trust PROXY protocol headers (nginx: `proxy_protocol on;`, Caddy: `servers { listener_wrappers { proxy_protocol } }`). Never trust PROXY headers from untrusted sources — only enable this when you control the full path from Funnel to your backend.

### Tailscale SSH

Traditional SSH trusts keys. A server holds `authorized_keys`; a client holds a private key file. This model scatters trust across every machine you manage. Rotating access means touching every `authorized_keys` on every host.

Tailscale SSH replaces this with identity-plane trust. When you enable it on a host:

```
tailscale set --ssh
```

The Tailscale daemon begins intercepting TCP connections to port 22 on the device's Tailscale IP. Instead of handing off to `sshd` for key verification, it authenticates the connection using the connecting node's WireGuard identity — the same keys that already secure all Tailscale traffic. The SSH handshake still happens (you get normal SSH terminal behavior), but authentication is resolved by the control plane against your tailnet policy file's `ssh` block, not against a local `authorized_keys` file.

What this means in practice:

- A user connecting with `ssh user@device.tailnet-name.ts.net` is authenticated by virtue of already being a valid tailnet member with the right policy grant. No key pair needed on the client.
- You can still use conventional `sshd` in parallel — Tailscale SSH intercepts only connections arriving on the Tailscale IP; connections to the machine's public IP still go to `sshd`.
- Revoking someone's tailnet membership (or adjusting the policy) instantly revokes their SSH access. No key rotation ceremony required.

#### The SSH policy block

SSH rules live in the tailnet policy file under the `"ssh"` key. Each rule has four required fields and several optional ones:

```jsonc
{
  "ssh": [
    {
      "action": "accept",          // "accept" or "check"
      "src":    ["group:engineers"],
      "dst":    ["tag:dev"],
      "users":  ["autogroup:nonroot"]
    },
    {
      "action":      "check",
      "src":         ["group:sre"],
      "dst":         ["tag:prod"],
      "users":       ["ubuntu", "root"],
      "checkPeriod": "20h"
    }
  ]
}
```

**`action`**

- `"accept"` — the connection is allowed immediately, relying solely on the tailnet identity already established. The user does not need to touch their browser.
- `"check"` — before the session is granted, Tailscale requires the user to complete an identity provider authentication (which may include MFA). Once verified, the grant is cached for the `checkPeriod` duration (default 12 hours). Use `"check"` for anything running as root or reaching production systems.

**`src`** — who is allowed to initiate. Accepts users (`alice@example.com`), groups (`group:sre`), tags (`tag:ci`), or `autogroup:member`.

**`dst`** — which devices can be connected to. Can be tags (`tag:prod`), `autogroup:self` (a user can SSH into their own devices), or a specific device name. Cannot be bare `*`.

**`users`** — which Unix usernames on the destination host are permissible.

- `"autogroup:nonroot"` — any non-root user, the least-privileged sensible default.
- A literal username like `"ubuntu"` or `"root"`.
- `"localpart:*@example.com"` — maps the email's local part to a matching Unix username (Premium/Enterprise plans; check current docs for availability).

**`checkPeriod`** — only meaningful with `action: "check"`. Ranges from 1 minute to 168 hours (one week). The special value `"always"` forces a fresh identity-provider authentication on every connection — useful for the highest-sensitivity targets.

#### Check mode in practice

When a user hits a `"check"` rule, the Tailscale client on their machine opens a browser window to the identity provider. After successful authentication (and MFA if required by the IdP), the session is established. This is not a separate second factor added by Tailscale — it delegates entirely to whatever your SSO enforces, so if your IdP requires a hardware key for admin logins, check mode inherits that requirement automatically.

The `checkPeriod` countdown is per-user, per-device-pair. A single successful check opens access to that specific destination for the duration, without re-prompting for subsequent connections in the window.

#### Session recording

For compliance and audit, Tailscale SSH can stream session recordings to a dedicated recorder node. Recordings capture all terminal output (not keystrokes — what appears on screen, not what was typed). The format is asciinema-compatible newline-delimited JSON, making recordings text-searchable.

Configure recording per SSH rule:

```jsonc
{
  "action":          "check",
  "src":             ["group:sre"],
  "dst":             ["tag:prod"],
  "users":           ["ubuntu", "root"],
  "checkPeriod":     "20h",
  "recorder":        ["tag:recorder"],
  "enforceRecorder": true
}
```

- `"recorder"` — the tag assigned to your recorder node(s). Tailscale routes recording streams to any online node carrying this tag.
- `"enforceRecorder": true` — if no recorder is reachable, deny the session rather than proceed unrecorded. Set to `false` (default) if you prefer sessions to proceed even when recorders are down ("fail open").

The recorder node itself is typically a dedicated machine or container running the `tailscale/tsrecorder` image. It writes recordings to a local path or an S3-compatible bucket. Session recording is available on Personal and Enterprise plans (verify current plan details in the Tailscale admin console).

#### Tailscale SSH Console

Beyond CLI SSH, the Tailscale admin console provides a web-based SSH terminal — the SSH Console. Navigate to the Machines page, click a device, and select SSH. Authentication still goes through the policy rules; for `"check"` rules, the console prompts reauthentication inline. This is useful for quick access from a machine where you haven't set up your SSH client config, or for sharing access with someone who doesn't have an SSH client.

---

## The workflow (copy this)

### Part A — Publish an internal service with Serve

**Prerequisites:** MagicDNS enabled, HTTPS enabled in the admin console (DNS page → HTTPS Certificates → Enable).

```bash
# 1. Start your local app (example: a Node server on port 3000)
node app.js &

# 2. Expose it over HTTPS to the tailnet, persistently in the background
tailscale serve --bg 3000

# 3. Confirm it is running
tailscale serve status
# Output shows: https://laptop.tailnet-name.ts.net -> http://localhost:3000

# 4. Test from another tailnet device
curl https://laptop.tailnet-name.ts.net/
# Should return your app's response

# 5. Stop when done
tailscale serve --bg off
```

### Part B — Decide whether to Funnel it

Before running `tailscale funnel`, answer these questions honestly:

1. Does this service need to be reached by people who are not tailnet members?
2. Am I comfortable with this URL appearing in public DNS and potentially being indexed or scanned?
3. Is the service designed to be public-facing (auth, rate limiting, no sensitive internal data)?
4. Do I understand that Funnel traffic originates from Tailscale's relay IPs, not user IPs, unless I configure the PROXY protocol?

If the answers are all yes, proceed:

```bash
# Enable Funnel (the CLI will prompt you to approve policy changes if needed)
tailscale funnel --bg 3000

# Check status
tailscale funnel status
# Output shows: https://laptop.tailnet-name.ts.net (publicly accessible)

# If you need real client IPs, add PROXY protocol support
tailscale funnel --set-path / --proxy-protocol=v1 --bg 3000
# Then configure your backend to accept PROXY protocol headers

# Tear down Funnel (stops public exposure; Serve on tailnet is unaffected)
tailscale funnel --bg off
```

### Part C — Enable and govern Tailscale SSH

**Step 1: Enable Tailscale SSH on the target host.**

```bash
# On the server you want to SSH into
sudo tailscale set --ssh
```

**Step 2: Add SSH rules to the tailnet policy file** (Admin console → Access Controls).

```jsonc
{
  "tagOwners": {
    "tag:prod": ["group:sre"],
    "tag:dev":  ["group:engineers"]
  },

  "grants": [
    // ... your network access grants
  ],

  "ssh": [
    // Engineers can SSH into dev boxes as any non-root user, no reauth required
    {
      "action": "accept",
      "src":    ["group:engineers"],
      "dst":    ["tag:dev"],
      "users":  ["autogroup:nonroot"]
    },

    // SREs can SSH into prod as ubuntu or root, but must reauth every 20 hours
    {
      "action":      "check",
      "src":         ["group:sre"],
      "dst":         ["tag:prod"],
      "users":       ["ubuntu", "root"],
      "checkPeriod": "20h",
      "recorder":    ["tag:recorder"],
      "enforceRecorder": true
    }
  ]
}
```

**Step 3: Test SSH access.**

```bash
# From an engineer's machine (no SSH key required)
ssh ubuntu@dev-server.tailnet-name.ts.net

# Tailscale resolves identity; no key prompt appears
# If action is "check", your browser opens for IdP authentication
```

**Step 4: Verify existing `sshd` is not disrupted.**

Tailscale SSH intercepts only connections on the Tailscale IP. Connections to the machine's public/LAN IP still reach `sshd`. Confirm both paths work if you need them:

```bash
# Via Tailscale IP (Tailscale SSH)
ssh ubuntu@100.x.y.z

# Via public IP (sshd, if the firewall allows)
ssh ubuntu@203.0.113.50
```

**Step 5: Remove stale `authorized_keys` entries (optional, after confirming Tailscale SSH works).**

Once you're confident in Tailscale SSH, you can start pruning old keys. Do this gradually. Do not delete the `authorized_keys` file on production hosts until you have confirmed fallback access via a known-good path (console, bastion, etc.).

---

## Produce the artifact

Fill in this policy file skeleton for a small team with two server tiers:

```jsonc
{
  // tailnet-policy.hujson — Serve + SSH skeleton

  "tagOwners": {
    "tag:webserver": ["group:devops"],    // fill: who owns webservers
    "tag:database":  ["group:devops"],    // fill: who owns database hosts
    "tag:recorder":  ["autogroup:admin"]  // session recorder nodes
  },

  // Grants (network-layer access) — see L06 for full syntax
  "grants": [
    {
      "src": ["group:developers"],
      "dst": ["tag:webserver"],
      "ip":  ["*"]
    }
    // TODO: add grant for devops → database
  ],

  // SSH rules
  "ssh": [
    {
      // Developers: SSH into webservers as non-root, no reauth
      "action": "accept",
      "src":    ["group:developers"],
      "dst":    ["tag:webserver"],
      "users":  ["autogroup:nonroot"]
    },
    {
      // Devops: SSH into any tagged host as any user, reauth every N hours
      "action":          "check",
      "src":             ["group:devops"],
      "dst":             ["tag:webserver", "tag:database"],
      "users":           ["ubuntu", "root"],
      "checkPeriod":     "12h",   // TODO: tighten for database hosts
      "recorder":        ["tag:recorder"],
      "enforceRecorder": true
    }
  ]
}
```

On the Serve side, document your running services:

```bash
# Webserver: internal dashboard (tailnet-only)
tailscale serve --bg 8080

# If you need public webhook endpoint (Funnel decision made deliberately)
tailscale funnel --bg 9000
# Note: backend must validate webhook signatures — Funnel is public

# Check both
tailscale serve status
tailscale funnel status
```

---

## Pitfalls

**Pitfall: Forgetting that Funnel URLs are publicly indexed.**
Search engines and internet scanners will find your Funnel URL. If you stand up Funnel for a quick demo and leave it running, expect crawler traffic. Always add authentication at the application layer for anything sensitive. Never rely on obscurity of the URL alone.

*Fix:* Tear down Funnel when the immediate need is over (`tailscale funnel --bg off`). Add application-layer auth (JWT, OAuth, basic auth over HTTPS) before funneling anything non-trivial.

**Pitfall: PROXY protocol mismatch.**
You enable `--proxy-protocol=v1` on the Funnel side but forget to configure your backend to parse it. Your backend sees a garbled request header and either crashes or logs an error.

*Fix:* Enable PROXY protocol support on both ends simultaneously, or not at all. Check your web server docs — nginx uses `proxy_protocol on` in the `server` block; Caddy uses `listener_wrappers { proxy_protocol {} }` in the `servers` block.

**Pitfall: Using `action: "accept"` for root SSH into production.**
An `accept` rule means anyone in `src` who is currently authenticated to the tailnet can SSH as root, no extra friction.

*Fix:* Always use `action: "check"` with a tight `checkPeriod` (or `"always"`) for root access and production hosts. If your SREs rarely SSH as root, `"always"` is not a significant UX burden and provides the strongest guarantee.

**Pitfall: `enforceRecorder: false` on compliance-sensitive hosts.**
The default (false) means sessions proceed even if the recorder is down. In a regulated environment, an unrecorded session may be a compliance violation.

*Fix:* Set `"enforceRecorder": true` for hosts requiring audit trails. This does mean that recorder downtime blocks SSH access — design your recorder nodes for high availability (multiple nodes with the same tag) accordingly.

**Pitfall: Enabling Tailscale SSH but leaving sshd open on a public IP.**
Tailscale SSH secures the Tailscale path, but if `sshd` still accepts connections on port 22 via the public internet, the old key-based attack surface remains.

*Fix:* Use a firewall rule to drop port 22 traffic from non-Tailscale sources once Tailscale SSH is working and validated. Keep one emergency break-glass path (cloud provider console, physical KVM) documented before you do this.

**Pitfall: The `dst` field in SSH rules accepting wildcard `*`.**
Unlike ACL rules, the SSH block does not accept `*` as `dst`. Using it causes a policy validation error.

*Fix:* Use `"autogroup:self"` if you want users to SSH into their own devices, or explicitly list tags. Run the policy file through the admin console's built-in linter before saving.

**Pitfall: Serve and Funnel cannot share the same port.**
If you already have `tailscale serve 3000` running and try `tailscale funnel 3000`, you will get a conflict error.

*Fix:* Stop the Serve config for that port first, then start Funnel. Alternatively, run your service on different local ports and expose each under a different Funnel path with `--set-path`.

**Pitfall: HTTPS not enabled in the admin console.**
Running `tailscale serve` before enabling HTTPS in the DNS page of the admin console causes cert provisioning to fail, and the CLI will prompt or error out.

*Fix:* Go to Admin Console → DNS → HTTPS Certificates → Enable. This is a one-time per-tailnet step. After that, all devices can provision individual certs on demand.

---

## Terms used

**Tailscale Serve** — A built-in reverse proxy that exposes a local service (port, file, or static text) to tailnet members over automatic HTTPS, using the device's MagicDNS name. Tailnet-private by construction.

**Tailscale Funnel** — An extension of Serve that makes the service reachable on the public internet, routing traffic through Tailscale's edge relay nodes. Limited to ports 443, 8443, and 10000.

**Funnel relay** — Tailscale's infrastructure nodes that accept incoming public connections and forward them as encrypted WireGuard tunnels to the target device. They are TCP passthroughs; they cannot decrypt payload content.

**PROXY protocol** — A lightweight header prepended to a TCP connection by a proxy (here, the Funnel relay) that carries the original client's IP and port. Allows backends to see real visitor IPs rather than the relay's IP.

**Tailscale SSH** — Tailscale's SSH implementation that authenticates users via tailnet identity rather than SSH key pairs. Enabled per-host with `tailscale set --ssh`; governed by the `ssh` block in the tailnet policy file.

**`action: "accept"`** — SSH rule action that permits connection immediately on the basis of the user's current tailnet identity. No additional browser/IdP challenge.

**`action: "check"`** — SSH rule action that requires the user to complete a fresh IdP authentication before the session is granted. The grant is cached for `checkPeriod` before re-prompting.

**`checkPeriod`** — Duration (1 minute to 168 hours, or `"always"`) for which a single successful check authenticates the user on a given destination. Applies only to `action: "check"` rules.

**Session recording** — Tailscale SSH feature that streams terminal output (screen content, not keystrokes) from SSH sessions to a designated recorder node in asciinema format. Controlled by the `recorder` and `enforceRecorder` fields in each SSH rule.

**`enforceRecorder`** — Boolean SSH rule field. When `true`, SSH sessions are denied if no recorder node is reachable. When `false` (default), sessions proceed unrecorded if the recorder is down.

**Recorder node** — A dedicated tailnet device (typically a container running `tailscale/tsrecorder`) that receives and stores session recording streams. Tagged with a specific tag referenced in SSH rules.

**`autogroup:nonroot`** — A built-in user group in Tailscale SSH policy meaning "any Unix user account that is not root." A safe, least-privilege default for the `users` field.

**`autogroup:self`** — In SSH rule `dst`, allows a tailnet user to SSH into devices they own. Avoids over-broad grants.

**Background mode (`--bg`)** — CLI flag for `tailscale serve` and `tailscale funnel` that runs the config persistently after the command exits, rather than only for the lifetime of the terminal session.

**DNS-01 challenge** — The ACME certificate validation method Tailscale uses to provision Let's Encrypt TLS certificates. Tailscale's control plane sets the required DNS TXT record on behalf of the device, so no inbound port 80 is needed.

---

## Going deeper

**Tailscale SSH Console** — The web-based SSH terminal in the admin console is worth exploring hands-on. It surfaces the same policy enforcement as CLI SSH but requires no client SSH config. Good for understanding how check mode manifests to users.

**Funnel examples** — The official Funnel examples page (tailscale.com/kb/1247) documents patterns like exposing a webhook receiver, sharing a dev server, and combining Funnel with Caddy for custom domains and additional TLS handling.

**PROXY protocol backends** — If you're using Caddy as your backend (a common pairing with Tailscale), the Tailscale blog's Caddy article walks through the full integration, including mutual TLS between Caddy and the Tailscale daemon for extra layering.

**Multiple recorder nodes** — For production-grade session recording, you want at least two recorder nodes tagged with the same tag so that recorder downtime doesn't block SSH access when `enforceRecorder: true`. The official KB article on deploying multiple recorder nodes covers the deployment and failover model.

**Bridge to L10** — This lesson treated each feature as something you operate. The final lesson steps back and asks: *against what threat model do these features matter?* Key expiry, Tailnet Lock, and least-privilege grants are the architectural glue that ties Serve, Funnel, and Tailscale SSH into a coherent security design. L10 is where you defend your choices rather than just implement them.
