# The Security Model: Key Expiry, Tailnet Lock, and Architecting Trust

> **Architect level**: Reason rigorously about what each trust boundary actually protects — then combine key expiry, Tailnet Lock, grants, segmentation, and audit logging into a coherent security design you can defend against a real threat model.

**Tier:** Master  ·  **Lesson handle:** Produce a one-page security architecture for a real org: tag taxonomy and grants policy, key-expiry and re-auth strategy, whether Tailnet Lock is warranted and how it's bootstrapped, plus audit/logging and ephemeral-node choices — each justified against a stated threat model.

---

## Intuition

Think of your tailnet like a building with two separate security layers that operate independently.

The **data plane** is the building's walls and locks — WireGuard encryption that never involves Tailscale's servers at all. Once two nodes have exchanged keys and established a session, they talk directly. Tailscale cannot read those packets. Compromising Tailscale's infrastructure does not break this layer. WireGuard rotates session keys automatically every two minutes, providing forward secrecy even within a long-running session.

The **control plane** is the building's front desk — the coordination server that hands out identity badges (node keys), maintains the guest list (your policy file), and broadcasts changes to everyone. This is where Tailscale, Inc. (or whoever runs your control plane) sits. A compromised or malicious control plane could in theory issue a fraudulent badge and instruct peers to trust an attacker's node. Your data would still be encrypted, but you might be encrypted-talking to the wrong person.

Most Tailscale users accept this as a reasonable trust trade-off. But for organizations with strong threat models — government, finance, infrastructure — that residual risk is unacceptable. Tailnet Lock is the feature that eliminates it: it makes the set of trusted node keys a locally-verified, cryptographically append-only log that the coordination server cannot silently modify. It shifts the trust root off the server and onto a quorum of devices you physically control.

The mental model for this lesson: **layered trust boundaries, explicitly designed for an explicit threat model**. You cannot architect security without first naming what you are afraid of.

---

## What's actually happening

### The three distinct key types

Understanding Tailscale's security requires keeping three different kinds of keys in your head simultaneously. They are not the same thing and they have very different lifecycles.

**WireGuard session keys** are the symmetric keys that actually encrypt your traffic. These are ephemeral, generated fresh per session using a Diffie-Hellman handshake, and rotated every two minutes automatically by WireGuard's handshake protocol. They are never stored anywhere, never touch the coordination server, and are never a management concern. This is the layer that gives Tailscale its "end-to-end encrypted even against the coordination server" property.

**Node keys** (sometimes called machine keys) are X25519 key pairs that identify a device to the coordination server and to other peers. The public half is registered with the control plane during enrollment and distributed to all peers in the tailnet. These are the keys that expire. By default, node keys expire after **180 days** (check the current docs — Tailscale has changed this default before and may again). When a node key expires, that node is effectively evicted from the tailnet: peers stop accepting its connections, and the human user or automation must re-authenticate to get a fresh key. For non-tagged personal devices, re-auth means the owner clicks through a browser SSO flow. For tagged server nodes, re-auth means running `tailscale up` with a fresh auth key.

**Auth keys** are the one-time (or limited-use) tokens used during device enrollment, not for ongoing authentication. They are separate from node keys and have their own expiry (configurable at creation time). Once a device has enrolled, it holds its node key and the auth key is no longer needed. Auth key expiry is therefore about enrollment window, not about operational security.

### Key expiry: the re-auth forcing function

Key expiry is a security hygiene mechanism, not a cryptographic requirement. Its purpose is to ensure that orphaned or compromised devices are periodically evicted unless someone actively re-authenticates them. A node with a stolen or leaked node key cannot stay in your tailnet indefinitely — at most 180 days, after which it gets dropped.

The operational tradeoff is real: for servers and headless devices, key expiry without automation means an outage when the 180-day timer runs out and nobody notices. Tailscale addressed this with two design choices:

**Tagged nodes have key expiry disabled by default.** When a device authenticates with an ACL tag (e.g., `tag:server`), Tailscale disables key expiry for that device automatically. The rationale: tagged devices are governed by your policy file, not by individual user identity, and they tend to be long-running infrastructure. The security tradeoff is that you now rely on your policy file's access controls and on Tailscale's control plane rather than on periodic forced re-auth. For high-security environments, you may want to explicitly re-enable expiry even for tagged nodes.

**Ephemeral nodes expire on disconnection.** Ephemeral auth keys create nodes that Tailscale automatically removes from the tailnet when the node disconnects. This is the right pattern for CI runners, containers, functions, and any short-lived workload. The node is fully trusted while alive and leaves no orphan entry when it dies. There is no key-expiry timer to manage.

### Tailnet Lock: removing trust in the coordination server

Tailnet Lock is the most architecturally significant security feature Tailscale has built. Its mechanism is worth understanding precisely.

Normally, the coordination server is authoritative: when it says "node X has public key Y, trust it," peers trust it. If Tailscale's infrastructure were compromised, or if a sufficiently privileged insider at Tailscale acted maliciously, a forged node could potentially be inserted into your tailnet.

Tailnet Lock makes this attack detectable and preventable by introducing a **Tailnet Key Authority (TKA)**. The TKA is an append-only, signed log of trusted node keys. Only a quorum of **signing nodes** — devices whose TKA signing keys you control — can add new entries to this log. The coordination server distributes updates to the log but cannot forge them: it does not possess the signing keys. Every node in the tailnet verifies new node key signatures against the local copy of the TKA before trusting a new peer.

The bootstrapping process matters:

1. You run `tailscale lock init` on an already-enrolled node. This generates a TKA signing key for that node and initializes the append-only log. All currently enrolled nodes have their existing keys signed and included.
2. You designate one or more additional signing nodes with `tailscale lock add`. Each signing node holds its own signing key; removing trust requires a quorum.
3. Once initialized, any new node that the coordination server tries to add must have its node key signed by one of the trusted signing keys. The coordination server hands out unsigned keys; signing nodes must countersign them before peers accept the new node.

```mermaid
sequenceDiagram
    participant S1 as Signing Node 1
    participant CS as Coordination Server
    participant S2 as Signing Node 2
    participant New as New Device
    S1->>CS: tailscale lock init, creates TKA
    S1->>S2: tailscale lock add, nlpub of node 2
    New->>CS: enroll with auth key
    CS->>S1: unsigned node key, awaiting countersignature
    S1-->>CS: signed node key
    CS-->>New: accepted, added to tailnet
```
*The coordination server can hand out an unsigned key, but peers only trust it once a signing node countersigns it.*

The practical implication: **you need at least one signing node online and reachable to add new devices to the tailnet** after Tailnet Lock is enabled. This is the operational cost. For most organizations, the benefit is not worth this friction. For organizations that genuinely fear supply-chain compromise of their coordination provider, or who operate under regulatory frameworks requiring it, Tailnet Lock is the right answer.

Signing keys are never transmitted to the coordination server. They live only on the signing nodes themselves. This is the property that makes the attack impossible, not just detectable.

### The grants model: policy as explicit access declarations

Lessons 6 covered grants in depth; here we treat them from a security architecture perspective.

The old ACL model specified traffic rules: "source can reach destination on port." Grants are more expressive and more aligned with least-privilege thinking: "source is granted specific named capabilities toward destination." A node is only allowed to do what it is explicitly granted — the default is deny-all.

For security architecture, grants are important for three reasons:

**They survive personnel changes.** A grant from `tag:ci-runner` to `tag:production-db` on port 5432 does not break when engineers join or leave. A grant from a specific user's device to a database becomes stale and creates both security gaps and support burden.

**They encode intent explicitly.** A grant that says `{"src": ["tag:monitoring"], "dst": ["tag:all-servers"], "ip": ["tcp:9100"]}` documents not just what is permitted but why: the monitoring system needs to scrape metrics. This is auditable and reviewable.

**They enable incremental least-privilege.** You can start broad (a single tag for all internal nodes) and refine toward strict segmentation as you understand your access patterns better. Grants let you tighten over time without rewriting the whole policy.

### Audit logging: two distinct surfaces

Tailscale provides two separate logging surfaces with different purposes:

**Configuration audit logs** record who changed what in the tailnet configuration: policy file edits, node approvals, key expiry changes, admin console actions. These logs are for governance — "who approved that server?" or "when did the ACL change that opened port 22?" Configuration audit logs are available on higher-tier plans; check current docs for plan availability.

**Network flow logs** record which node communicated with which other node, on what protocol and port, for how long, and how much data transferred. These logs capture the fact of communication, not the content (Tailscale cannot see content, as covered above). Network flow logs retain data for approximately 30 days as of current documentation; verify this against current Tailscale docs for your plan. Flow logs are available on Premium and Enterprise plans and require Tailscale v1.34 or later on the nodes generating telemetry. As of recent releases, Tailscale enriches flow log entries with actor context — user identity, device name — so you can answer "who sent this traffic" not just "what IP."

Both logs can be streamed to external SIEM systems (Datadog, Panther, Splunk, etc.) via Tailscale's log streaming feature. For any organization with a security team, streaming to a SIEM is the right approach: it gives you durable retention, alerting, and correlation with other log sources.

### Managed vs. self-hosted: where the trust sits

The coordination server is the central trust anchor for your tailnet. Two options:

**Managed Tailscale** means you trust Tailscale, Inc. They operate a globally distributed, highly available control plane with SOC 2 compliance, a security disclosure process, and a bug bounty program. Their infrastructure team handles availability, patching, and incident response. The implicit risk: Tailscale employees with sufficient access could (in theory, absent Tailnet Lock) manipulate your tailnet's node registry. For the vast majority of organizations, this is an acceptable risk — the operational benefits far outweigh it.

**Self-hosted (e.g., Headscale)** means you operate your own coordination server. Headscale is an open-source compatible implementation. You own the data, the availability, and the security posture of the control plane. The cost: you now need to patch it, back it up, secure it against intrusion, and manage its availability. A single-node Headscale instance is a single point of failure and a high-value target. For organizations with the operational maturity to run infrastructure at this level, and regulatory requirements demanding it, self-hosting is viable. For everyone else, the risk of a poorly-operated self-hosted server exceeds the risk of trusting Tailscale's managed offering.

The honest framing: self-hosting moves the control plane risk from "trust the vendor" to "trust yourself to operate infrastructure securely." Neither is inherently better; it depends on your threat model and operational capability.

---

## The workflow (copy this)

This workflow walks you through producing the security architecture artifact. Do each step in sequence; the decisions compound.

**1. Write your threat model first (15 minutes)**

Before touching any Tailscale settings, write down three things:
- Who are your adversaries? (Opportunistic attackers? Nation-state? Malicious insider? Vendor compromise?)
- What are your crown jewels? (Production databases? Customer PII? Source code? Financial systems?)
- What is the blast radius you can accept if one node is fully compromised?

This document drives every subsequent decision. Without it, you are guessing.

**2. Design your tag taxonomy**

Map every class of machine in your infrastructure to a tag. Rules:
- Tags describe function and trust level, not team ownership.
- Use a two-level hierarchy: `tag:role-environment` (e.g., `tag:api-prod`, `tag:api-staging`, `tag:ci-runner`, `tag:monitoring`, `tag:bastion`).
- Humans get user-based access, not tags. Tags are for machines.
- CI/CD gets its own tag and ephemeral auth keys; it should never share a tag with long-lived infrastructure.

**3. Write your grants policy**

Open your tailnet policy file and draft grants for each tag pair that needs to communicate. Start from deny-all and add only what is necessary. Example skeleton:

```json
{
  "tagOwners": {
    "tag:api-prod":     ["group:engineers"],
    "tag:db-prod":      ["group:engineers"],
    "tag:monitoring":   ["group:sre"],
    "tag:ci-runner":    ["group:ci-admins"],
    "tag:bastion":      ["group:sre"]
  },
  "grants": [
    // CI runners can deploy to API servers
    {
      "src": ["tag:ci-runner"],
      "dst": ["tag:api-prod"],
      "ip":  ["tcp:8080"]
    },
    // API servers can reach production database
    {
      "src": ["tag:api-prod"],
      "dst": ["tag:db-prod"],
      "ip":  ["tcp:5432"]
    },
    // Monitoring can scrape all production nodes
    {
      "src": ["tag:monitoring"],
      "dst": ["tag:api-prod", "tag:db-prod"],
      "ip":  ["tcp:9100"]
    },
    // Engineers can SSH to bastion only, not directly to prod
    {
      "src": ["group:engineers"],
      "dst": ["tag:bastion"],
      "ip":  ["tcp:22"]
    },
    // Bastion can reach production for operational access
    {
      "src": ["tag:bastion"],
      "dst": ["tag:api-prod", "tag:db-prod"],
      "ip":  ["tcp:22"]
    }
  ]
}
```

**4. Decide key expiry per device class**

| Device class | Recommended expiry setting | Rationale |
|---|---|---|
| Personal dev laptops | Default (180 days) | Forces periodic re-auth; acceptable disruption |
| Tagged servers (long-lived) | Disabled (default for tagged nodes) | Managed by policy; manual expiry creates operational risk |
| CI runners / containers | Ephemeral auth keys | Auto-removed on disconnect; no orphan keys |
| Subnet routers / exit nodes | Consider explicit re-auth schedule | High-privilege nodes; periodic human verification warranted |

**5. Evaluate Tailnet Lock**

Answer these questions honestly:
- Do you have a credible threat model that includes compromise of a cloud vendor's coordination infrastructure? (Most organizations: no.)
- Do you have regulatory requirements that mandate it?
- Do you have the operational maturity to manage signing nodes — ensuring they are available when adding devices, backed up, and never all on the same blast radius?

If all three answers are yes, proceed with Tailnet Lock. If not, document the reasoning and revisit annually.

To enable Tailnet Lock (once you have decided it is warranted):

```bash
# On your first signing node
tailscale lock init

# Capture the nlpub (TKA public key) from the output
# Add a second signing node for redundancy
tailscale lock add <nlpub-of-second-node>

# Verify status
tailscale lock status
```

Keep signing node credentials in separate physical locations. Losing all signing nodes while Tailnet Lock is enabled is a hard recovery scenario.

**6. Configure audit logging and flow logs**

In the admin console:
- Enable configuration audit logging (records who changed what).
- Enable network flow logs for production nodes (records who talked to whom).
- Configure log streaming to your SIEM or log aggregation system.

Write one alert rule immediately: notify when any policy file change occurs outside your change-management window. This is your canary for unauthorized access to the control plane.

**7. Review and version-control your policy file**

Store your policy file in a private git repository. Set up a CI check using `tailscale policy validate` (or the equivalent in your tool) before merging changes. Require a second approver for any change that broadens access (adding grants). Require no approval for changes that narrow access (removing grants). This asymmetry encodes the principle of least privilege into your engineering process, not just your config.

---

## Produce the artifact

Fill in this one-page security architecture template for your organization. It is the concrete deliverable of this lesson.

```
# Tailnet Security Architecture — [Org Name]
# Date: [YYYY-MM-DD]  Version: 1.0

## Threat Model
Adversaries we consider credible:
  - [e.g., opportunistic attackers exploiting leaked credentials]
  - [e.g., malicious insider with access to a developer's laptop]
  - NOT credible (out of scope): [e.g., nation-state, Tailscale vendor compromise]

Crown jewels:
  - [e.g., production PostgreSQL databases containing customer PII]
  - [e.g., source code repositories]

Acceptable blast radius for single-node compromise:
  - [e.g., one API server's traffic, no lateral movement to DB or other servers]

## Tag Taxonomy
  tag:api-prod        — Production API servers. Owned by group:engineers.
  tag:api-staging     — Staging API servers. Owned by group:engineers.
  tag:db-prod         — Production databases. Owned by group:dba.
  tag:monitoring      — Prometheus/metrics scrapers. Owned by group:sre.
  tag:ci-runner       — Ephemeral CI nodes. Owned by group:ci-admins.
  tag:bastion         — Jump hosts for human operational access.

## Grants Summary (reference full policy file in repo)
  ci-runner → api-prod       : tcp:8080  (deploy)
  api-prod  → db-prod        : tcp:5432  (application traffic)
  monitoring → api-prod,db-prod : tcp:9100 (metrics)
  engineers → bastion        : tcp:22   (SSH entry point)
  bastion   → api-prod,db-prod : tcp:22  (operational access only via jump)

## Key Expiry Strategy
  Personal devices  : 180-day default, users re-auth via SSO
  Tagged servers    : Expiry disabled (default); governed by policy
  CI runners        : Ephemeral auth keys, auto-removed on disconnect
  Subnet routers    : Expiry disabled; quarterly manual audit of enrolled nodes

## Tailnet Lock Decision
  Decision: [ENABLED / NOT ENABLED]
  Rationale: [e.g., "Not warranted — threat model excludes vendor compromise;
              operational cost exceeds benefit for our team size."]
  If enabled:
    Signing nodes: [hostname-1, hostname-2]  — stored in [physical locations]
    Bootstrap date: [YYYY-MM-DD]
    Recovery procedure: [link to runbook]

## Audit and Logging
  Config audit logs : Enabled. Streamed to [SIEM/destination].
  Network flow logs : Enabled for tag:*-prod nodes. Streamed to [destination].
                      Retention: ~30 days in Tailscale; [X days] in SIEM.
  Alerts configured :
    - Any policy file change outside business hours → PagerDuty
    - New device enrolled in tag:db-prod → Slack #security-alerts
    - Flow log anomaly (db-prod contacted from non-api-prod source) → alert

## Control Plane Choice
  Managed Tailscale. Rationale: [e.g., "Operational maturity insufficient to
  self-host. Tailscale SOC 2 and Tailnet Lock (if needed) address residual risk."]

## Review Schedule
  Policy file review: quarterly, or on any engineer org change
  Enrolled node audit: monthly (remove stale/orphaned nodes)
  Threat model review: annually, or after any incident
```

---

## Pitfalls

**Pitfall: Treating "disable key expiry" as a free action.**
Many operators disable key expiry on all servers to avoid re-auth disruptions and then forget about it entirely. Disabled expiry means a compromised server node stays in your tailnet indefinitely unless you notice and manually revoke it. Compensate by scheduling monthly node audits and by enabling flow log alerts for anomalous traffic patterns.

**Pitfall: One signing node for Tailnet Lock.**
Initializing Tailnet Lock with a single signing node is tempting (simpler) but dangerous. If that node is lost, stolen, or destroyed, and you have no other signing node, you cannot add any new nodes to your tailnet. Always bootstrap with at least two signing nodes on different physical machines in different physical locations.

**Pitfall: Using user-based grants for servers.**
Writing `{"src": ["alice@example.com"], "dst": ["tag:db-prod"]}` works but creates fragile policy: the rule breaks or becomes stale when Alice leaves, changes roles, or her account is renamed. Always use tags for machines-to-machine grants. Use user identity only for human-to-machine access (and prefer Tailscale SSH with access rules for that).

**Pitfall: CI runners sharing a tag with long-lived servers.**
If your CI runner and your API server both have `tag:server`, a grant that gives `tag:server` access to your database also gives every CI runner full database access. CI environments are high-blast-radius: secrets are shared across many builds, many contributors trigger them. Give CI runners their own tag with the minimum necessary access.

**Pitfall: Confusing auth key expiry with node key expiry.**
These are different timers. An auth key with a 24-hour expiry means you have 24 hours to enroll a device; after that, you cannot use that auth key to enroll more devices. It says nothing about when the already-enrolled device's node key expires. Operators sometimes set a short auth key expiry thinking they have created a short-lived node — they have not.

**Pitfall: Ignoring the data plane / control plane distinction in incident response.**
If you suspect your Tailscale admin account is compromised, the attacker cannot decrypt historical WireGuard traffic — that traffic is encrypted with per-session keys that are gone. What they can do is add new nodes to your tailnet or change your policy file. Your incident response should focus on: rotate admin credentials, review audit logs for policy changes, audit enrolled nodes for unknown devices. Do not conflate "Tailscale account compromised" with "network traffic exposed."

**Pitfall: No SIEM integration for flow logs.**
Flow logs stored only in Tailscale's 30-day retention window disappear if you need to investigate an incident that started 45 days ago. Set up log streaming to a destination with retention that matches your incident response SLA. This is a day-one configuration, not a future improvement.

**Pitfall: Policy file not in version control.**
The tailnet policy file is code. It controls who can reach what in your entire infrastructure. Not having it in git, with change history, code review, and CI validation, is the same as not having version control for your infrastructure provisioning code. Put it in a private repository, require pull request review for changes that broaden access, and run `tailscale policy validate` in CI.

---

## Terms used

**Node key** — The X25519 key pair that identifies a Tailscale-enrolled device. Registered with the coordination server during enrollment; distributed to peers for session establishment. Subject to expiry policy.

**Auth key** — A one-time or limited-use enrollment token used to authenticate a new device during initial enrollment. Distinct from the node key the device holds after enrollment.

**Key expiry** — The policy that causes node keys to expire after a configured duration (default 180 days). Forces periodic re-authentication as a security hygiene measure. Disabled by default for tagged nodes.

**Ephemeral node** — A node enrolled with an ephemeral auth key that Tailscale automatically removes from the tailnet when the node disconnects. Appropriate for short-lived workloads like CI runners and containers.

**Tailnet Key Authority (TKA)** — The append-only, cryptographically signed log that forms the basis of Tailnet Lock. Records which node keys are trusted. Locally verified by all nodes; cannot be forged by the coordination server.

**Tailnet Lock** — The feature that requires new node keys to be countersigned by trusted signing nodes before peers will accept them. Eliminates the ability of a compromised coordination server to insert fraudulent nodes.

**Signing node** — A device that holds a TKA signing key, granting it the authority to countersign new node keys when Tailnet Lock is enabled.

**WireGuard session key** — The ephemeral symmetric key used to encrypt actual data plane traffic. Generated fresh per session via Diffie-Hellman; rotated every two minutes automatically. Never stored, never transmitted to the coordination server.

**Configuration audit log** — Records who changed what in tailnet configuration (policy file edits, node approvals, admin actions). For governance and compliance.

**Network flow log** — Records which node communicated with which other node, on what protocol and port. Does not capture traffic content. For security monitoring and incident investigation.

**Log streaming** — Tailscale's feature for forwarding audit and flow logs to external SIEM or log aggregation systems in real time.

**Grant** — An explicit access declaration in the tailnet policy file: "source is permitted to reach destination with this capability." The recommended model over legacy ACLs; more expressive and still receiving new features.

**HuJSON** — Human JSON; standard JSON extended with comments and trailing commas. The format for Tailscale's policy file.

**Headscale** — An open-source, self-hosted implementation of the Tailscale coordination server. Shifts the control plane trust boundary from Tailscale, Inc. to the operator.

**Control plane** — The coordination infrastructure (Tailscale's servers, or Headscale) responsible for identity, key distribution, and policy. Distinct from the data plane.

**Data plane** — The WireGuard-encrypted peer-to-peer traffic between nodes. End-to-end encrypted; the coordination server cannot see it.

**Threat model** — An explicit statement of which adversaries you consider credible, what assets you are protecting, and what level of harm is acceptable if a control fails. The starting point for any security architecture.

---

## Going deeper

This lesson completes the Tailscale curriculum, but the security model it introduces connects outward to several adjacent domains:

**Zero trust network architecture (ZTNA)** — Tailscale's grant model is one implementation of zero trust principles. The canonical NIST SP 800-207 document formalizes the broader framework; reading it will help you evaluate Tailscale's design against the standard and identify gaps.

**WireGuard's cryptographic design** — The handshake protocol that gives Tailscale its forward secrecy is specified in the WireGuard whitepaper (Jason Donenfeld, 2017). Understanding the Noise Protocol Framework that WireGuard is built on will give you a precise account of what "key rotation every two minutes" actually means and what threat it mitigates.

**Supply-chain security and SLSA** — Tailnet Lock addresses one supply-chain scenario (coordination server compromise). The broader question of how you verify that the Tailscale client binary on your nodes has not been tampered with is addressed by supply-chain frameworks like SLSA (Supply-chain Levels for Software Artifacts). The two problems compose.

**SIEM and log correlation** — Network flow logs become powerful when correlated with application logs, authentication logs, and cloud audit trails. Building effective detection rules requires understanding both what Tailscale's logs contain and how your SIEM's detection logic works.

**Headscale operational security** — If you have decided self-hosted is the right choice, the next study area is operating the Headscale control server itself: hardening the host, TLS certificate management, database backup, and incident response for the coordination server itself becoming the attack surface.

The ten rungs of this guide have taken you from "what is a tailnet" to "how do I design one I can defend." The leap from rung ten to real-world competence is practice: stand up a test tailnet, write a policy file, enable Tailnet Lock in a lab environment, trigger a key expiry, watch the flow logs. Security architecture that you have only read about is architecture you do not yet trust. Go break things safely.

---

*Sources consulted while writing this lesson:*
- [Key expiry · Tailscale Docs](https://tailscale.com/docs/features/access-control/key-expiry)
- [Tagged Nodes No Longer Require Key Renewal](https://tailscale.com/blog/tagged-key-expiry)
- [Tailnet Lock · Tailscale Docs](https://tailscale.com/docs/features/tailnet-lock)
- [Tailnet Lock white paper · Tailscale Docs](https://tailscale.com/docs/concepts/tailnet-lock-whitepaper)
- [Tailnet Lock is generally available](https://tailscale.com/blog/tailnet-lock-ga)
- [Network flow logs · Tailscale Docs](https://tailscale.com/docs/features/logging/network-flow-logs)
- [Configuration audit logging · Tailscale Docs](https://tailscale.com/docs/features/logging/audit-logging)
- [Log streaming · Tailscale Docs](https://tailscale.com/docs/features/logging/log-streaming)
- [Grants · Tailscale Docs](https://tailscale.com/kb/1324/grants)
- [Grants vs. ACLs · Tailscale Docs](https://tailscale.com/docs/reference/grants-vs-acls)
- [Auth keys · Tailscale Docs](https://tailscale.com/docs/features/access-control/auth-keys)
- [Key Management Characteristics in the Tailscale Control Protocol](https://tailscale.com/blog/tailscale-key-management)
