# Security Headers & Transport Hardening — Cheap Fixes, Expensive Ignorance — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically.

---

- **Access-Control-Allow-Credentials**: The CORS response header that, when set to `true`, permits cookies and authorization headers to ride along on cross-origin requests. It is forbidden to combine this with a wildcard `Access-Control-Allow-Origin`, because doing so would let any site read authenticated data.

- **Access-Control-Allow-Methods / Allow-Headers / Max-Age**: A family of CORS response headers that tell the browser which HTTP methods and request headers are permitted cross-origin, and how long (in seconds) the browser may cache a preflight result before asking again.

- **Access-Control-Allow-Origin**: The CORS response header that names which origin (or the wildcard `*`) is permitted to read the response. Only one value may be present per response; for multi-origin support the server echoes the allowlisted requesting origin dynamically.

- **Allow-list**: A set of explicitly permitted values — origins, framing parents, script sources — matched exactly at runtime. An allow-list is the correct model for CORS origins and CSP sources; it is far safer than a blocklist, which must enumerate every bad value.

- **Ambient authority**: The implicit power a cookie grants any request headed for its destination domain. The browser attaches matching cookies automatically, which is convenient but is exactly what CSRF exploits to issue authenticated requests the user never intended.

- **Anti-CSRF token**: An unpredictable per-session or per-request secret value that the server embeds in forms and validates when the form is submitted. Because a cross-origin attacker cannot read the page to learn the token, a forged request cannot supply it. Layered on top of SameSite for defense in depth.

- **Base-uri / form-action**: CSP directives that restrict the document's base URL and the destinations to which forms may submit. Both close injection side-channels that `script-src` alone does not cover — an attacker who can inject a `<base>` tag or a `<form action>` can redirect data without running script.

- **Blast radius**: The scope of damage if a control fails or an attack succeeds. Together with exploitability, it is one of the two axes used to prioritize which security gaps to close first.

- **Browser-enforced**: Describes a control the server communicates via a response header and a cooperating modern browser applies on the page's behalf. The word "browser-enforced" signals the important limitation: the control does nothing against non-browser clients such as `curl`, server-to-server calls, or an attacker's custom HTTP client.

- **Certificate**: A signed document that binds a hostname to a public key and is validated up a chain of trust to a certificate authority the browser already trusts. Presenting a valid certificate is how a server proves to the browser that it is the legitimate host and not an impersonator.

- **Certificate authority (CA)**: An entity that browsers trust to vouch for the identity of certificate holders. When a CA signs a certificate it asserts it verified the applicant controls the named domain. The root CAs are pre-installed in operating systems and browsers.

- **Certificate automation**: Automated issuance and renewal of TLS certificates, typically via a protocol such as ACME. Without automation, certificates expire silently and cause outages; automation is the only reliable defense against lapsed certificates.

- **Certificate lifetime / renewal**: Certificates carry an expiry date and must be renewed before that date. Shorter lifetimes limit the window an accidentally compromised certificate can be abused, but they raise the stakes of renewal failures, making automation essential.

- **Chain of trust**: The signed path from a server's leaf certificate through one or more intermediate certificates up to a root certificate authority that the browser already trusts. Every link in the chain must be valid for the browser to accept the server's identity.

- **CI guardrail**: A pipeline check that enforces the security posture before code ships. Examples include asserting that responses carry expected headers, linting a CSP for dangerous keywords, or running an external scanner against a staging environment.

- **Cipher suite**: The combination of cryptographic algorithms a TLS connection negotiates to handle key exchange, authentication, encryption, and integrity. Modern suites are broadly preferred over legacy ones; specific recommendations shift over time and should be verified against current guidance rather than memorized from a fixed list.

- **Clickjacking (UI redressing)**: An attack that renders your legitimate page invisibly inside an iframe on an attacker-controlled site and tricks a victim into clicking a hidden control — authorizing a transfer, changing a password, granting permissions — while believing they clicked something benign.

- **Confidentiality / integrity / server identity**: The three core guarantees TLS provides. Confidentiality means traffic is encrypted and unreadable by eavesdroppers. Integrity means tampering is detectable. Server identity means the certificate proves you reached the real host, not an impostor.

- **Connect-src**: The CSP directive controlling permitted destinations for outbound `fetch`, `XMLHttpRequest`, `WebSocket`, and `EventSource` connections. Locking `connect-src` limits where exfiltrated data can be sent even if script injection occurs.

- **Content-Security-Policy (CSP)**: A response header that instructs the browser to load resources only from permitted sources and to block or restrict inline script, thus reducing the damage an XSS injection can do. CSP does not prevent injection — contextual output encoding does — but it limits what injected code can accomplish.

- **Content-Type**: The response header declaring the media type of a response body (for example `text/html` or `image/png`). A correct and explicit `Content-Type` is what `nosniff` anchors on; if the declared type is wrong, nosniff prevents sniffing but also prevents the resource working correctly.

- **Contextual output encoding**: Encoding untrusted data specifically for the context in which it appears — HTML body, HTML attribute, JavaScript string, URL parameter — so the browser treats it as data, not as markup or code. This is the primary defense against XSS; CSP is the backstop if encoding fails.

- **COOP (Cross-Origin-Opener-Policy)**: A response header that controls whether your document shares a browsing context group with documents opened by cross-origin navigations. Isolating the context group prevents cross-origin pages from holding a reference to your window and probing its state.

- **COEP (Cross-Origin-Embedder-Policy)**: A response header that requires all subresources your page loads to explicitly opt into being loadable cross-origin. Together with COOP it establishes cross-origin isolation, which is required to enable certain powerful browser features.

- **CORP (Cross-Origin-Resource-Policy)**: A response header a resource server sets to declare which origins are permitted to embed or fetch that resource. It extends the same-origin policy to resource servers that would otherwise be loadable by any origin.

- **CORS (Cross-Origin Resource Sharing)**: The mechanism by which a server deliberately grants specific origins permission to read its responses via script, relaxing the browser's same-origin policy in a controlled way. CORS is an opt-in relaxation, not a security feature in itself; misconfigured CORS is a vulnerability.

- **Cross-origin**: Describes a request, resource load, or access between two URLs that do not share an origin. Cross-origin interactions are governed by the same-origin policy and, when deliberate, by CORS.

- **Cross-origin isolation**: A hardened browser state entered when a document sets both COOP and COEP correctly. In this state the document is isolated from cross-origin interference, enabling features like high-resolution timers and `SharedArrayBuffer` that require protection against side-channel attacks.

- **CSRF (Cross-Site Request Forgery)**: An attack in which a page on one origin causes the victim's browser to issue a state-changing request to another origin — one the victim is authenticated to — using the browser's automatic cookie attachment. The server cannot distinguish this forged request from a legitimate one without an additional check.

- **Default-src**: The CSP fallback directive. When a more specific directive (`script-src`, `img-src`, etc.) is not explicitly set, `default-src` governs that resource type. Setting a restrictive `default-src` ensures new resource types are covered by default.

- **Directive**: A single named rule within a CSP policy governing one resource type or browser behavior. Each directive has its own source list. Directives are separated by semicolons in the header value.

- **Embedding origin**: An origin that loads your page inside its own frame. The `frame-ancestors` CSP directive defines the allow-list of embedding origins that are permitted to do this.

- **Exploitability**: How readily a weakness can actually be abused given real-world attacker capabilities. Combined with blast radius, exploitability is the primary axis for prioritizing remediation — a high-severity finding with low real-world exploitability may wait while a moderate finding with trivial exploitability ships first.

- **Frame-ancestors**: A CSP directive specifying which origins may embed your page in a frame, iframe, or object. It supersedes `X-Frame-Options` and is more expressive, allowing multiple specific origins rather than just DENY or SAMEORIGIN.

- **Hash (CSP)**: A precomputed cryptographic hash of an inline script's or style's exact text content, listed in the CSP source list. The browser computes the hash of each inline block and allows it only if the hash matches, permitting necessary inline content without opening `unsafe-inline` to all inline code.

- **Header**: A name/value instruction line a server sends above the HTTP response body. Headers tell the browser how to treat the response. Security headers are the subset the browser enforces on the page's behalf — they are not server-side controls; they are instructions a cooperating browser acts on.

- **Header-presence check**: A CI test that asserts responses from the application carry the expected security headers. A failing check catches a regression — middleware removed, a new endpoint added without the shared layer — before it reaches production.

- **__Host- / __Secure- prefixes**: Cookie name prefixes that signal stricter requirements to the browser. A cookie named `__Host-` must have `Secure`, no explicit `Domain`, and `Path=/`; `__Secure-` requires `Secure`. These prefixes harden cookies against overwrite attacks and unintended domain scoping.

- **HSTS (Strict-Transport-Security)**: A response header that, after a successful HTTPS visit, instructs the browser to automatically upgrade any plaintext HTTP requests to the same host to HTTPS and to refuse to complete the connection if a valid certificate is not presented, for the duration of `max-age`.

- **HttpOnly**: A cookie attribute that prevents client-side JavaScript from reading the cookie via `document.cookie`. It limits the damage of XSS by keeping session tokens out of attacker-controlled script, though it does not stop the browser sending the cookie on requests.

- **HTTPS**: HTTP carried over TLS. It provides an encrypted, integrity-checked, server-authenticated channel. Every security header on this ladder assumes HTTPS is in place; without it, headers can be stripped or injected in transit, and credentials are exposed in plaintext.

- **iframe**: An HTML element that embeds one page inside another as a nested browsing context. The iframe is the mechanism clickjacking exploits, and it is what `frame-ancestors` and `X-Frame-Options` restrict.

- **img-src**: The CSP directive governing permitted sources for images loaded by the page. Restricting it limits where pixel-timing or tracking requests can be sent, though images are lower risk than scripts.

- **includeSubDomains**: An HSTS directive option that extends the HTTPS-only commitment to all subdomains of the host. Before setting it, every subdomain must serve valid HTTPS; a subdomain still on plaintext will become unreachable.

- **Lax**: The SameSite cookie value that sends the cookie on top-level navigations initiated by the user (such as clicking a link) but not on subresource loads or cross-site form POSTs. It is a reasonable middle ground that blocks most CSRF while preserving expected link-navigation behavior.

- **Max-age (HSTS)**: The number of seconds the browser remembers to enforce HTTPS for a host after receiving an HSTS header. Staging with a short value (minutes or hours) before committing to the standard long value (typically a year or more) allows safe rollout and rollback.

- **MIME sniffing**: The browser behavior of guessing a resource's content type from the bytes of its body rather than trusting the `Content-Type` header. An uploaded file declared as an image but containing HTML could be sniffed as text/html and executed; `nosniff` disables this inference.

- **MITM (man-in-the-middle)**: An attacker positioned on the network path between a client and server who can read, modify, or inject traffic. MITM is what TLS prevents by encrypting and authenticating the channel; it is the threat model HSTS and mixed-content restrictions address.

- **Mixed content**: The loading of HTTP (plaintext) resources — images, scripts, stylesheets, fonts — on an HTTPS page. Mixed active content (scripts) is blocked by browsers; mixed passive content may be blocked or warned. Either way it undermines the security guarantees of the HTTPS context.

- **Network tab**: The panel in browser developer tools that lists every HTTP request made by the page along with its response status, headers, and body. Reading response headers in the network tab is the first hands-on skill in this guide and the primary tool for diagnosing header misconfigurations.

- **None (SameSite)**: The SameSite value that places no restriction on cross-site sending. A cookie with `SameSite=None` must also carry `Secure`, and it will be sent on all cross-site requests including third-party embeds and cross-site POSTs.

- **Nonce**: A random, unguessable value generated fresh for each HTTP response, placed in the `Content-Security-Policy` header and in the `nonce` attribute of permitted inline scripts. The browser allows only inline scripts whose nonce matches, enabling necessary inline code without broadly enabling `unsafe-inline`.

- **Opaque response**: A cross-origin response the browser allows a page to receive — for instance from a `fetch` with `mode: 'no-cors'` — but whose body and headers the page's script cannot read. The same-origin policy is preserved because the data is used but not readable.

- **Origin**: The triple of scheme, host, and port derived from a URL. Two URLs share an origin only when all three parts match exactly. The origin is the fundamental unit of trust in the browser security model.

- **Origin reflection**: The dangerous CORS misconfiguration in which a server reads the `Origin` request header and echoes it directly into `Access-Control-Allow-Origin` without validating it against an allowlist. When combined with `Access-Control-Allow-Credentials: true`, any origin can read authenticated responses.

- **Path (cookie attribute)**: A cookie attribute that scopes which URL paths the cookie is sent to within a domain. It is a modest scoping tool, not a security boundary, because any script on the domain can still read the cookie unless `HttpOnly` is set.

- **Permissions-Policy**: A response header that explicitly disables browser features — camera, microphone, geolocation, payment, USB access, and others — that the application does not use. Disabling unused features shrinks the attack surface available to injected content or compromised third-party scripts.

- **Platform default**: A secure configuration emitted by a shared infrastructure layer — reverse proxy, API gateway, CDN edge, web framework — that every service inherits automatically. Making security the default means a new service is born with the right posture and an engineer must explicitly opt out rather than opt in.

- **Posture**: The complete, coherent set of headers, TLS settings, and transport choices treated as one mutually reinforcing system. Thinking in posture rather than in individual headers catches gaps where headers undermine each other or where a strong header sits over a weak TLS configuration.

- **Preload (HSTS)**: An HSTS directive option that signals willingness to be included in browsers' hardcoded preload lists, so even the very first visit to the host — before any HSTS response has been seen — is forced to HTTPS. Inclusion is slow and reversal is very slow; it is a long-term commitment.

- **Preflight**: An HTTP `OPTIONS` request the browser automatically sends before a non-simple cross-origin request, carrying `Access-Control-Request-Method` and `Access-Control-Request-Headers`. The server's response tells the browser whether the actual request is permitted; if it is not, the browser never sends it.

- **Protocol version (TLS)**: A TLS specification version. Older versions have known weaknesses and should be disabled. Current safe minimums shift over time and must be verified against current guidance rather than assumed from training knowledge.

- **Referrer-Policy**: A response header controlling how much URL information is included in the `Referer` header when a user navigates away from your page or a resource is fetched. Tightening this policy prevents sensitive URL tokens or path information from leaking to third parties.

- **Referer header**: The request header the browser attaches to indicate the page the user came from. It is a passive information-leak vector — URL parameters, session tokens embedded in URLs, and internal path structures can all leak via `Referer` to the destination origin and to analytics providers.

- **Report-only mode (CSP)**: A CSP delivered via `Content-Security-Policy-Report-Only` rather than `Content-Security-Policy`. The browser evaluates the policy and sends violation reports to the configured endpoint but does not block anything. This allows safe incremental rollout and discovery of what a policy would break before enforcement begins.

- **Reporting endpoint**: A URL the browser sends structured violation reports to when a CSP (or other reporting-enabled) policy is triggered. Reports tell you whether violations are real-world usage your policy is too strict about, or actual injection attempts the policy is correctly blocking.

- **Request header vs response header**: Request headers are sent from the browser to the server and describe the request (accepted content types, cookies, origin, etc.). Response headers come back from the server and describe the response. Security headers on this ladder are response headers — the server is instructing the browser how to treat what it just sent.

- **Residual risk**: The risk that genuinely remains after a control is in place. Naming residual risk explicitly is a mark of rigorous security reasoning; claiming a control eliminates risk entirely is usually false and misleads prioritization.

- **Reviewed exception**: A documented, deliberately approved deviation from the secure platform default — for example a loosened CORS rule for a public API or a page that must allow framing. A reviewed exception is traceable and revisable; a silent omission is a hidden vulnerability.

- **Same-origin policy**: The browser's foundational default rule that script running on one origin may not freely read responses from a different origin. It is the wall most security headers either tighten or carefully, deliberately relax.

- **SameSite**: A cookie attribute governing whether the browser sends the cookie on cross-site requests. It has three values — `Strict`, `Lax`, and `None` — with `Strict` offering the strongest CSRF protection and `None` offering none.

- **Scheme / host / port**: The three components of an origin. Scheme is the protocol (`http` vs `https`). Host is the exact domain. Port is the network port (with defaults implied: 443 for https, 80 for http). All three must match for two URLs to be same-origin.

- **Script-src**: The CSP directive governing permitted sources for JavaScript. It is the most critical directive for XSS mitigation; a permissive `script-src` largely defeats the policy's protective purpose even if other directives are tight.

- **Secure (cookie attribute)**: A cookie attribute that instructs the browser to transmit the cookie only over HTTPS connections. Without it, the cookie is sent in plaintext over HTTP, defeating the session security TLS provides.

- **Security scanning**: Automated external checks — run in CI, on a schedule, or by a dedicated tool — that evaluate the live application's header posture, TLS configuration, and certificate health against current best practice and flag regressions before they persist in production.

- **Security theater**: Controls that create the appearance of security without meaningfully reducing risk — a header that sounds reassuring but defends against no real attack in context, or a policy so riddled with exceptions it cannot block anything. The antidote is asking for each control: what specific attack does this stop?

- **Shared edge / gateway / middleware**: The reverse proxy, API gateway, CDN edge configuration, or web framework layer that terminates TLS and emits common headers for every service behind it. Centralizing header logic here is what makes platform defaults possible and avoids inconsistency across services.

- **Simple request**: A cross-origin request that meets specific criteria — limited methods, no custom headers, allowed content types — allowing the browser to send it without a preflight. The response can still be blocked by the same-origin policy; the simplicity only affects whether a preflight is required.

- **Site vs origin**: A site is a broader grouping based on the registrable domain (roughly, the public suffix plus one label) regardless of port or scheme. An origin is more specific (scheme + exact host + port). `SameSite` reasons about site-level boundaries; the same-origin policy enforces origin-level boundaries.

- **Source list**: The set of permitted sources for a CSP directive, expressed as a space-separated list of values such as hostnames, scheme sources, `'self'`, `'none'`, nonces, hashes, or special keywords like `strict-dynamic`.

- **SRI (Subresource Integrity)**: A mechanism that lets a page pin the expected cryptographic hash of a third-party script or stylesheet. The browser rejects any fetched version whose hash does not match, preventing a compromised or swapped CDN-hosted file from executing in your users' browsers.

- **SRI hash / integrity attribute**: The specific hash value — prefixed with the algorithm name, e.g., `sha384-...` — placed in a `<script>` or `<link>` tag's `integrity` attribute. The browser fetches the resource, hashes it, and refuses to load it if the hashes differ.

- **SSL stripping / downgrade attack**: A network-level attack in which an attacker intercepts the user's initial plaintext HTTP request and proxies a separate HTTPS connection to the server, keeping the user on HTTP indefinitely. The user sees no secure indicator. HSTS defeats this by preventing the browser from ever sending the initial plaintext request.

- **Strict (SameSite)**: The SameSite value that never sends the cookie on any cross-site request, including top-level navigations from another site. It provides the strongest CSRF protection but may break flows where arriving at your site from an external link needs to carry an existing session.

- **strict-dynamic**: A CSP source-list keyword that lets already-trusted scripts — ones loaded with a valid nonce or hash — dynamically load further scripts without those additional scripts needing to be explicitly listed. It enables CSP on complex applications with many script dependencies while avoiding ever-growing host allow-lists.

- **Structural vs compensating control**: A structural control makes a class of vulnerability impossible by construction — for example, parameterized queries eliminate SQL injection structurally. A compensating control assumes the vulnerability might exist and limits the damage — for example, CSP reduces XSS blast radius. Both have roles; understanding which is which shapes how much residual risk remains.

- **Style-src**: The CSP directive governing permitted sources for stylesheets. CSS injection can be used to exfiltrate data or alter page appearance in misleading ways; restricting `style-src` addresses this, though it is generally lower urgency than restricting `script-src`.

- **TLS (Transport Layer Security)**: The protocol that sits beneath HTTPS and provides the three transport-layer guarantees: confidentiality (encryption), integrity (tamper detection), and server identity (certificate validation). TLS is the floor everything else stands on.

- **TLS termination**: The point in the network path — often a load balancer, reverse proxy, or CDN edge — where the encrypted TLS connection is decrypted into plaintext for internal forwarding. This is the natural place to configure TLS settings, apply HSTS, and add standard security headers for all services behind the edge.

- **Unsafe-eval**: A CSP source-list keyword that re-permits dynamic code execution via `eval()`, `Function()`, and related mechanisms. Including it largely defeats the policy's protection against injected code that exploits eval.

- **Unsafe-inline**: A CSP source-list keyword that re-permits all inline scripts or styles. Including it in `script-src` largely defeats the policy's XSS mitigation purpose, because injected inline scripts are exactly what CSP is meant to block.

- **Violation report**: A browser-sent JSON payload delivered to a reporting endpoint when content would have been blocked (in report-only mode) or was blocked (in enforcement mode) by a CSP or other reporting-enabled policy. Analyzing violation reports is how you distinguish real-world breakage from genuine attack attempts during rollout.

- **X-Content-Type-Options: nosniff**: A response header with a single meaningful value, `nosniff`, that instructs the browser to refuse to execute or render a resource if its declared `Content-Type` does not match the context it is being used in, disabling MIME sniffing. It prevents an uploaded file that was stored with an incorrect type from being executed as script or HTML.

- **X-Frame-Options**: An older response header with two meaningful values: `DENY` (no origin may embed this page in a frame) and `SAMEORIGIN` (only the same origin may embed it). It has been superseded by `frame-ancestors` in CSP but is still useful for legacy browser support and should be sent alongside `frame-ancestors` during a transition.

- **XSS (Cross-Site Scripting)**: An attack in which attacker-controlled script executes in another user's browser session, typically by injecting script into a page that other users view. XSS can steal cookies, tokens, and data, or perform actions on the user's behalf. Contextual output encoding is the primary defense; CSP is the backstop that limits the blast radius when encoding fails.
