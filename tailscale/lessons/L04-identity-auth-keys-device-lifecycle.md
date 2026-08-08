# Identity, Auth Keys, and Device Lifecycle
> **Who are you, and who vouches for you?**: Every node on a tailnet has a cryptographic identity that traces back either to a human via SSO or to an automated credential — and the type of credential you choose determines how the device behaves for its entire lifetime.

**Tier:** Novice  ·  **Lesson handle:** Provision a headless/server node onto the tailnet using an auth key (not interactive login), choosing the right key type (ephemeral vs reusable) for the use case, and explain when you'd use a tagged identity instead of a user identity.

---

## Intuition

Think of a nightclub with a bouncer. Regular guests walk up, show a government-issued ID (your SSO login), the bouncer checks it against the guest list (the coordination server), and hands them a wristband (a node key). The wristband is good for the night — after a while it expires and you need to come back to the door.

Now imagine the kitchen staff. They can't pause mid-shift, walk to the front of the line, show ID, and get a wristband. Instead, the venue manager pre-issued them a staff badge (an auth key). The badge is printed before the shift, handed to the employee, and they walk in through the side door without ever touching the main queue. Some badges are single-use — the manager rips them up after the first swipe. Some badges are reusable — the same badge opens the door every shift. And some badges are tied to the role ("Kitchen Staff") rather than to a named person, so if one cook leaves and another joins, the badge and its permissions travel with the role, not with the human.

Tailscale's auth key system is exactly this: a way to get a node credentialed onto the tailnet without requiring a human being to open a browser. The "role badge" model is what Tailscale calls a **tag**.

---

## What's actually happening

### The identity hierarchy

Tailscale itself does not issue or store user identities. It delegates that entirely to an external **identity provider (IdP)**. When you sign up for a tailnet, you choose one of Tailscale's supported SSO providers — Google, Microsoft/Entra ID, Okta, GitHub, OneLogin, or any custom OpenID Connect (OIDC)-compliant provider. Every human user on the tailnet authenticates through that IdP, which means:

- Your **MFA policy** is whatever your IdP enforces.
- Your **user lifecycle** (offboarding, suspensions) is handled in the IdP, not in Tailscale. Remove someone from Google Workspace and their Tailscale access lapses at next re-auth.
- **Tailscale never sees your password.** The coordination server only receives a token that proves "this user authenticated successfully against the IdP."

When a user logs into Tailscale on a device, the flow is:
1. The Tailscale client opens a browser to the coordination server.
2. The coordination server redirects to the IdP.
3. The IdP authenticates the user (password, MFA, whatever your policy says) and returns an OIDC token.
4. The coordination server verifies the token, records the user's identity, and registers the device's WireGuard public key under that user's account.
5. The device receives its tailnet IP and peer list.

The result is what Tailscale calls a **node identity**: the device's WireGuard keypair is cryptographically bound to the user's IdP identity. The node knows who it belongs to.

### Node keys and key expiry

Every node has a **node key** — the WireGuard keypair generated locally on that device. The coordination server stores the public half and distributes it to peers, so they can encrypt traffic to this node.

Node keys expire. For user-owned devices, Tailscale defaults to a **180-day expiry**. When a node key expires, the device falls off the tailnet and the user must re-authenticate (open a browser, go through SSO again) to renew it. This is intentional: it forces periodic re-validation that the human still has valid IdP credentials and hasn't been offboarded. Think of it as the wristband that expires at midnight.

You can disable key expiry on a per-device basis, but for user devices Tailscale deliberately leaves it on to keep the human re-auth loop intact.

### Where auth keys fit

Auth keys are a **pre-shared credential** that lets a device authenticate to the tailnet without a browser-based SSO flow. You generate an auth key in the admin console (or via the API), then pass it to the Tailscale client on the new device using the `--auth-key` flag. The device presents the key to the coordination server, which validates it, registers the node, and issues the node key — all without a human clicking anything.

Auth keys have their own expiry (between 1 and 90 days; if you don't specify, they default to the maximum of 90 days). This is the *key's* expiry — how long it can be used to enroll new devices. It is separate from the *node key's* expiry, which governs how long a device stays on the tailnet once enrolled.

### The three auth key types

Tailscale offers three distinct auth key configurations. They are not mutually exclusive options on a single dial — they are different tools for different situations:

**One-time (single-use) keys.** The key is consumed the moment a device uses it. After that first use, the key is automatically revoked. Use this when you're provisioning a single, specific machine and you want to ensure the credential can't be reused if it leaks. A human sends the key to a cloud instance's user-data script, the instance enrolls once, and the key is dead. If someone intercepts the key during transit but the instance already used it, the attacker gets nothing.

**Reusable keys.** The same key can enroll multiple devices, repeatedly, until it expires or you manually revoke it. Use this for automation pipelines where you spin up many identical nodes — a Kubernetes cluster spinning up worker pods, a Terraform module provisioning a fleet of servers. The risk is obvious: a leaked reusable key can enroll arbitrary devices onto your tailnet until someone notices and revokes it. Treat reusable keys like long-lived passwords — store them in a secrets manager, not in plaintext config files.

**Ephemeral keys / ephemeral nodes.** This is a flag on either a one-time or reusable key, not a separate key type. When you mark a key as ephemeral, the *enrolled device* is automatically removed from the tailnet shortly after it goes offline. The device doesn't accumulate in your machines list; it vanishes when it disconnects. This is the right model for stateless workloads: CI runners, short-lived containers, Lambda-style jobs. Each run enrolls, does its work, disconnects, and disappears. Your tailnet stays clean.

You can also mark a key as **pre-authorized**, which means devices enrolled with that key skip the device approval queue entirely and join immediately. Without pre-authorization, if your tailnet has device approval enabled, a new device waits in a pending state until an admin approves it.

### OAuth clients: the modern automation path

For ongoing automation — anything that programmatically creates auth keys rather than using a manually-generated one — Tailscale recommends **OAuth clients** over static auth keys. An OAuth client is a long-lived credential (it doesn't expire the way auth keys do) that has API access scoped to specific operations, including generating auth keys. The critical constraint: all auth keys created via an OAuth client *must* use tags. You cannot generate a user-owned auth key from an OAuth client.

This matters for infrastructure-as-code setups. Your Terraform or Helm chart holds an OAuth client ID and secret in a secrets manager, calls the Tailscale API at provisioning time to generate a fresh auth key, and passes that key to the new node. The auth key is brand-new and single-use, so its exposure window is minimal.

### Tags: identity without a human owner

Here is the conceptual leap that makes the rest of access control work.

A user-owned device has an identity like `alice@example.com on her-laptop`. Its ACL permissions derive from Alice's user identity. If Alice leaves the company, the device's permissions evaporate with her IdP account. This is correct behavior for a laptop. It is catastrophically wrong for a production database server.

**Tags** solve this. A tagged device has no user owner — it belongs to the tailnet itself, identified by its role. `tag:prod-db` is not a person; it's a logical role that can be targeted by access control policy independently of any individual's employment status.

Under the hood, when you apply a tag to a device for the first time, Tailscale does three things:
1. It removes the user-ownership association from that node.
2. It disables key expiry for that node — because there's no human to click "re-authenticate" every 180 days, and tagged servers are intended to run indefinitely without human intervention.
3. It makes the node's ACL membership derive from the tag, not from a user.

Who can apply a tag? Only users listed as **tag owners** in the policy file (`tagOwners` in the ACL JSON). This is a deliberate choke point: tags represent escalated, long-lived trust, so only designated humans can grant them.

To enroll a server with a tag from the start, you embed the tag in the auth key at creation time. The device arrives on the tailnet already tagged, already ownerless, already with key expiry disabled. You never have to manually re-tag it.

### Device approval

If your tailnet has **device approval** enabled (an optional admin setting), no device — regardless of how it authenticated — joins the active network immediately. It sits in a "pending" state until an administrator explicitly approves it from the admin console or API. Pre-authorized auth keys bypass this step.

Device approval is a defense-in-depth measure for regulated environments: even if an auth key leaks, the attacker's device still can't reach anything until a human approves it.

```mermaid
stateDiagram-v2
    [*] --> Unenrolled
    Unenrolled --> PendingApproval: auth key or SSO login<br/>(device approval on)
    Unenrolled --> Active: pre-authorized key
    PendingApproval --> Active: admin approves
    Active --> Expired: node key expiry reached
    Expired --> Active: re-authenticate
    Active --> Removed: ephemeral node disconnects
    Active --> Removed: admin revokes
    Removed --> [*]
```
*A device is in exactly one lifecycle state at a time; tagging a device removes the Expired transition entirely (key expiry disabled).*

### SCIM: user lifecycle at the IdP level

For enterprises, Tailscale supports **SCIM (System for Cross-domain Identity Management)** with select identity providers (at the time of writing, Microsoft Entra ID and Okta — check the current docs for the exact list). SCIM keeps the tailnet's user and group list synchronized with the IdP automatically:

- When you deprovision a user in Okta, SCIM propagates that removal to Tailscale.
- When you add a user to a group in Entra ID, SCIM syncs the group membership so Tailscale's policy can reference IdP groups directly.

The SCIM integration uses a dedicated **SCIM API key** that does not expire and is separate from auth keys. The key is configured once in the IdP's SCIM provisioning settings and then operates silently in the background. This is a feature generally available on Tailscale's enterprise plans — verify current plan availability in the docs before designing around it.

---

## The workflow (copy this)

The following procedure provisions a headless Linux server onto the tailnet using an auth key with a tag, which is the production-correct pattern for any machine that will run without a logged-in user.

**Prerequisites:**
- A tailnet with at least one other device (from L01).
- Admin access to the Tailscale admin console.
- A Linux server (a VM, a cloud instance, or a spare machine) where you can run commands as root. It does not need a browser.

---

**Step 1: Define the tag in your policy file.**

Before you can create a tagged auth key, the tag must exist in the ACL policy. Open the admin console, go to **Access Controls**, and add a `tagOwners` stanza. You are the owner for now:

```json
{
  "tagOwners": {
    "tag:server": ["autogroup:admin"]
  }
}
```

`autogroup:admin` is a built-in Tailscale group that includes all tailnet administrators. Save and apply the policy. The tag `tag:server` now exists.

---

**Step 2: Generate an auth key.**

In the admin console, go to **Settings → Keys** (the exact navigation label may read "Auth keys" or "Trust credentials" — check current docs). Click **Generate auth key** (or the equivalent button in the current UI).

Configure the key:
- **Reusable:** off (you're provisioning one specific server).
- **Ephemeral:** off (this is a long-running server, not a transient job).
- **Pre-authorized:** on (skip the device approval queue for this exercise).
- **Tags:** select `tag:server`.
- **Expiry:** 1 day is sufficient; you only need to use it once.

Copy the generated key. It looks like `tskey-auth-<random>`. This is a secret — treat it accordingly.

---

**Step 3: Install Tailscale on the headless server.**

SSH into your server (or open a console session). Install Tailscale using the official install script:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

This installs the Tailscale daemon but does not start it or connect it to any tailnet.

---

**Step 4: Join the tailnet with the auth key.**

```bash
sudo tailscale up --auth-key=tskey-auth-<your-key-here>
```

No browser opens. The daemon presents the key to the coordination server, which validates it, registers the device as `tag:server`, and hands back the node's tailnet IP. The process completes in seconds.

---

**Step 5: Verify.**

On the server:

```bash
tailscale status
```

You should see the server's own entry plus any other nodes already on your tailnet. Note the server's tailnet IP (a `100.x.x.x` address).

From another tailnet device:

```bash
ping <server-tailnet-ip>
```

Or, if MagicDNS is enabled on your tailnet (covered in L05):

```bash
ping <server-hostname>
```

---

**Step 6: Inspect the device in the admin console.**

Open the admin console and go to **Machines**. Find your new server. Observe:

- **Owner:** None (it's tagged, not user-owned).
- **Tags:** `tag:server`.
- **Key expiry:** Disabled.

Compare this to your laptop entry, which will show your user email as owner and a key expiry date roughly 180 days out.

---

**Variation: ephemeral node for a CI job.**

To see the ephemeral pattern, generate a second auth key with **Ephemeral: on** and **Reusable: on** (so you can use it in a loop). Run:

```bash
sudo tailscale up --auth-key=tskey-auth-<ephemeral-key>
```

Then bring Tailscale down:

```bash
sudo tailscale down
```

Wait a minute or two and refresh the Machines page in the admin console. The device should have disappeared automatically. That is the ephemeral lifecycle working correctly.

---

## Produce the artifact

Fill in the blanks below and keep this as your reference for any new server you provision:

```
Tailnet: ___________________________
Server hostname: ___________________
Server tailnet IP: _________________
Tag applied: tag:___________________

Auth key used:
  Type: [ ] one-time  [ ] reusable
  Ephemeral: [ ] yes  [ ] no
  Pre-authorized: [ ] yes  [ ] no
  Key expiry (days): ____
  Generated: _________________ (date)
  Revoked after use: [ ] yes  [ ] no

Key expiry on enrolled device: [ ] enabled  [ ] disabled
Why: ___________________________________________________

Verification:
  tailscale status output on server: [ ] shows self  [ ] shows peers
  ping from another device: [ ] success
  Admin console owner field: _____________________________
  Admin console key expiry field: ________________________
```

Filling this out forces you to consciously choose each key property rather than accepting defaults, which is the habit that prevents security mistakes at scale.

---

## Pitfalls

**Pitfall 1: Using a reusable key when you only need one-time.**

The mistake: You copy a reusable key from an old runbook and paste it into your cloud instance's startup script. The key leaks via a logged environment variable. An attacker uses it to enroll their own device onto your tailnet.

The fix: Default to one-time keys for every specific machine. Only reach for reusable keys when you genuinely need to enroll many identical nodes from a single key. And when you do, store the key in a secrets manager (AWS Secrets Manager, HashiCorp Vault, etc.), not in version-controlled config.

---

**Pitfall 2: Forgetting to define the tag in tagOwners before creating the auth key.**

The mistake: You try to create an auth key with `tag:server` but Tailscale rejects it or the tag doesn't appear in the dropdown. You add the tag after the fact, but the key was created without it.

The fix: Always edit the ACL policy first to add the tag and its owners, save it, and only then generate the auth key. The tag must exist in the policy before it can be attached to a key.

---

**Pitfall 3: Expecting key expiry to protect you if a tagged node is compromised.**

The mistake: You assume tagged servers with key expiry disabled will re-authenticate periodically and refresh their credentials, giving you natural rotation.

The fix: Tagged nodes do not re-authenticate automatically. If a tagged node is compromised, you must manually expire or remove it from the admin console. This is why combining tagged nodes with ACL least-privilege (covered in L06) is important: a compromised `tag:server` node should only be able to reach services it needs, limiting blast radius.

---

**Pitfall 4: Confusing auth key expiry with node key expiry.**

The mistake: You see your auth key expire after 90 days and panic that your server has lost access to the tailnet.

The fix: The auth key's expiry only controls how long you can use the key to *enroll new devices*. Once a device is enrolled, the auth key is irrelevant — the device's own node key governs its continued access. For tagged devices, that node key never expires (unless you manually enable expiry). The server stays connected indefinitely after enrollment regardless of what happens to the auth key.

---

**Pitfall 5: Storing the auth key in plaintext in a Dockerfile or source repo.**

The mistake: `ENV TAILSCALE_AUTH_KEY=tskey-auth-abc123` in a public Dockerfile. The key is now in your git history, your Docker image layers, and any CI artifact that includes the image.

The fix: Pass the auth key as a runtime secret, not a build-time value. In Docker Compose, use `secrets:`. In Kubernetes, use a Secret object and mount it as an environment variable at pod start. In GitHub Actions, use a repository secret and access it via `${{ secrets.TS_AUTHKEY }}`. Never let the key touch a build artifact.

---

**Pitfall 6: Not enabling device approval and then forgetting about it.**

The mistake: You turn on device approval for security, generate a pre-authorized key for your automation, but later generate a plain (non-pre-authorized) key for a quick test. The test device sits in the pending queue for a week and you wonder why it can't reach anything.

The fix: When device approval is enabled, be explicit about pre-authorization on every key you generate. The admin console shows the pending device queue — check it if a new device isn't showing up in `tailscale status` on other nodes.

---

## Terms used

**Identity provider (IdP):** An external service (Google, Okta, Entra ID, GitHub, or a custom OIDC provider) that authenticates users and issues OIDC tokens. Tailscale delegates all user authentication to the IdP.

**OIDC (OpenID Connect):** An identity layer built on OAuth 2.0. Tailscale uses it to receive a signed, verifiable token from the IdP confirming a user's identity.

**Node identity:** The binding of a device's WireGuard public key to either a user identity (for human-owned devices) or a tag (for server devices) in the coordination server's records.

**Node key:** The WireGuard keypair generated on a device. The public half is registered with the coordination server and distributed to peers. The private half never leaves the device.

**Key expiry (node key expiry):** The automatic invalidation of a device's node key after a set period. Defaults to 180 days for user-owned devices; disabled by default for tagged devices. When expired, the device must re-authenticate to rejoin the tailnet.

**Auth key:** A pre-shared secret, generated in the admin console or via the API, used to enroll a device onto the tailnet without interactive browser-based SSO.

**Auth key expiry:** How long an auth key can be used to enroll new devices. Range: 1–90 days (check current docs). Distinct from node key expiry.

**One-time auth key:** An auth key that is automatically revoked after a single device uses it.

**Reusable auth key:** An auth key that can enroll multiple devices until it expires or is manually revoked.

**Ephemeral node:** A device enrolled with an ephemeral flag that is automatically removed from the tailnet shortly after it goes offline.

**Pre-authorized key:** An auth key whose enrolled devices bypass the device approval queue and join the tailnet immediately.

**Tag:** A named role label applied to a device (e.g., `tag:server`, `tag:ci-runner`). A tagged device has no user owner; its access policies are determined by the tag, and its node key expiry is disabled by default.

**tagOwners:** A stanza in the Tailscale ACL policy file that specifies which users or groups are authorized to apply a given tag to a device.

**OAuth client:** A long-lived API credential used to programmatically access the Tailscale API, including generating auth keys. All auth keys generated via OAuth clients must use tags.

**Device approval:** An optional tailnet setting that holds newly enrolling devices in a pending state until an administrator explicitly approves them.

**SCIM (System for Cross-domain Identity Management):** A protocol that synchronizes user and group data from an IdP (Okta, Entra ID) into Tailscale automatically. Check current Tailscale docs for the exact list of supported providers and plan requirements.

---

## Going deeper

You now understand the full device lifecycle: how a node gets an identity, what kind of credential it uses to enroll, and why the user/tag distinction matters for long-term access management.

The natural next question is: once nodes are on the tailnet, how do they find each other by name rather than raw IP? That is **MagicDNS**, covered in L05. MagicDNS takes the device identities you've been setting up — including the hostnames of your tagged servers — and makes them addressable by name across the tailnet, with optional split-DNS so the tailnet can resolve your internal domains too.

Before you move on, make sure you can answer these without looking:

1. Why does Tailscale disable key expiry on tagged devices by default?
2. What is the difference between an auth key expiring and a node key expiring?
3. Why should an OAuth client be preferred over a manually-generated reusable auth key for CI automation?
4. What prevents an arbitrary user from applying `tag:prod-db` to their laptop?
