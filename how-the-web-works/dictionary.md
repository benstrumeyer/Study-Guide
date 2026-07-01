# How the Web Works — End to End — Dictionary

Every term used across the ten-rung ladder, defined in plain English, roughly alphabetical. When a term appears in multiple lessons, the definition here is the canonical one.

---

- **A record**: A DNS resource record that maps a hostname to an IPv4 address. When the resolver finishes its walk of the DNS hierarchy, an A record is usually the final answer that lets a client open a TCP connection.

- **AAAA record**: A DNS resource record that maps a hostname to an IPv6 address. Functionally identical to an A record; the quad-A name simply reflects that IPv6 addresses are four times as long as IPv4 addresses.

- **ACK**: The TCP flag meaning "I acknowledge receipt of data up to sequence number N." Every segment in an established TCP connection carries ACK set; the three-way handshake uses it to confirm the server's SYN before data flows.

- **Accept**: An HTTP request header listing the media types the client is willing to receive (e.g., `Accept: text/html, application/json`). The server uses it to perform content negotiation and sets `Content-Type` on the response accordingly.

- **Age header**: An HTTP response header added by a cache to tell the downstream client how many seconds old the cached response already is. A browser can subtract Age from max-age to determine how much freshness lifetime remains.

- **ALPN (Application-Layer Protocol Negotiation)**: A TLS extension that lets the client advertise which application protocols it supports (e.g., "h2" for HTTP/2, "h3" for HTTP/3) during the TLS handshake. The server picks one and the connection starts in that protocol without an extra round trip.

- **Alt-Svc**: An HTTP response header that advertises an alternative service endpoint — typically an HTTP/3 endpoint — that the client may use for subsequent requests. It is how servers announce QUIC availability to browsers that connected over TCP.

- **application layer**: The topmost layer of the network stack, where protocols like HTTP, DNS, and TLS operate. Application-layer protocols define message format and semantics; they hand their data to the transport layer for delivery.

- **async attribute**: An HTML attribute on a `<script>` tag that tells the browser to download the script in parallel with HTML parsing and execute it as soon as it arrives, without waiting for the parser to finish. Unlike `defer`, execution order relative to other async scripts is not guaranteed.

- **asymmetric encryption**: A cryptographic scheme that uses two mathematically linked keys — a public key to encrypt and a private key to decrypt (or vice versa for signing). It is used in TLS key exchange to establish a shared secret without ever sending that secret over the wire.

- **authentication**: Proof of identity — in TLS, the server presents a certificate signed by a trusted authority so the client can be confident it is talking to the real owner of the domain, not an impersonator.

- **Authorization header**: An HTTP request header used to send credentials to the server, most commonly a Bearer token (e.g., `Authorization: Bearer <token>`). The server validates the credential before granting access to the resource.

- **bisection**: A debugging strategy of dividing a system in half, measuring each half, and recursing into whichever half contains the anomaly. Applied to network problems it means narrowing "the page is slow" down to a specific layer or hop rather than guessing.

- **binary framing**: The HTTP/2 technique of splitting messages into fixed-format binary frames rather than sending them as plain text. Binary framing enables interleaving frames from multiple streams on one connection without ambiguity.

- **blast radius**: The scope of damage a failure or change can cause. A misconfigured CDN cache rule that poisons responses for all users has a large blast radius; a change only affecting one API endpoint has a small one.

- **browser cache**: The cache maintained by the browser itself on the user's local device. It is a private cache — responses stored there are only reusable by that user — and it is checked before any network request is made.

- **byte stream**: TCP's abstraction: data is delivered as a continuous, ordered sequence of bytes with no inherent message boundaries. Application-layer protocols like HTTP impose their own message framing on top of this stream.

- **CNAME**: A DNS record that aliases one hostname to another hostname rather than to an IP address. The resolver follows the chain until it reaches an A or AAAA record, so a CNAME add one extra lookup per hop.

- **CORS (Cross-Origin Resource Sharing)**: An HTTP mechanism that lets servers declare which origins are allowed to read their responses from browser JavaScript. Without a permissive CORS header, the browser blocks cross-origin reads even though the request was made.

- **Cache-Control**: An HTTP header (used on both requests and responses) that carries caching directives as comma-separated tokens such as `max-age`, `no-cache`, `no-store`, `private`, and `immutable`. It supersedes the older `Expires` header.

- **Accept**: See definition above (listed again here to preserve alphabetical flow — defined under A).

- **Age header**: See definition above.

- **cache**: A store that saves a copy of a response so it can be served without re-fetching from the origin. Caches exist in browsers, forward proxies, CDN edge nodes, and sometimes within servers themselves.

- **cache busting**: The practice of changing a resource's URL (usually by embedding a content hash in the filename) whenever its content changes, forcing clients and caches to fetch the new version rather than serving a stale one.

- **cache hit**: A cache lookup that finds a fresh, usable stored response. The request is satisfied from the cache without going to the origin server.

- **cache key**: The lookup key used to find a stored response in a cache, by default the request URL. The `Vary` header extends the cache key to include request headers such as `Accept-Encoding`, so different compressed variants are stored separately.

- **cache miss**: A cache lookup that finds no stored response, or finds one that is stale. The cache must forward the request to the origin or the next cache tier.

- **certificate**: A document that binds a public key to an identity (typically a domain name), signed by a certificate authority. Browsers verify the signature to confirm the server's public key is legitimate before trusting it for key exchange.

- **certificate authority (CA)**: An organization trusted by operating systems and browsers to issue and sign certificates. Its signature on a certificate vouches that the named entity controls the domain.

- **certificate chain**: The ordered sequence of certificates from the server's leaf certificate up through one or more intermediates to a root CA. Browsers walk this chain verifying each signature until they reach a root they already trust.

- **cipher suite**: A named combination of algorithms — key exchange, authentication, symmetric cipher, and message authentication code — that TLS uses for a connection. Both sides advertise their supported suites and agree on one during the handshake.

- **client**: Any software that initiates a request and consumes a response. In web contexts the client is usually a browser, but it can be a mobile app, a CLI tool like curl, or another server making an API call.

- **CNAME**: See above.

- **cold load**: A page load where nothing is cached — the browser must resolve DNS, open a new TCP+TLS connection, and fetch every resource fresh from the origin. Cold loads reveal worst-case latency.

- **composite**: The final stage of the rendering pipeline where the browser draws painted layers to the screen, potentially using the GPU to combine them efficiently. Animating properties that only affect compositing (like `transform` and `opacity`) avoids triggering layout and paint.

- **compositor**: The browser component responsible for combining layers into the final frame. Running on the GPU thread, it can animate certain properties independently of the main thread, enabling smooth 60fps animations even when JavaScript is busy.

- **conditional request**: An HTTP request that carries a validator (ETag or Last-Modified) asking the server "has this resource changed since I last saw it?" If not, the server replies 304 Not Modified with no body, saving bandwidth.

- **confidentiality**: The property that only the intended parties can read the data. TLS achieves this by encrypting the HTTP exchange with a symmetric session key established during the handshake.

- **congestion control**: The TCP mechanism that limits how much data is in flight based on inferred network capacity. When packet loss is detected, TCP reduces its sending rate to avoid overwhelming the network further.

- **connection ID**: In QUIC, a client-chosen identifier that labels a connection independently of the underlying IP address and port. Because QUIC uses connection IDs, a connection survives a network change (e.g., Wi-Fi to cellular) without a new handshake.

- **connection migration**: A QUIC feature where a connection survives a change in the client's IP address or network interface by matching on the connection ID rather than the four-tuple. HTTP/3 connections can stay alive as a device roams between networks.

- **content hash**: A short digest (typically SHA-256 truncated) of a file's contents, embedded in its filename or URL. The URL changes exactly when the content changes, making cache busting precise and allowing very long max-age values.

- **Content-Type**: An HTTP header that declares the media type (MIME type) of the message body, e.g., `Content-Type: application/json; charset=utf-8`. Browsers use it to decide how to parse and render the response.

- **cookie**: A small piece of text the server sends to the browser via `Set-Cookie` and the browser echoes back on subsequent requests via the `Cookie` header. Cookies are the primary mechanism for maintaining session state across otherwise stateless HTTP exchanges.

- **CSSOM (CSS Object Model)**: The browser's tree representation of parsed CSS rules, analogous to the DOM for HTML. The browser cannot render until both the DOM and CSSOM are ready, because styles must be resolved to determine each element's final appearance.

- **curl**: A command-line tool for making HTTP (and other protocol) requests. It is an essential debugging instrument for isolating whether a problem is in the browser or in the server/network stack.

- **DELETE**: An HTTP method that requests the server to remove the identified resource. It is idempotent — sending it multiple times has the same effect as sending it once — but not safe because it changes server state.

- **DNS (Domain Name System)**: The distributed, hierarchical database that translates human-readable hostnames (e.g., `www.example.com`) into IP addresses. Without DNS, clients would need to know the IP address of every server they want to reach.

- **DOM (Document Object Model)**: The browser's tree representation of parsed HTML, where each element is a node. JavaScript reads and modifies the DOM; changes to the DOM can trigger layout recalculations, paints, and compositing.

- **defer attribute**: An HTML attribute on a `<script>` tag that downloads the script in parallel with parsing but delays execution until the HTML is fully parsed. Multiple deferred scripts execute in document order, making them safe for scripts that depend on the DOM.

- **dig**: A command-line DNS lookup tool. It lets you query any resolver for any record type and shows the full response including TTL values, making it the primary instrument for diagnosing DNS problems.

- **distributed tracing**: A technique for following a single request across multiple services by attaching a trace ID and propagating it through every call. It produces a timeline of spans that reveals which service or hop added latency.

- **domain sharding**: The old HTTP/1.1 workaround of splitting resources across multiple hostnames (e.g., `img1.example.com`, `img2.example.com`) so browsers open more parallel connections. Harmful under HTTP/2 because it defeats multiplexing and multiplies TLS handshakes.

- **ETag**: An opaque string the server assigns to a specific version of a resource, sent in the `ETag` response header. Clients send it back in `If-None-Match` on subsequent requests; if the resource hasn't changed, the server replies 304 without resending the body.

- **Encrypted Client Hello (ECH)**: A TLS extension that encrypts the initial Client Hello message, including the SNI field, using a public key published by the server in DNS. It closes the privacy gap where SNI leaks the target hostname to passive observers.

- **Expires**: An older HTTP response header specifying a fixed date/time after which the response is stale. `Cache-Control: max-age` supersedes it; if both are present, `Cache-Control` wins.

- **FIN**: A TCP flag signaling that the sender has finished sending data and wishes to close the connection. A graceful TCP teardown requires FIN segments in both directions, each acknowledged.

- **fetchpriority**: An HTML attribute (and the underlying Fetch Priority API) that lets developers hint to the browser whether a resource is high or low priority. Setting `fetchpriority="high"` on the LCP image, for example, tells the browser to fetch it before lower-priority resources.

- **first contentful paint (FCP)**: A browser performance metric marking the moment the browser renders the first piece of DOM content — text, image, or canvas — to the screen. It indicates that the page is no longer a blank slate.

- **flow control**: TCP's mechanism for preventing a fast sender from overwhelming a slow receiver. The receiver advertises a window size telling the sender how much buffer space it has available; the sender limits in-flight data to that window.

- **forward secrecy**: A property of a key exchange where compromise of the server's long-term private key does not compromise past session keys. Achieved by generating a fresh ephemeral key pair for each connection and discarding it after the session ends.

- **four-tuple**: The combination of source IP, source port, destination IP, and destination port that uniquely identifies a TCP connection. Two connections between the same hosts use different four-tuples.

- **fragment**: The part of a URL after the `#` character, e.g., `#section-2`. It is processed entirely by the browser and never sent to the server; it tells the browser to scroll to or focus a named anchor within the page.

- **freshness**: The state of a cached response that has not yet reached its expiration time (as determined by `max-age` or `Expires`). A fresh response can be served directly from cache without contacting the origin.

- **GET**: The HTTP method for retrieving a resource. It is both safe (no server-side side effects intended) and idempotent (repeating it produces the same result). GET requests may be cached; request bodies on GET are not standard.

- **GPU**: The graphics processing unit. Browsers use it during the composite stage to blend layers and animate transforms or opacity efficiently, keeping animations off the main CPU thread.

- **HEAD**: An HTTP method identical to GET but without a response body. Useful for checking whether a resource exists, reading its headers, or verifying cache freshness without downloading the full content.

- **HPACK**: The header compression scheme used in HTTP/2. It maintains a shared dynamic table of previously seen headers on each side of the connection, so repeated headers (like `Cookie` or `User-Agent`) can be sent as small index references instead of full strings.

- **HEAD-of-line blocking**: A situation where one slow or stuck item prevents all subsequent items from being processed. HTTP/1.1 suffers HOL blocking at the request layer (one response must complete before the next); HTTP/2 fixes that at the HTTP layer but TCP still has HOL blocking at the byte-stream layer; QUIC eliminates it entirely.

- **HTTP (HyperText Transfer Protocol)**: The application-layer request/response protocol that browsers and servers use to exchange web resources. It defines methods, status codes, headers, and message framing; it runs over TCP (HTTP/1.1 and HTTP/2) or QUIC (HTTP/3).

- **HTTP/1.1**: The version of HTTP standardized in 1997 and still widely supported. It introduced persistent connections (keep-alive) but sends requests and responses serially on each connection, leading to HOL blocking and the need for multiple parallel connections.

- **HTTP/2**: The 2015 revision of HTTP that adds binary framing, multiplexing of multiple streams over a single TLS connection, header compression via HPACK, and optional server push. It eliminates HTTP-layer HOL blocking but retains TCP-layer HOL blocking.

- **HTTP/3**: The version of HTTP that runs over QUIC instead of TCP. It retains HTTP/2 multiplexing semantics but eliminates TCP-layer HOL blocking because each QUIC stream is independent. Header compression uses QPACK instead of HPACK.

- **HttpOnly**: A cookie attribute that forbids JavaScript from reading the cookie via `document.cookie`. It mitigates cross-site scripting attacks that attempt to steal session cookies.

- **Host header**: An HTTP/1.1 required request header that names the target domain, e.g., `Host: www.example.com`. It allows a single IP address to serve multiple virtual hosts; servers route requests to the correct site based on this header.

- **hypothesis-driven debugging**: A debugging methodology where you form a falsifiable hypothesis about the cause of a problem, design the minimal test that would refute it, observe the result, and revise. It prevents random thrashing and generates evidence even when a hypothesis is wrong.

- **If-Modified-Since**: An HTTP request header that carries a date, asking the server to return the resource only if it has been modified since that date. Used in conditional requests when the client cached the original `Last-Modified` date.

- **If-None-Match**: An HTTP request header that carries an ETag value, asking the server to return the resource only if its current ETag is different from the supplied value. The server replies 304 Not Modified if the ETag still matches.

- **immutable**: A `Cache-Control` directive indicating that the response will never change during its freshness lifetime and the browser should never send conditional revalidation requests for it. Typically paired with a long `max-age` and content-addressed URLs.

- **integrity**: The property that data has not been tampered with in transit. TLS uses a message authentication code on every record so that any alteration of ciphertext is detected and the connection is torn down.

- **internet layer**: The network stack layer responsible for routing packets across networks. The Internet Protocol (IP) lives here; it provides best-effort, per-packet delivery with no ordering or reliability guarantees.

- **invalidation**: The act of marking a cached entry as stale or removing it before its natural expiration. Difficult to do correctly with distributed CDNs; content-hash URLs sidestep the need for active invalidation.

- **jank**: Visible stuttering or frame drops caused by long tasks on the browser's main thread blocking layout, paint, or composite from completing within a 16ms frame budget (at 60fps). Caused by heavy JavaScript, forced reflows, or large layout shifts.

- **keep-alive**: The HTTP/1.1 default behavior of reusing a TCP connection for multiple request/response cycles rather than closing and reopening it each time. Saves the latency of repeated TCP and TLS handshakes.

- **key exchange**: The phase of the TLS handshake where client and server agree on a shared symmetric session key without ever transmitting that key in the clear. Modern TLS uses Diffie-Hellman-based ephemeral key exchange.

- **largest contentful paint (LCP)**: A Core Web Vital metric marking the render time of the largest image or text block visible in the viewport. It closely correlates with the user's perception of when the page's main content is usable.

- **Last-Modified**: An HTTP response header giving the date/time the resource was last changed on the server. Clients use this in `If-Modified-Since` conditional requests to avoid re-downloading unchanged resources.

- **layer**: An abstraction boundary in a network stack that provides a defined service to the layer above and uses only the service of the layer below. Layers let each concern (routing, reliability, encryption, application semantics) be reasoned about independently.

- **layout**: The phase of the rendering pipeline where the browser computes the size and position of every element in the render tree. Triggered by DOM or style changes that affect geometry; also called reflow. Expensive because it may cascade through the entire document.

- **layout shift**: An unexpected movement of visible content caused by a resource (image, font, ad) loading and pushing existing elements around. Measured by the Cumulative Layout Shift (CLS) Core Web Vital.

- **leaf certificate**: The certificate presented directly by the server. It contains the server's public key and the domain name(s) it covers; it is signed by an intermediate CA rather than a root CA to limit the blast radius of a compromise.

- **link layer**: The lowest layer of the TCP/IP model, responsible for transmitting frames on a single physical or logical network segment (e.g., Ethernet, Wi-Fi). It handles MAC addressing and physical transmission; it does not route across network boundaries.

- **Location header**: An HTTP response header specifying the URL to redirect to, sent with 3xx status codes. Also used in 201 Created responses to point to the newly created resource.

- **MX record**: A DNS record specifying the mail server(s) responsible for accepting email for a domain. It is not used in normal web request flows but is often present in TXT-record debugging contexts.

- **NS record**: A DNS record delegating a zone to authoritative name servers. When the root servers know about `example.com`, they respond with NS records pointing to the name servers that hold the zone's detailed records.

- **TXT record**: A DNS record storing arbitrary text. Widely used for domain ownership verification, SPF/DKIM email authentication, and other out-of-band metadata about a domain.

- **TTL (Time To Live)**: A field on DNS records specifying how many seconds a resolver may cache the answer before it must ask again. Short TTLs (minutes) allow faster propagation of changes; long TTLs (hours/days) reduce resolver load.

- **max-age**: A `Cache-Control` directive specifying, in seconds, how long a response is fresh and may be served from cache without revalidation. `max-age=31536000` (one year) combined with a content hash is the canonical strategy for immutable assets.

- **method**: The verb in an HTTP request line that declares the intended operation — GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, etc. The choice of method conveys semantics (safe? idempotent?) that clients, servers, and intermediaries rely on.

- **multiplexing**: Interleaving frames from multiple independent HTTP streams over a single connection. HTTP/2 and HTTP/3 both multiplex; HTTP/1.1 does not, requiring multiple parallel connections to achieve concurrency.

- **network panel**: The browser DevTools tab showing every request made during a page load — URL, method, status, size, timing waterfall, headers, and response body. It is the primary instrument for diagnosing loading performance and HTTP problems.

- **negative caching**: A resolver's temporary storage of "this name does not exist" (NXDOMAIN) answers. Without it, queries for non-existent names would hammer authoritative servers; with it, the resolver answers from cache for the record's TTL.

- **no-cache**: A `Cache-Control` directive instructing caches to revalidate with the origin before serving a stored response. Confusingly named — it does not prohibit caching; it only prohibits serving without revalidation.

- **no-store**: A `Cache-Control` directive prohibiting any caching of the response whatsoever. Used for highly sensitive responses (e.g., banking pages) where even a validated cache hit is unacceptable.

- **observability**: The degree to which you can infer the internal state of a system from its external outputs — logs, metrics, and traces. A highly observable system makes failures diagnosable without deploying new instrumentation.

- **OPTIONS**: An HTTP method used to ask the server which methods and headers it accepts on a resource. Browsers send a preflight OPTIONS request before cross-origin requests with custom headers to check CORS permissions.

- **OSI model**: The seven-layer Open Systems Interconnection reference model (Physical, Data Link, Network, Transport, Session, Presentation, Application). Broader than the TCP/IP model; useful as a conceptual vocabulary even though most real implementations follow the four-layer TCP/IP stack.

- **origin**: The combination of scheme, host, and port that defines the security boundary in web browsers (e.g., `https://example.com:443`). Two URLs share an origin only if all three components match; the same-origin policy restricts cross-origin access.

- **PATCH**: An HTTP method for applying a partial update to a resource. Unlike PUT (which replaces the entire representation), PATCH sends only the delta. It is neither safe nor guaranteed idempotent.

- **POST**: An HTTP method for submitting data to the server, typically to create a resource or trigger an action. It is neither safe nor idempotent — sending the same POST twice may create two resources or trigger the action twice.

- **PUT**: An HTTP method for replacing a resource with the supplied representation. It is idempotent — sending the same PUT multiple times produces the same server state — but not safe because it modifies server state.

- **paint**: The phase of the rendering pipeline where the browser fills in pixels — drawing text, colors, images, borders, and shadows. A repaint occurs when visual properties change without affecting layout (e.g., color, background).

- **parser**: The browser component that reads raw HTML bytes and constructs the DOM tree. HTML parsing is incremental and error-tolerant; encountering a synchronous `<script>` tag pauses the parser until the script executes.

- **parser-blocking**: A resource (typically a synchronous `<script>`) that halts the HTML parser until it is fully downloaded and executed. Every millisecond of parser blocking delays everything that appears later in the document.

- **path**: The hierarchical part of a URL that identifies a specific resource on the server, e.g., `/articles/42`. Servers route requests to handlers based on the path; by itself it carries no semantic meaning the protocol enforces.

- **payload**: The data being carried inside a protocol message, as distinct from the headers or framing that describes it. An HTTP response body is the payload; the status line and headers are metadata.

- **performance panel**: The browser DevTools tab that records a detailed timeline of CPU activity, rendering pipeline stages, and frame rate during a page interaction. Essential for diagnosing jank and identifying long tasks blocking the main thread.

- **pipelining**: An HTTP/1.1 technique for sending multiple requests on one connection without waiting for each response. Rarely deployed in practice because proxy support was unreliable and HOL blocking at the response level made it fragile.

- **port**: A 16-bit number (0–65535) that identifies a specific service on a host. HTTP defaults to port 80; HTTPS defaults to port 443. The four-tuple uses source and destination ports to distinguish multiple simultaneous connections to the same server.

- **preconnect**: An HTML `<link rel="preconnect">` hint asking the browser to open a DNS+TCP+TLS connection to an origin early, before the resource that needs it is discovered in the main document. Useful for critical third-party origins.

- **preload**: An HTML `<link rel="preload">` directive telling the browser to fetch a specific resource at high priority even before the parser reaches the element that would normally trigger the fetch. Commonly used for LCP images and critical fonts.

- **preload scanner**: A secondary browser parsing thread that scans HTML ahead of the main parser to discover subresources — images, scripts, stylesheets — and begin fetching them early, reducing the cost of parser-blocking scripts.

- **private**: A `Cache-Control` directive restricting storage to the end-user's browser cache. Shared caches (CDNs, proxies) must not store a `private` response.

- **propagation**: The process by which a DNS change becomes visible worldwide as cached records in resolvers expire and fresh lookups return the new value. Propagation is not instantaneous; it is bounded by the TTL of the changed records.

- **proxy cache**: A cache operated by an intermediary — a corporate proxy, an ISP, or a CDN edge node — that stores responses on behalf of multiple users. Also called a shared cache.

- **public**: A `Cache-Control` directive explicitly allowing shared caches (CDNs, proxies) to store the response, even if it would otherwise be considered non-cacheable (e.g., because the request had an `Authorization` header).

- **QUIC**: A transport protocol built on UDP, developed by Google and standardized by the IETF, that underlies HTTP/3. QUIC bakes in TLS 1.3, supports independent streams (eliminating TCP-layer HOL blocking), and enables connection migration via connection IDs.

- **QPACK**: The header compression scheme for HTTP/3 over QUIC, analogous to HTTP/2's HPACK. It handles QUIC's out-of-order stream delivery by encoding headers in ways that avoid creating cross-stream dependencies.

- **RST**: A TCP flag meaning "reset the connection immediately." Sent when one side encounters an error or receives a segment that makes no sense in the current connection state; the connection is torn down without a graceful FIN exchange.

- **render tree**: The combined output of the DOM and CSSOM, containing only the visible elements with their computed styles. The render tree is the input to the layout stage; hidden elements (`display:none`) are excluded.

- **render-blocking**: A resource that must be fully downloaded and processed before the browser can render anything below it in the page. Stylesheets are render-blocking by default; synchronous scripts are both parser-blocking and render-blocking.

- **reflow**: See layout. The term "reflow" is often used specifically for the re-layout triggered by JavaScript reading geometry properties (like `offsetWidth`) after a DOM change, forcing the browser to finish pending layout work synchronously.

- **redirect**: An HTTP response with a 3xx status code instructing the client to re-issue the request to the URL in the `Location` header. Permanent (301/308) redirects are cached; temporary (302/307) redirects are not.

- **request**: A message sent from a client to a server asking for an action on a resource. An HTTP request consists of a method, a target URL, HTTP version, headers, and an optional body.

- **request ID**: A unique identifier (often a UUID) attached to a request and propagated through every log line, service call, and trace span related to that request. It is the primary tool for correlating events across a distributed system.

- **resolver**: A DNS server that performs lookups on behalf of clients. The stub resolver in the OS contacts a recursive resolver, which does the full iterative DNS walk if the answer is not cached.

- **resource**: Any addressable thing on the web — an HTML document, image, JSON API response, font file, or video segment. A URL identifies a resource; a representation of that resource is what the server actually sends.

- **resource priority**: The browser's internal ordering of how urgently each discovered resource should be fetched. Priority is influenced by resource type, position in the document, `fetchpriority` hints, and whether the resource is render-blocking.

- **response**: A message sent from a server back to a client in reply to a request. An HTTP response consists of a status line (version + status code + reason phrase), headers, and an optional body.

- **revalidation**: The process of asking the origin server whether a cached response is still current, using a conditional request. If the server confirms the content is unchanged (304), the cache refreshes the entry's freshness without re-downloading the body.

- **root CA**: A certificate authority whose certificate is self-signed and embedded directly in operating systems and browsers as an unconditional trust anchor. The entire certificate chain ultimately terminates at a root CA.

- **root server**: The DNS servers at the top of the hierarchy that know which name servers are authoritative for each top-level domain. There are thirteen sets of root server addresses (A through M), operated by various organizations and widely anycast.

- **round-trip time (RTT)**: The elapsed time for a message to travel from sender to receiver and for the acknowledgement to return. RTT governs how long sequential network operations take; each TLS or TCP handshake step costs at least one RTT.

- **runbook**: A documented procedure for operating, diagnosing, or recovering a system. A good runbook lists the metrics to check, the commands to run, and the escalation path so that an on-call engineer who has never seen the failure can resolve it.

- **SYN**: The TCP flag used to initiate a connection. The client sends a SYN; the server replies SYN-ACK; the client confirms with ACK. This three-way handshake establishes sequence numbers before any data is exchanged.

- **SYN-ACK**: The TCP segment sent by the server in response to a SYN, simultaneously acknowledging the client's sequence number and advertising the server's own initial sequence number. It represents the server's half-open connection state.

- **SAN (Subject Alternative Name)**: A certificate extension listing all the hostnames and IP addresses the certificate is valid for. Modern TLS relies on SANs rather than the older Common Name field; a single certificate can cover many domains.

- **SNI (Server Name Indication)**: A TLS extension where the client includes the target hostname in its unencrypted Client Hello. This allows a server hosting multiple TLS-enabled virtual hosts to select the correct certificate before the handshake is complete.

- **SSL**: The predecessor to TLS; all versions are now considered insecure and deprecated. The term "SSL" persists colloquially (e.g., "SSL certificate", "SSL termination") even though modern deployments exclusively use TLS.

- **SameSite**: A cookie attribute controlling when the browser includes a cookie on cross-site requests. `Strict` omits it entirely; `Lax` allows it on top-level navigations; `None` (combined with `Secure`) allows it on all cross-site requests.

- **Secure attribute**: A cookie attribute that instructs the browser to include the cookie only on HTTPS requests, preventing it from being sent in plaintext over HTTP connections.

- **Set-Cookie**: The HTTP response header the server uses to create or update a cookie in the browser. It includes the cookie name, value, and optional attributes such as `Max-Age`, `Domain`, `Path`, `Secure`, `HttpOnly`, and `SameSite`.

- **TCP (Transmission Control Protocol)**: The transport-layer protocol that provides a reliable, ordered, error-checked byte stream between two endpoints. HTTP/1.1 and HTTP/2 run over TCP; TCP's reliability mechanisms introduce latency that QUIC was designed to reduce.

- **TCP/IP model**: The four-layer model (Link, Internet, Transport, Application) that describes how internet protocols are structured in practice. More concise than the OSI model and a closer match to how TCP/IP implementations actually work.

- **TLD (Top-Level Domain)**: The rightmost label in a domain name, such as `.com`, `.org`, `.uk`, or `.io`. TLD registries delegate second-level domains (e.g., `example.com`) to their registrants.

- **TLS (Transport Layer Security)**: The cryptographic protocol that runs beneath HTTP to provide confidentiality, integrity, and authentication. A TLS handshake establishes a shared session key and verifies the server's certificate before any HTTP bytes are exchanged.

- **TLS termination**: The act of decrypting an incoming TLS connection at an intermediate server (load balancer, CDN edge, or reverse proxy) rather than at the origin. Traffic from the termination point to the origin may travel over a separate, potentially unencrypted connection.

- **tokenizer**: The first stage of the HTML parser, which reads raw bytes and emits a stream of typed tokens (start tags, end tags, text, comments). The tree builder then consumes these tokens to build the DOM.

- **transport layer**: The network stack layer that provides end-to-end data transfer between processes. TCP (reliable, ordered) and UDP (unreliable, unordered) are the two main transport protocols; QUIC sits at this layer over UDP.

- **trust store**: The set of root CA certificates that an operating system or browser considers inherently trustworthy. Any certificate chain that terminates at a root in the trust store is considered valid.

- **UDP (User Datagram Protocol)**: A minimal transport-layer protocol providing connectionless, unordered, unreliable datagram delivery. It has no handshake, no ordering guarantees, and no retransmission — but its simplicity makes it faster and more flexible as a foundation for protocols like QUIC.

- **URL (Uniform Resource Locator)**: The complete address of a resource, combining scheme, host, optional port, path, optional query string, and optional fragment (e.g., `https://example.com:443/articles/42?tab=comments#reply-7`). Each component carries distinct meaning for resolution and routing.

- **Vary**: An HTTP response header listing the request headers that must be included in the cache key for this response. `Vary: Accept-Encoding` tells caches to store separate entries for gzip-compressed and uncompressed variants of the same URL.

- **cache key**: See above.

- **validation**: The process of checking with the origin server whether a cached response is still current. See conditional request and revalidation.

- **warm load**: A page load where some or all resources are already in the browser cache. Warm loads reveal the best-case experience for returning users and test how effectively cache headers are set.

- **waterfall**: A chart in DevTools showing each request as a horizontal bar positioned on a time axis, with color-coded segments for DNS, TCP, TLS, waiting (TTFB), and download. A waterfall immediately reveals sequential dependencies, slow TTFB, and large payloads.

- **window**: In TCP flow control, the number of bytes a receiver is willing to accept without an acknowledgement. In congestion control, the congestion window limits how much data the sender injects into the network. Both constrain throughput independently.

- **zone**: A contiguous portion of the DNS namespace administered by a single set of authoritative name servers. The zone for `example.com` contains all the records for that domain and any subdomains that haven't been delegated to child zones.

- **acknowledgement number**: A TCP field indicating the next byte the receiver expects. Receiving an acknowledgement number of N confirms that all bytes up to N-1 have been delivered, allowing the sender to retire those bytes from its retransmit buffer.

- **edge**: In CDN terminology, an edge server (or PoP — point of presence) is a geographically distributed cache node located close to end users. Serving from the edge reduces latency by avoiding a round trip back to the origin data center.

- **encapsulation**: The practice of each network layer wrapping the layer above's data in its own header (and sometimes trailer). An HTTP request becomes a TCP segment, which becomes an IP packet, which becomes an Ethernet frame — each layer's header is stripped by the peer layer on the receiving side.

- **host**: The domain name (or IP address) component of a URL identifying the server. The browser uses the host for DNS resolution and TLS SNI; the `Host` request header echoes it to the server for virtual-host routing.

- **intermediate certificate**: A CA certificate that sits between the root CA and the server's leaf certificate in the certificate chain. Intermediate CAs let root CAs stay offline and air-gapped; the server is responsible for sending its intermediates during the TLS handshake.

- **port**: See above (listed again to ensure coverage of the URL component meaning — the port in a URL is the numeric suffix after the host, e.g., `:8080`).

- **query string**: The part of a URL beginning with `?`, carrying key-value parameters, e.g., `?page=2&sort=date`. The server parses these to filter or parameterize the response; they are included in the cache key by default.

- **root cause**: The fundamental condition that, if remedied, would prevent a failure from recurring. Distinguishing the root cause from proximate symptoms — the immediate trigger — is the goal of post-incident analysis.

- **same-origin policy**: The browser security rule that restricts JavaScript from reading responses from a different origin than the one that served the script. It prevents malicious pages from silently reading a user's authenticated data on other sites.

- **scheme**: The first component of a URL specifying the protocol, e.g., `https` or `http`. The scheme determines the default port (443 for https, 80 for http) and whether the connection is encrypted.

- **segment**: The unit of data at the TCP layer — a chunk of the byte stream wrapped in a TCP header with sequence numbers, flags, and window information. TCP segments are encapsulated inside IP packets.

- **sequence number**: A TCP field numbering the first byte of data in the segment within the byte stream. Sequence numbers let the receiver reassemble segments in order and detect retransmissions; they are initialized to a random value during the handshake to prevent certain attacks.

- **server**: A process that listens for incoming connections and returns responses. In web contexts, a server typically means an HTTP server (Apache, Nginx, a Node.js process), but any component that handles requests — a CDN edge, a load balancer, a microservice — is a server from its client's point of view.

- **server push**: An HTTP/2 feature allowing a server to preemptively send resources the client has not yet requested, anticipating that the client will need them. Rarely used in practice due to implementation complexity and browser deprecation of the feature in some clients.

- **session**: A stateful interaction between a client and server maintained across multiple HTTP request/response pairs. Because HTTP is stateless, sessions are typically implemented via a session ID stored in a cookie.

- **session resumption**: A TLS mechanism for reconnecting to a server without a full handshake. TLS 1.3 uses pre-shared key (PSK) resumption, where a session ticket from the prior handshake lets the client and server derive a new session key in fewer round trips.

- **shared cache**: A cache — CDN edge node, corporate proxy — shared by multiple users. Only responses marked `public` (or implicitly cacheable) should be stored in a shared cache to avoid serving one user's private response to another.

- **socket**: An operating system abstraction for a network endpoint. A TCP socket is identified by a four-tuple; applications read from and write to a socket as if it were a file descriptor.

- **stateless**: The HTTP property that each request is self-contained; the server retains no memory of prior requests by default. State is layered on top via cookies, tokens, or URL parameters.

- **status code**: The three-digit number in an HTTP response indicating the outcome of the request. The hundreds digit groups codes: 1xx informational, 2xx success, 3xx redirect, 4xx client error, 5xx server error.

- **stream**: In HTTP/2 and HTTP/3, a virtual, bidirectional channel multiplexed over a single connection. Each request/response pair occupies one stream; streams are independent so a stalled stream does not block others (at the HTTP layer).

- **sub-resource**: Any resource fetched as a consequence of loading a primary resource. When a browser loads an HTML document, it then fetches the stylesheets, scripts, images, fonts, and other assets referenced within — those are sub-resources.

- **symmetric encryption**: Encryption where the same key is used to encrypt and decrypt. TLS uses symmetric encryption (e.g., AES-GCM) for the bulk of data transfer because it is orders of magnitude faster than asymmetric encryption; the asymmetric handshake only establishes the shared symmetric key.

- **time to first byte (TTFB)**: The elapsed time from the start of a request until the first byte of the response is received by the client. It captures server processing time plus network round-trip time and is a foundational diagnostic signal for backend performance.
