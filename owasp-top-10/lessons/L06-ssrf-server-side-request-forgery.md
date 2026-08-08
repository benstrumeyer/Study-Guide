# Rung 6 — SSRF: Server-Side Request Forgery: Allow-List the Resolved IP

> **The server is the attacker's most trusted employee**: once you coerce it into fetching a URL you chose, it walks through every door its network badge opens — internal APIs, cloud credentials, admin panels, databases — while the firewall watches the perimeter and sees nothing unusual.

**Tier:** Intermediate  ·  **Lesson handle:** One URL-fetching feature hardened end to end: the destination allow-list, the resolve-then-validate-IP step, the redirect-handling decision, the response-handling rule, three evasions the control defeats, and one residual risk plus the network-layer control that closes it.

---

## Intuition

Picture a large office building with a tight visitor-screening desk at the front entrance. Vendors, delivery drivers, and guests all stop there, show ID, and get a temporary badge that restricts where they can roam. The building's own couriers, however, are fully badged employees. They can ride the freight elevator, unlock server rooms, access the finance floor — they're trusted because they work there.

Now imagine that one of those trusted couriers takes instructions from whoever hands them a slip of paper in the lobby. A visitor who failed the screening desk writes "please deliver this envelope to the CFO's office, third floor, back corner" on a scrap of paper, hands it over with a smile, and the courier — perfectly legitimately, using their own badge — walks through every access control the building has and delivers it.

That is SSRF. Your server is the fully-badged courier. It has network access to internal services, to the cloud provider's metadata endpoint, to databases and admin consoles that are "safe" precisely because nothing from the outside world can reach them directly. When you let a user supply a URL that your server then fetches, the user is handing the courier a destination slip. The perimeter firewall checked the user at the lobby door and decided they shouldn't be allowed in — but it never occurred to the firewall to check the courier's delivery list, because the courier is trusted.

The attack surface is everywhere your application accepts a URL or hostname and then uses it to make an outbound request: webhook configuration forms, "import from URL" features, avatar-from-URL uploaders, link-preview generators, PDF/screenshot renderers, health-check ping endpoints. Each one is a lobby where a visitor can hand a slip to your courier.

The fix is not to check the slip harder — to look up whether the destination sounds allowed. It is to constrain where the courier is allowed to go, structurally, regardless of what the slip says.

---

## What's Actually Happening

### SSRF Candidates in Real Applications

SSRF shows up wherever your application takes something a user gave you and uses it as the destination of an outbound HTTP (or other) request. Common places:

**Webhooks.** A user configures "notify this URL when an event fires." Your server calls it. The user can point it at `http://169.254.169.254/latest/meta-data/` on AWS and your server will dutifully fetch the instance metadata, returning it to them in the response or in a side channel.

**Image and avatar proxies.** "Enter a URL for your avatar" or "fetch a remote image for your post" features. The application fetches the URL, possibly resizes it, stores or returns it. The user supplies an internal address instead of an image URL.

**Import-from-URL.** "Paste a link to your CSV/spreadsheet/document and we'll import it." Useful, and a direct SSRF vector.

**Link-preview unfurlers.** Building a Slack-like link-preview that fetches the URL to read `<title>` and `<meta>` tags. Your server makes the request.

**PDF and screenshot renderers.** Headless browser services that visit a URL to render it. These are particularly dangerous because the headless browser may also execute JavaScript, can follow redirects, and reaches URLs your server can reach.

**Health-check ping forms.** "Enter a hostname to test connectivity." Immediately obvious as an SSRF vector, yet they appear in real admin panels.

### The Prize: Network Position

What makes SSRF high-impact is not what the attacker can reach from their desk — it is what your server can reach from its desk. That includes:

**Cloud metadata endpoints.** Major cloud providers expose an internal HTTP endpoint (reachable only from within the instance or pod) that returns configuration data, including, in many configurations, temporary credentials with IAM permissions. Fetching these credentials can give an attacker the keys to your entire cloud account. This is the crown jewel of most cloud SSRF exploits. The exact paths and format differ by provider and change over time — always verify against your cloud provider's current documentation, but the category is consistent and well-documented.

**Internal admin panels.** Elasticsearch, Redis, internal management consoles, internal dashboards. These are often bound to `localhost` or to a private network range precisely because they have no authentication — they're "safe" because they're unreachable from outside. Your server is inside.

**Loopback services.** Applications running on `127.0.0.1` on non-standard ports. Internal microservices behind an API gateway. Internal monitoring agents.

**Internal databases.** Some database protocols will accept unauthenticated connections from trusted network ranges. Your server may be in that range.

**Other instances in the same private network.** In a multi-tenant cloud deployment, your server may be able to reach other customers' instances through internal routing.

### Why Blocklisting Fails

The intuitive response to SSRF is: block the dangerous addresses. Refuse any URL that contains `169.254.169.254`, or `127.0.0.1`, or `10.0.0.0/8`. This feels protective. It is not, for several structural reasons.

**DNS rebinding.** This is the most important evasion to understand. When you validate a URL, you typically resolve the hostname to check it. But between your validation step and your actual fetch, DNS can return a different answer. An attacker registers a hostname they control, sets its TTL to near-zero, and configures their DNS server to return a benign public IP on the first query and an internal address on the second. Your blocklist check sees the benign IP. Your HTTP client re-resolves the hostname at connection time and gets the internal one. This is a TOCTOU (time-of-check to time-of-use) race at the DNS layer, and it defeats any approach that validates the hostname string rather than the resolved IP — and then connects by re-resolving.

```mermaid
sequenceDiagram
    participant Server
    participant DNS as Attacker's DNS
    Server->>DNS: resolve evil.com (validation check)
    DNS-->>Server: 203.0.113.9 (benign public IP)
    Note over Server: passes blocklist check
    Server->>DNS: resolve evil.com (connect time)
    DNS-->>Server: 169.254.169.254 (internal IP, TTL near-zero)
    Note over Server: connects to the internal address the check never saw
```

*The two DNS answers differ, so the address that gets checked is never the address that gets fetched.*

**HTTP redirects.** A user supplies a URL that initially points to an external server you allow. That server redirects to `http://192.168.0.1/admin`. If your HTTP client follows redirects (which most do by default), the redirect destination is fetched using your server's network position, and it may never be checked by your blocklist at all. Even if your blocklist runs on the initial URL, redirect hops bypass it.

```mermaid
sequenceDiagram
    participant Server
    participant Allowed as allowed-external.com
    participant Internal as 192.168.0.1/admin
    Server->>Allowed: GET / (URL passed the check)
    Allowed-->>Server: 302 Redirect to 192.168.0.1/admin
    Server->>Internal: GET /admin (client follows automatically)
    Internal-->>Server: admin panel response
    Note over Server: the redirect hop was never re-checked
```

*The blocklist saw only the first hop; the client walked itself into the second.*

**IPv6 and IPv4-mapped addresses.** Blocklists typically cover IPv4 private ranges. An attacker can represent the same address in IPv6 notation (`::1` for loopback, `::ffff:127.0.0.1` for IPv4-mapped loopback), in IPv6-mapped IPv4 private ranges, or as decimal, hex, or octal representations of the same integer. Libraries may normalize these inconsistently, so a blocklist regex that catches `127.0.0.1` might not catch `0x7f000001` or `2130706433` (the decimal representation of the same address).

**Special IP addresses.** `0.0.0.0` is treated as loopback on some systems. `0177.0.0.1` is octal for `127.0.0.1`. Link-local addresses (`169.254.0.0/16`) cover the metadata range. A comprehensive blocklist needs to cover all of these — and attackers are creative about finding encodings you didn't think of.

**Non-HTTP schemes.** If your URL fetcher accepts arbitrary scheme prefixes, an attacker may supply `file:///etc/passwd`, `gopher://internal-redis:6379/_SET%20key%20value`, or `dict://` targets. File-read and Gopher-based protocol attacks are qualitatively different from HTTP SSRF but share the same root cause: the server trusts the user-supplied scheme.

**Wildcard DNS pointing inward.** Some organizations run internal wildcard DNS that resolve `*.example.internal` to internal IPs. A blocklist that checks public DNS resolvers rather than the same resolver your server uses may see different results.

The common thread: blocklisting is a list of known-bad patterns, and attackers find gaps. Allow-listing is a set of known-good destinations, and everything not on the list is refused. It fails closed.

### The Robust Approach

**Step 1: Allow-list permitted destinations.** For every feature that fetches a user-supplied URL, define the set of destinations that are legitimate for that feature. A webhook feature that integrates with Stripe needs to reach Stripe's servers. A link-preview feature might need to reach arbitrary external hosts — but not internal ones. Express permitted destinations as a set of allowed hostnames or domain suffixes, and refuse everything else by default.

For features that genuinely need to reach arbitrary external hosts (link previews are the hardest case), you cannot allow-list by hostname — so you allow-list by network location: "any IP that is not in a private, loopback, link-local, or reserved range." This is still an allow-list (public internet addresses are the permitted set); it just covers a wider range.

**Step 2: Resolve the hostname and validate the resolved IP.** Do not validate the hostname string. Resolve it to an IP address using whatever DNS resolver your application uses, then check that IP against your constraints. If the resolved IP is in a private range, loopback, link-local, or cloud-metadata range, reject the request before connecting.

**Step 3: Pin to that IP for the actual connection — or re-validate.** After you resolve and validate the IP, make your HTTP connection to that specific IP address, not by re-resolving the hostname. This closes the DNS rebinding window: even if the DNS changes between validation and connection, you're connecting to the IP you already checked. Alternatively, re-resolve and re-validate immediately before each connection (including redirect hops), but the pin approach is simpler and more reliable.

**Step 4: Decide on redirects — explicitly.** Either disable redirect following entirely, or intercept each redirect and re-validate the redirect destination (hostname and resolved IP) before following it. Following redirects silently and transparently is what creates the redirect-to-internal evasion.

```mermaid
flowchart TD
    A["User-supplied URL"] --> B{"Scheme is https<br/>(or explicitly permitted)?"}
    B -- No --> R1["Reject"]
    B -- Yes --> C["Resolve hostname to IP"]
    C --> D{"Resolved IP in<br/>loopback/private/link-local/<br/>metadata range?"}
    D -- Yes --> R1
    D -- No --> E["Pin connection to resolved IP"]
    E --> F["Fetch"]
    F --> G{"Response is a redirect?"}
    G -- Yes --> H{"Redirects allowed?"}
    H -- No --> R1
    H -- Yes --> C
    G -- No --> I["Process response"]
```

*Every path through the pipeline ends at the same reject state, and a redirect re-enters the pipeline at the top rather than skipping the checks.*

**Step 5: Constrain response handling.** Do not reflect the raw response body back to the user. If you do, an attacker who successfully reaches an internal endpoint gets the content directly. Even if SSRF is possible, not reflecting the response body limits exfiltration. Validate response content-type before acting on the response: if you expected an image and got a JSON document containing cloud credentials, refuse to process it.

**Step 6: Push the control below the app layer.** Application-layer controls are necessary but not sufficient. A bug in your validation, a library that handles an edge case differently, a new encoding you didn't consider — any of these can bypass app-layer controls. The structural backstop is network egress control: configure your network so that the server running user-supplied-URL features is only allowed to make outbound connections to the specific hosts it legitimately needs. An egress proxy or network policy that enforces this means that even a complete bypass of your application-layer controls cannot reach the cloud metadata endpoint or internal services, because the network itself refuses the connection.

**What about non-HTTP schemes?** Validate that the scheme is exactly `https://` (or `http://` if plaintext is genuinely required) before any other processing. Reject `file://`, `gopher://`, `dict://`, `ftp://`, and any scheme you don't explicitly permit.

---

## The Workflow (Copy This)

Follow these six steps whenever you add or audit a URL-fetching feature.

**Step 1 — Inventory features that fetch user-supplied URLs.**

Go through the codebase and find every place where a URL, hostname, or IP address supplied by the user is used as the destination of an outbound connection. Include webhooks, import URLs, proxy paths, health-check pings, avatar URLs, link previews, file-from-URL features, and any integration that calls an endpoint the user can configure. Write them down — this is your SSRF attack surface.

**Step 2 — For each feature, define the destination allow-list.**

Ask: what are the legitimate destinations for this feature? Can it be a specific set of hostnames (a webhook destination for a known integration partner)? A pattern (any HTTPS URL, provided it resolves to a public IP)? Document the intended scope. The narrower the scope, the stronger the control.

**Step 3 — Implement resolve-then-validate-IP.**

For each feature, implement the following in order:
- Parse and validate the scheme (must be `https` or explicitly permitted).
- Resolve the hostname using the application's DNS resolver.
- Check every resolved IP against a reject-list of:
  - Loopback (`127.0.0.0/8`, `::1`)
  - Private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)
  - Link-local (`169.254.0.0/16`, `fe80::/10`)
  - IPv4-mapped IPv6 (`::ffff:0:0/96`)
  - Any cloud provider metadata ranges relevant to your deployment (consult your provider's current documentation)
  - Any other reserved or special-purpose ranges
- If any resolved IP fails the check, reject the request.
- Pin the HTTP client to connect to the resolved IP, not by re-resolving the hostname.

**Step 4 — Decide and enforce the redirect policy.**

Choose one of:
- Disable redirect following entirely.
- Intercept each redirect, extract the redirect destination URL, and run the full resolve-then-validate-IP check on the redirect destination before following.

Document the choice and make sure the HTTP client is configured to respect it — many HTTP clients follow redirects by default and need explicit configuration to stop.

**Step 5 — Constrain response handling.**

- Do not echo the response body to the user in raw form.
- Validate content-type before processing (if you expected an image, verify the response is an image before storing or displaying it).
- Set a response size limit appropriate to the feature (prevent reading gigabytes from an internal service).
- Set a connection and read timeout to prevent the feature from being used for port scanning (open ports respond quickly; closed ports time out — an attacker can infer topology from timing).

**Step 6 — Add egress controls at the network layer.**

Work with whoever manages your network or cloud configuration to constrain egress from the hosts running these features. Options include:
- An egress proxy that allows only specific hostnames or IP ranges.
- Cloud security group or network policy rules that deny outbound traffic to private ranges.
- A dedicated network segment for services with user-supplied-URL features, with tight egress rules.

Document the residual risk: what can the service still reach that an attacker could exploit, if app-layer controls were bypassed?

---

## Produce the Artifact

Produce this hardening spec for the URL-fetching feature you are securing. Fill in every section.

```
# SSRF Hardening Spec — [Feature Name]

## Feature Description
[One sentence: what the feature does and why it needs to fetch a URL.]

## Destination Allow-List
[Permitted destinations expressed as:]
  - Scheme(s) permitted: [e.g. https only]
  - Permitted hostnames or patterns: [e.g. "any", or list specific hostnames/domains]
  - Permitted resolved-IP rule: [e.g. "any public unicast IP; reject loopback, private, link-local, IPv4-mapped, metadata ranges"]

## Resolve-Then-Validate-IP Step
Implementation:
  1. Parse URL; reject if scheme is not in [permitted schemes].
  2. Resolve hostname via [resolver name/config].
  3. Reject if resolved IP is in any of:
       - 127.0.0.0/8 (loopback IPv4)
       - ::1 (loopback IPv6)
       - 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (RFC 1918 private)
       - 169.254.0.0/16 (link-local IPv4 / metadata)
       - fe80::/10 (link-local IPv6)
       - ::ffff:0:0/96 (IPv4-mapped IPv6)
       - [Cloud provider metadata range — verify in current provider docs]
       - [Any other internal ranges for this environment]
  4. Pin connection to resolved IP (do not re-resolve at connect time).

## Redirect Handling Decision
[ ] Redirects disabled entirely.
[ ] Redirects intercepted; each hop's destination runs the full resolve-then-validate-IP check above.

## Response Handling Rules
  - Response body reflected to user? [Yes / No — No is strongly preferred]
  - Content-type validated before processing? [Yes / No]
  - Max response size: [bytes]
  - Connection timeout: [ms]
  - Read timeout: [ms]

## Evasions This Control Defeats
1. DNS rebinding — [Defeated because: resolving once and pinning to the validated IP means the connection goes to the IP we checked, not a re-resolved one. A changed DNS answer after validation has no effect.]
2. Redirect to internal address — [Defeated because: redirect following is disabled / each redirect hop is re-validated before following, so a redirect to 192.168.x.x is caught.]
3. Hex/octal/decimal IP encoding — [Defeated because: we validate the resolved numeric IP, not the string. 0x7f000001 and 2130706433 both resolve to 127.0.0.1 and are caught by the loopback check.]

## Residual Risk
[One sentence: what can still be reached if app-layer validation is bypassed, or what classes of attack this control does not prevent.]
Example: "If app-layer validation is bypassed, the server could still reach any host accessible from its subnet. The network-layer egress control below is the structural backstop."

## Network-Layer Egress Control
  - Type: [egress proxy / cloud security group rule / network policy / firewall rule]
  - Rule: [e.g. "Allow outbound 443 to 0.0.0.0/0 except RFC 1918 ranges and 169.254.0.0/16; deny all else."]
  - Verified by: [who confirmed this is in place and how]
```

---

## Pitfalls

**Pitfall 1: Validating the hostname string but re-resolving at connect time (TOCTOU/DNS rebinding)**

The tell: you resolve the hostname to check it, decide it's safe, then pass the original hostname string to your HTTP client. The HTTP client re-resolves the hostname when it opens the connection.

Fix: after resolving and validating the IP, construct the connection URL using the IP address directly, or use a lower-level HTTP API that lets you specify the target IP while keeping the `Host` header intact. Any implementation that validates the hostname at one moment and resolves it again at another is vulnerable to DNS rebinding regardless of how thorough the validation was.

**Pitfall 2: Blocklisting instead of allow-listing**

The tell: the protection is a list of things you refuse, rather than a list of things you permit. If you catch yourself writing "reject if address contains '169.254' or '127.0.0.1' or '192.168'" you are blocklisting.

Fix: invert the logic. Start from "refuse everything" and add only what the feature legitimately needs. If the feature truly needs to reach arbitrary public URLs, the allow-list is "any IP that is not in a private/reserved range" — that is still an allow-list, because the default is deny and the public internet is the permitted set.

**Pitfall 3: Following redirects without re-validating each hop**

The tell: your HTTP library follows redirects automatically (the default in most libraries), and your validation only runs on the initial URL.

Fix: configure the HTTP client to not follow redirects, and handle them manually. For each redirect, extract the `Location` header, run the full resolve-then-validate-IP check on it, then proceed only if it passes. Do not follow more hops than the feature legitimately needs (usually zero or one).

**Pitfall 4: Reflecting the fetched response body to the attacker**

The tell: the feature returns the content it fetched to the user in the HTTP response, or stores it and displays it. If SSRF is possible, this converts a blind SSRF (the attacker can trigger requests but can't see the results) into a full-read SSRF (the attacker gets the response body, including cloud credentials, internal API responses, config files).

Fix: process the response on the server side without echoing it. If the feature genuinely needs to display what was fetched (a link preview, an avatar), validate content-type strictly, enforce size limits, and transform the content (resize the image, extract only the title text) rather than serving raw bytes. Never reflect the raw response body of an arbitrary URL fetch back to the user.

**Pitfall 5: Forgetting non-HTTP schemes**

The tell: the validation checks IP addresses and redirect behavior, but never checks whether the scheme is `https://`. A user supplies `file:///etc/passwd` or `gopher://127.0.0.1:6379/` and the HTTP client handles it, because many support multiple schemes.

Fix: validate the scheme first, before any other processing. Maintain an explicit set of permitted schemes (almost always just `https`, and possibly `http` if plaintext is needed for a specific reason). Reject anything not in that set immediately, before resolving the hostname.

**Pitfall 6: Forgetting IPv4-mapped and special-purpose IPv6 addresses**

The tell: the IP validation checks `127.0.0.1`, `10.x.x.x`, `192.168.x.x`, `169.254.x.x` — but in IPv4 notation only. An attacker supplies a hostname that resolves to `::ffff:169.254.169.254` (the IPv4-mapped form of the metadata address) or `::ffff:7f00:0001` (IPv4-mapped loopback), and these slip through.

Fix: normalize any resolved IP to a canonical form and check all relevant families. `::ffff:169.254.169.254` and `169.254.169.254` are the same address. Your IP-range check must cover IPv6 representations of IPv4 private/link-local ranges, IPv6 loopback (`::1`), and link-local IPv6 (`fe80::/10`).

---

## Terms Used

- **SSRF (Server-side request forgery)** — Coercing the server into making requests to attacker-chosen destinations, abusing its trusted network position to reach internal services or metadata.

- **Cloud metadata endpoint** — An internal address cloud instances query for configuration and often credentials; a frequent SSRF target. Reachable only from within the instance or pod; different address and path layout per provider.

- **Allow-list** — Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions.

- **Blocklist** — A list of disallowed inputs/destinations; weaker than allow-listing because attackers route around it via encodings, rebinding, redirects, and edge-case representations.

- **DNS rebinding** — An SSRF evasion where a hostname resolves to a benign IP at validation time and an internal IP at fetch time, defeating string-based or resolve-once-but-reconnect-by-hostname checks.

- **Redirect** — An HTTP response instructing the client to fetch another URL; an SSRF evasion when a fetcher follows redirects into internal targets unchecked.

- **Loopback** — The local host interface (e.g. `127.0.0.1`, `::1`); a common SSRF target for reaching services bound only to the local machine.

- **IPv4-mapped IPv6 address** — An IPv6 representation of an IPv4 address (e.g. `::ffff:169.254.169.254`); often overlooked in IP-range blocklists, enabling bypass.

- **Egress proxy** — A network chokepoint through which outbound traffic must pass and which allow-lists destinations; makes SSRF structurally hard regardless of application-layer bypasses.

- **Network egress control** — Any network-layer rule (firewall, security group, policy) that restricts what outbound connections a host is allowed to make; the structural backstop layer below app-layer SSRF controls.

- **TOCTOU (Time-of-check to time-of-use)** — A flaw where a value validated at one moment differs when used later; in SSRF, the classic instance is DNS rebinding: the IP at check-time and the IP at connection-time differ.

- **Trust boundary** — The seam where data or control crosses from untrusted to trusted; a user-supplied URL is untrusted and crosses a trust boundary when your server uses it to make an outbound request.

- **Source** — A place where untrusted data enters the system; in SSRF, the user-supplied URL is the source.

- **Sink** — A dangerous operation where untrusted data could cause harm; in SSRF, the outbound HTTP request is the sink.

---

## Going Deeper

**Read:**
- Your cloud provider's current documentation on instance metadata, IMDSv2 (or the equivalent for your provider), and metadata endpoint hardening. These details change — do not rely on memory or training data. Search your provider's official security docs for "metadata endpoint" and "SSRF protection."
- The OWASP SSRF Prevention Cheat Sheet (verify current version at owasp.org) for IP-range reference lists and language-specific implementation guidance.
- SSRF Bible (publicly available PDF, search by name) for an exhaustive catalog of encoding evasions — useful for understanding the full threat model even if you adopt the allow-list approach that defeats them structurally.

**Practice:**
- Pick one URL-fetching feature in your current codebase. Map it against the six workflow steps. Fill in the artifact template above completely. Where you cannot fill in a section, that gap is a finding.
- In a safe lab environment, set up a local HTTP server on `127.0.0.1:8080` and write a test that attempts to reach it through your feature with direct IP notation, with a hostname that resolves to `127.0.0.1`, and with a redirect chain that terminates at it. Verify that your controls stop all three.
- Review how your application's HTTP client library handles redirects by default. Most follow them silently. Read its documentation and find the option to disable redirect following or intercept redirect responses before they are followed.

**Bridge to Rung 7:**
SSRF is an input-trust failure: your server trusted a destination it was given. Rung 7 covers three qualitatively different failure modes that share a common theme — the vulnerability is in the defaults rather than in input processing. Native deserialization trusts the structure of bytes it is handed. Security misconfiguration trusts that the framework's defaults are safe for production. Cryptographic failures trust that the standard library choice or the hash function in use is appropriate for the job. All three bite quietly: they leave no obvious injection point in code review, and they are often present for months or years before anyone notices. Rung 7 is about developing the habit of auditing defaults rather than only auditing inputs.
