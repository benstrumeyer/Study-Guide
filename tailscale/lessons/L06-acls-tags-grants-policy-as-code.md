# Policy as Code: ACLs, Tags, and Grants

> **Access control you can diff**: The tailnet policy file is a single HuJSON document that encodes every access decision your network makes — version it, review it, test it.

**Tier:** Intermediate  ·  **Lesson handle:** Write a policy file that defines `tag:web` and `tag:db`, allows the web tier to reach the db tier on a single port and nothing else, expresses it using grants, and includes an ACL test that proves a disallowed path is denied.

---

## Intuition

Imagine your tailnet is a building. Every device is a person with a badge. Without any access rules, Tailscale's default posture is **deny everything** — every door is locked, nobody can go anywhere, no matter how trusted their badge looks. To open a door, you write a policy rule that says "badge type A can pass through door X."

The old way (legacy ACLs) described each door in terms of IP addresses and port numbers: "the machine at 100.64.0.5 can reach the machine at 100.64.0.12 on port 5432." That works for a handful of machines, but it doesn't scale: IP addresses change, machines come and go, and you end up with a wall of number soup nobody can audit.

The modern way — **tags and grants** — describes access in terms of *roles*, not addresses. You stamp a machine with a tag (`tag:web`, `tag:db`) the way you'd write a job title on a badge. Then you write a rule that says "machines with the `web` role can reach machines with the `db` role on port 5432." The specific IPs are irrelevant; the tag is the identity.

The entire policy lives in one file. You can put it in Git, require a pull-request review before it changes, run automated tests that assert specific paths are allowed or denied, and have GitHub Actions push validated changes to your tailnet automatically. That's what "policy as code" means: your network's access rules get the same review discipline as your application code.

---

## What's actually happening

### The tailnet policy file and HuJSON

The tailnet policy file is the single source of truth for all access control in your tailnet. It's stored on Tailscale's coordination server and distributed to every node so that access decisions are enforced locally, without any round-trip to a central gateway. When you update the file, the coordination plane pushes the new policy to all peers; devices re-evaluate it the next time a connection is attempted.

The file uses **HuJSON** (Human JSON) — a strict superset of JSON that allows:

- Single-line comments (`// like this`)
- Block comments (`/* like this */`)
- Trailing commas on the last item in an array or object

This matters in practice because policy files get long, and comments explaining *why* a rule exists are just as important as the rule itself. HuJSON preserves those comments in the visual editor and in diffs.

### Deny by default

Tailscale access control is **allowlist-only**. If no grant (or legacy ACL) covers a source/destination/port combination, that traffic is blocked. There is no explicit "deny" rule in the policy syntax — every listed rule is an allow. Anything not listed is implicitly denied. This means a fresh tailnet with no rules is fully dark: devices can reach the coordination plane to stay enrolled, but no peer-to-peer traffic flows.

### Tags and tagOwners

A **tag** is a string starting with `tag:` that you assign to a device. Tags replace the user identity on a device — a machine tagged `tag:db` no longer has a "personal" owner; it's a role account. This has an important security consequence: tagged devices cannot be used to exfiltrate data by logging in as a user, because tagged devices have no associated user session.

Before you can apply a tag to a device, you must declare the tag and its **tagOwners** in the policy file. `tagOwners` is an object mapping each `tag:name` to an array of users, groups, or autogroups that are allowed to apply that tag. An empty array `[]` means only `autogroup:admin` (tailnet administrators) can assign it — a common pattern for security-sensitive roles.

```
"tagOwners": {
  "tag:web": ["autogroup:admin"],
  "tag:db":  ["autogroup:admin"],
}
```

If a tag is used in a grant but not declared in `tagOwners`, the policy file will fail validation.

### Groups and autogroups

**Groups** are named collections of users you define manually:

```
"groups": {
  "group:engineers": ["alice@example.com", "bob@example.com"],
}
```

**Autogroups** are built-in collections maintained automatically by Tailscale:

| Autogroup | Membership |
|---|---|
| `autogroup:member` | Every authenticated user in the tailnet |
| `autogroup:admin` | Users with the Admin role in the tailnet |
| `autogroup:tagged` | All devices that have any tag applied |
| `autogroup:internet` | The public internet (used in exit-node rules) |

You reference these anywhere you'd reference a user or group — in `tagOwners`, in grant `src` fields, everywhere.

### Legacy ACLs vs. Grants: the fork in the road

Tailscale has two syntaxes for expressing access rules, and this is frequently confusing. Here's the definitive summary:

**Legacy ACLs** (`acls` key) are the original syntax. Each rule is an object with `action: "accept"`, a `src` array, a `dst` array of `"host:port"` strings, and an optional `proto` field.

```jsonc
// Legacy ACL — still works, but frozen
"acls": [
  {
    "action": "accept",
    "src":    ["tag:web"],
    "dst":    ["tag:db:5432"],
  }
]
```

**Grants** (`grants` key) are the modern, recommended syntax. The `action` field is gone (all grants are allows). The destination and port are separated: `dst` is an array of hosts/tags, and `ip` is an array of port/protocol specifiers. Grants also support an `app` field for application-layer capabilities (used with Tailscale's application connectors and SSH control), a `via` field for route filtering, and a `srcPosture` field for device posture checks — features that ACLs will never get.

```jsonc
// Modern Grant — use this for all new policies
"grants": [
  {
    "src": ["tag:web"],
    "dst": ["tag:db"],
    "ip":  ["tcp:5432"],
  }
]
```

**Tailscale's official position (as of 2025–2026):** Grants are generally available and are the recommended approach for all new tailnets and all new rules in existing tailnets. ACLs are not being removed and will continue to work indefinitely, but they are frozen — no new features will be added. Grants and ACLs can coexist in the same file during migration.

The lesson artifact uses grants exclusively.

### The `ip` field specifier syntax

Inside a grant's `ip` array, you specify network-layer capabilities:

| Specifier | Meaning |
|---|---|
| `"*"` | All protocols, all ports |
| `"tcp:5432"` | TCP port 5432 only |
| `"udp:53"` | UDP port 53 only |
| `"tcp:8080-8090"` | TCP ports 8080 through 8090 |
| `"tcp:443,udp:443"` | Two entries, or combine in one grant |

### Policy tests

The `tests` section of the policy file lets you write assertions that run every time the file is validated — in the admin console, in a GitOps CI pipeline, or with `tailscale policy test`. If any assertion fails, Tailscale rejects the updated policy file entirely. This is the enforcement mechanism that turns "policy as code" from a slogan into a guarantee.

Each test has:

- `src`: the identity doing the connecting (a user email, tag, or group)
- `accept`: destination:port pairs that **must** be reachable from `src`
- `deny`: destination:port pairs that **must not** be reachable from `src`

```jsonc
"tests": [
  {
    "src":    "tag:web",
    "accept": ["tag:db:5432"],
    "deny":   ["tag:db:22"],
  }
]
```

Tests run against the policy logic, not against live traffic. They're static analysis, not integration tests. That's intentional — they run in milliseconds and can block a bad policy from ever going live.

---

## The workflow (copy this)

This procedure takes you from a blank tailnet policy to a working, tested, two-tier access model. Steps 1–4 happen in the Tailscale admin console (or your GitOps repo). Steps 5–6 happen on the devices themselves.

**1. Open the policy file.**
   In the Tailscale admin console, navigate to **Access Controls**. You'll see the current policy file in HuJSON. If your tailnet is brand new, it contains the permissive default (`"*"` allows everything). You're going to replace that.

**2. Declare your tags in `tagOwners`.**
   Add the `tagOwners` block. Make `autogroup:admin` the owner of both tags so only admins can stamp machines with these roles.

**3. Write grants for the allowed paths.**
   Add the `grants` array. Write one grant for the web-to-db path (TCP 5432 only). Do not write a grant for db-to-web, web-to-web, or db-to-db unless you actually need those paths.

**4. Add tests that assert both the allowed path and the denied path.**
   Write at least one `deny` test. The denied-path test is the one that protects you from future accidents — someone adds a wildcard grant thinking it's harmless, and the test immediately tells them it breaks the intended isolation.

**5. Save and validate.**
   The admin console runs the tests before accepting the file. If they pass, the new policy is pushed to all enrolled devices within seconds.

**6. Tag your devices.**
   In the admin console, open each device's detail page → **Edit tags**, and apply `tag:web` or `tag:db`. Once tagged, those devices lose their personal-user identity and operate under tag-based policy only.

**7. Verify connectivity from a tagged device.**
   From a `tag:web` machine: `curl http://<db-tailscale-ip>:5432` should connect (or at least reach the port). `curl http://<db-tailscale-ip>:22` should be refused. If MagicDNS is enabled (L05), you can use hostnames instead of IPs.

**Optional step 8: Move the file to Git.**
   Create a private GitHub repository. Push your policy file as `policy.hujson`. Add the Tailscale GitHub Actions workflow (`tailscale/gitops-acls`). From now on, every PR that changes the policy runs the test suite automatically, and merges to main apply the policy to your tailnet.

---

## Produce the artifact

Below is a complete, annotated policy file implementing the `tag:web` / `tag:db` two-tier access model. Every section is explained inline. Copy this into your admin console's policy editor, then adapt it to your tailnet.

```jsonc
{
  // ─── Groups ───────────────────────────────────────────────────────────────
  // Define named sets of humans for reuse in grants and tagOwners.
  // autogroup:member (all tailnet users) and autogroup:admin (admins) are
  // built-in and don't need to be declared here.
  "groups": {
    "group:ops": [
      "alice@example.com",   // DB admin — needs direct access to tag:db
    ],
  },

  // ─── Tag Owners ───────────────────────────────────────────────────────────
  // Every tag used in the tailnet must be declared here.
  // tagOwners lists who is allowed to *assign* that tag to a device.
  // An empty array [] means only autogroup:admin can assign it.
  "tagOwners": {
    "tag:web": ["autogroup:admin"],  // Web/API servers
    "tag:db":  ["autogroup:admin"],  // Database servers — more sensitive
  },

  // ─── Grants ───────────────────────────────────────────────────────────────
  // Grants are the recommended forward-looking syntax (ACLs are frozen).
  // Each grant: src can reach dst on the specified ip (port/protocol).
  // No grant = deny. Tailscale is allowlist-only.
  "grants": [
    // 1. Web tier → DB tier: PostgreSQL only.
    //    tag:web machines can open TCP connections to port 5432 on tag:db.
    //    Nothing else: no SSH, no HTTP, no ICMP.
    {
      "src": ["tag:web"],
      "dst": ["tag:db"],
      "ip":  ["tcp:5432"],
    },

    // 2. Ops team → DB tier: SSH for maintenance.
    //    Human admins in group:ops can SSH into DB servers for break-glass ops.
    //    They cannot reach port 5432 (application code paths should go via tag:web).
    {
      "src": ["group:ops"],
      "dst": ["tag:db"],
      "ip":  ["tcp:22"],
    },

    // 3. Ops team → Web tier: SSH for deployments.
    {
      "src": ["group:ops"],
      "dst": ["tag:web"],
      "ip":  ["tcp:22"],
    },

    // 4. Admins get full access to everything (break-glass).
    //    Scope this down in a mature deployment.
    {
      "src": ["autogroup:admin"],
      "dst": ["*"],
      "ip":  ["*"],
    },

    // NOTE: There is deliberately NO grant for:
    //   tag:db → tag:web  (databases don't initiate connections to app servers)
    //   tag:web → tag:web  (lateral movement between web nodes is not needed)
    //   autogroup:member → tag:db  (regular users have no direct DB access)
  ],

  // ─── Tests ────────────────────────────────────────────────────────────────
  // Tests are assertions that run on every policy save/push.
  // If any test fails, the policy file is REJECTED.
  // Write tests for BOTH the happy path AND the denied path.
  "tests": [
    // Happy path: web tier can reach Postgres on db tier.
    {
      "src":    "tag:web",
      "accept": ["tag:db:5432"],
    },

    // Denied paths: web tier must NOT be able to SSH into db tier,
    // or reach any other port. This test will catch a future wildcard
    // grant that accidentally opens the floodgates.
    {
      "src":  "tag:web",
      "deny": [
        "tag:db:22",    // SSH — web app servers should never shell into DBs
        "tag:db:80",    // HTTP — nonsensical but proves the deny is broad
        "tag:db:443",   // HTTPS — same
      ],
    },

    // Denied path: regular tailnet members have no access to the DB tier.
    {
      "src":  "autogroup:member",
      "deny": [
        "tag:db:5432",  // No direct DB access for humans
        "tag:db:22",    // No SSH either
      ],
    },

    // Happy path: ops team can SSH into DB servers.
    {
      "src":    "alice@example.com",
      "accept": ["tag:db:22"],
    },

    // Denied path: ops team cannot directly hit the Postgres port.
    // They manage the DB via SSH tunnels, not direct connections.
    {
      "src":  "alice@example.com",
      "deny": ["tag:db:5432"],
    },
  ],
}
```

### What you should see when you save this

- The admin console runs all five test blocks in sequence.
- If every `accept` is reachable and every `deny` is blocked by the current policy, the file is accepted and pushed.
- If any test fails — for example, if you accidentally left a wildcard ACL from the default policy — you'll see an error like:
  ```
  test[1] src=tag:web deny=tag:db:22 — FAILED: connection would be accepted
  ```
  Fix the conflict (remove the wildcard) and save again.

---

## Pitfalls

**Pitfall 1: Forgetting to declare a tag in `tagOwners`**

If you reference `tag:db` in a grant but don't declare `tag:db` in `tagOwners`, the policy file will fail validation with an error like `unknown tag "tag:db"`. Tags must be declared before they can be used anywhere in the file.

*Fix:* Always add the tag to `tagOwners` before referencing it in `grants` or `tests`.

---

**Pitfall 2: Leaving the default wildcard grant in place**

New tailnets often ship with a permissive default:
```jsonc
"grants": [{ "src": ["*"], "dst": ["*"], "ip": ["*"] }]
```
If you add new grants without removing this one, your "least-privilege" policy is meaningless — the wildcard overrides everything. Your `deny` tests will fail immediately, which is exactly what they're there for.

*Fix:* Remove the wildcard grant entirely when you switch to an explicit policy. If you need a migration period, remove it as the last step and confirm all happy-path tests still pass.

---

**Pitfall 3: Writing tests only for the allowed path**

It's tempting to write only `accept` tests — "the thing that should work, works." But the value of tests is catching accidental over-grants. If you have no `deny` tests, a future wildcard grant will slip through undetected.

*Fix:* For every sensitive resource (databases, internal admin UIs, secret stores), write at least one explicit `deny` test for a source that should not have access.

---

**Pitfall 4: Mixing `acls` and `grants` incorrectly**

ACLs and grants can coexist in the same file, but they are evaluated independently. A connection is allowed if *either* a matching ACL or a matching grant permits it. This means an old wildcard ACL can silently permit traffic that your grants are meant to restrict.

*Fix:* When migrating from ACLs to grants, remove each ACL rule as you add the equivalent grant. Don't leave both in place for the same resource. Use `deny` tests to prove the ACL rules are truly gone.

---

**Pitfall 5: Tagging devices but forgetting they lose user identity**

When you apply `tag:web` to a device, it is no longer "owned" by a user. It loses access to any grants that reference that user's email address. If a developer was using their personal laptop as a test `tag:web` node, they'll find their personal access to other resources is gone.

*Fix:* Only tag dedicated machines — servers, CI runners, always-on devices. Never tag personal laptops unless you intend them to operate purely as service nodes. Use a separate untagged device for personal access.

---

**Pitfall 6: Using `dst` with a port in grants (ACL-style habit)**

In legacy ACLs, the destination includes the port: `"tag:db:5432"`. In grants, the destination and port are separated: `dst` takes just `"tag:db"`, and the port goes in `ip`. Mixing these up produces a validation error.

*Fix:* In `grants`, `dst` is always just the host or tag. Port specs go in `ip`.

```jsonc
// WRONG (ACL-style, inside a grant block)
{ "src": ["tag:web"], "dst": ["tag:db:5432"], "ip": ["*"] }

// RIGHT
{ "src": ["tag:web"], "dst": ["tag:db"], "ip": ["tcp:5432"] }
```

---

**Pitfall 7: Testing with user email in `src` when the device is tagged**

If you write a test with `"src": "alice@example.com"` and Alice's device is tagged `tag:web`, the test runs from Alice's user identity — but tagged devices don't have a user identity. The test may not reflect real behavior.

*Fix:* When testing tagged-device paths, use the tag as the `src` (e.g., `"src": "tag:web"`). Use email addresses in `src` only when testing paths for human users on untagged personal devices.

---

## Terms used

**HuJSON**
Human JSON. A superset of JSON that permits trailing commas and `//` or `/* */` comments. Used for all Tailscale tailnet policy files because human-readable comments are essential for auditable access control.

**Tailnet policy file**
The single HuJSON document that defines all access control rules, tag declarations, groups, and test assertions for a tailnet. Stored on the coordination server and distributed to all peers.

**Deny by default**
Tailscale's baseline posture: if no grant or ACL explicitly permits a connection, it is silently dropped. There is no "block" or "deny" action to write — absence of an allow rule is the deny.

**Tag**
A string beginning with `tag:` applied to a device to give it a role identity instead of (or in addition to) a personal user identity. Tags are the primary mechanism for grouping server-class machines in access policies.

**tagOwners**
The `tagOwners` object in the policy file maps each tag name to the list of users, groups, or autogroups that are authorized to apply that tag to a device. A tag must be declared in `tagOwners` before it can be used anywhere else in the policy.

**Group**
A named list of user identities defined in the `groups` section of the policy file. Useful for giving a set of humans a shared name that appears in grants and tagOwners.

**Autogroup**
A built-in, automatically maintained group. Common autogroups: `autogroup:member` (all tailnet users), `autogroup:admin` (admins), `autogroup:tagged` (all tagged devices), `autogroup:internet` (the public internet).

**ACL (legacy)**
The original Tailscale access rule syntax, using the `acls` key. Each rule has `action: "accept"`, `src`, and `dst` (with port embedded in the destination string). Still supported indefinitely but frozen — no new features.

**Grant**
The modern, recommended Tailscale access rule syntax, using the `grants` key. Separates destination from port (`dst` vs. `ip`), supports application-layer capabilities (`app`), route filtering (`via`), and posture checks (`srcPosture`). Receives ongoing feature development.

**`ip` field (in grants)**
The network-layer capability specifier inside a grant. An array of port/protocol strings such as `"tcp:5432"`, `"udp:53"`, or `"*"` (all). Replaces the embedded port notation in ACL `dst` strings.

**Policy tests**
Assertions in the `tests` section of the policy file. Each test specifies a `src` identity and lists `accept` (must-reach) and `deny` (must-not-reach) destination:port pairs. Tests are run on every save or CI push; a failing test causes the entire policy update to be rejected.

**GitOps for Tailscale**
A workflow where the policy file is stored in a version-controlled Git repository. A CI pipeline (GitHub Actions, GitLab CI, Bitbucket) runs `tailscale policy test` on every pull request and applies the policy on merge. Provides audit history, peer review, and automated validation.

---

## Going deeper

### What to study next

**Understand how your grants affect real traffic paths — especially across subnet routers and exit nodes.** Lesson L07 covers subnet routers and exit nodes. Once you have strict tag-based grants in place, you'll want to understand how traffic flows when a device is not running Tailscale natively (bridged via a subnet router) or when you've deployed an exit node. The `via` field in grants — which lets you restrict *how* traffic reaches a destination, not just *what* it can reach — connects directly to those concepts.

**Put the policy file in Git.** Even before you have a CI pipeline, committing the file to a private repository gives you free audit history. Add a `// Last modified: <date> <reason>` comment at the top of the file on every change — it costs nothing and makes incident response dramatically faster.

**Use the visual editor for exploration, the text editor for production.** Tailscale's visual editor (introduced in 2024–2025) is excellent for understanding the current policy interactively, but it generates ACL-syntax output in some views. For any policy you intend to maintain, write it by hand in grants syntax and validate with the test suite. The visual editor is a great tool for spot-checking, not for authoring.

**Write more deny tests than accept tests.** As your policy grows, the risk is accidental over-grant, not under-grant. A new engineer adds `"src": ["*"]` thinking it's scoped — your deny tests catch it immediately. Maintain the invariant that every sensitive resource has at least one deny test covering a source that should never reach it.

### Bridge to L07

L07 takes the access model you've built here and extends it spatially: what happens when some machines on your network *cannot* run Tailscale at all? Subnet routers let you advertise a physical LAN's CIDR into the tailnet, so your tagged `tag:web` nodes can reach legacy infrastructure — a bare-metal database, a managed switch, an old NAS — without installing any client. The grants you've written today continue to govern who can reach what; the subnet router just extends the reachable address space. You'll also deploy an exit node and understand how the `autogroup:internet` destination fits into the grants model for full-tunnel egress.

---

*Sources used for factual grounding: [Tailscale grants vs ACLs reference](https://tailscale.com/docs/reference/grants-vs-acls) · [Grants syntax reference](https://tailscale.com/docs/reference/syntax/grants) · [Tailnet policy file syntax](https://tailscale.com/docs/reference/syntax/policy-file) · [Grants generally available](https://tailscale.com/blog/grants-ga) · [GitOps for Tailscale](https://tailscale.com/kb/1204/gitops-acls) · [Group devices with tags](https://tailscale.com/docs/features/tags) · [Grant examples](https://tailscale.com/docs/reference/examples/grants)*
