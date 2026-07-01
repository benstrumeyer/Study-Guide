---
tags: [iis, windows, web-server, concepts-ladder]
---

# IIS — Internet Information Services: The Concepts Ladder

IIS is Microsoft's web server that ships as a Windows role. It sits between the network and your application code, accepting HTTP/HTTPS connections, enforcing policy, and handing requests to the right handler. Learning IIS well means understanding three things at once: the object model (sites, apps, pools), the request pipeline (the chain of modules that process every request), and the configuration system (hierarchical XML files that control both). The rungs below take you from first install to production hardening in order — each one assumes the previous.

---

## Rung 1 — [Beginner] What IIS Actually Is, and Your First Hosted Site

**Cluster:** The role of a web server; IIS as a Windows feature/role; the IIS Manager (inetmgr) GUI; the three core objects you will live in — Site, Application, Application Pool; the physical-path-to-URL mapping; how a request reaches content under wwwroot; HTTP vs HTTPS at a glance.

IIS is a Windows Server Role (and an optional Windows feature on desktop) that you enable through Server Manager or the Windows Features dialog. Once installed, the IIS Manager snap-in (`inetmgr`) gives you a GUI that organises everything into three core objects: a **Site** (a hostname/port binding plus a root path), an **Application** (a unit of code with its own root and pool), and an **Application Pool** (an isolated worker process that actually runs things). When a browser sends a request, HTTP.sys — a kernel-mode driver — catches it, matches the binding, and dispatches to the right worker process, which finds the file under the physical path you configured. HTTPS works the same way but adds a TLS handshake before any HTTP bytes flow; you will configure that properly in Rung 7.

**Handle:** Install the IIS role/feature on a Windows machine, create one new site bound to a port, point it at a folder of static files, browse to it from another machine on the network, and explain out loud the path a request took from browser to file.

---

## Rung 2 — [Beginner] Sites, Applications, Virtual Directories, and the Containment Tree

**Cluster:** The hierarchy: server → sites → applications → virtual directories; the difference between an application (its own root, its own pool) and a virtual directory (just a path alias); how URL segments map onto the tree; default documents; multiple apps under one site; why nesting apps changes behavior.

The IIS object model is a strict tree: the server contains **Sites**, each Site contains one or more **Applications** (the root application `/` is mandatory), and each Application can have **Virtual Directories** hanging off it. A virtual directory is nothing more than a URL-to-filesystem alias — it does not get its own application pool and it inherits the application settings of its parent. An application, by contrast, is a true isolation boundary: it gets its own pool, its own configuration scope, and its own `web.config` root. When IIS resolves a URL it walks the tree longest-match-first, so `/app2/foo` hits the `/app2` application before the root application. Default documents let you serve `index.html` when no filename is specified.

**Handle:** Build one site that contains a root app plus a child application at `/app2` (in a different pool) and a virtual directory at `/shared` pointing to a folder outside the site root; demonstrate that each responds correctly and explain why `/app2` and `/shared` behave differently.

---

## Rung 3 — [Novice] Application Pools: Worker Processes, Identity, and Recycling

**Cluster:** The w3wp worker process and the pool that backs it; pool isolation as a fault and security boundary; pool identity (ApplicationPoolIdentity vs built-in vs custom domain accounts) and what it controls for file/resource access; idle timeout and on-demand start; recycling triggers (scheduled, memory-based, request-count, config changes) and the overlapped-recycle behavior; the practical cost of recycles to in-memory state.

Every Application Pool maps to one or more `w3wp.exe` worker processes. The pool is your primary fault isolation unit: a crash in one pool's worker does not tear down other pools. The pool **identity** is the Windows account under which `w3wp.exe` runs — `ApplicationPoolIdentity` is the modern default, creating a unique virtual account per pool that you grant NTFS rights to by name. You can also use built-in accounts (`NetworkService`, `LocalSystem`) or a real domain account when the app needs to authenticate to network resources like SQL Server or file shares. Pools recycle (restart their worker process) on a schedule, on memory thresholds, or on a request count; during an **overlapped recycle** the old and new workers briefly coexist so in-flight requests complete, but any in-memory state (caches, sessions, singleton objects) that was not externalised is lost. Idle timeout shuts down a pool's worker after a configured period of no traffic, causing a cold-start delay on the next request.

**Handle:** Create a dedicated pool for an app, set its identity to a custom account, grant that account NTFS rights to the content folder, then configure idle timeout and a recycle condition; observe w3wp start, stop on idle, and recycle, and articulate what each event does to running requests and cached state.

---

## Rung 4 — [Novice] Bindings, Host Headers, and How a Request Is Routed

**Cluster:** Binding tuples (protocol, IP, port, host header); name-based virtual hosting via Host header so many sites share one IP/port; how HTTP.sys terminates the connection in kernel mode and dispatches to the right worker process; the integrated request pipeline as an ordered series of events; modules and handlers as the units that do work; managed vs native modules.

A **binding** is the four-tuple `(protocol, IP address, port, host header)` that tells IIS which incoming connections belong to a site. By specifying a distinct `Host` header value (e.g., `site-a.example.com` vs `site-b.example.com`) on the same IP and port you get name-based virtual hosting — dozens of sites on a single IP. HTTP.sys receives the raw TCP connection in kernel mode, reads the Host header, matches it to a registered URL reservation, and forwards the request to the correct w3wp process. Inside that process the **integrated request pipeline** fires a sequence of named events (`BeginRequest`, `AuthenticateRequest`, `AuthorizeRequest`, `MapHandler`, `ExecuteHandler`, …, `EndRequest`); **modules** subscribe to these events and can inspect or modify the request/response at each stage, while a **handler** does the actual response work (e.g., the static file handler or the ASP.NET handler). Modules can be native (C++ code running in-process) or managed (.NET code), though managed modules require a managed pipeline mode pool.

**Handle:** Host two distinct sites on the same IP and port distinguished only by host header, verify each resolves correctly, then list the pipeline events a request passes through and name which module/handler is responsible for serving a static file versus a managed request.

---

## Rung 5 — [Intermediate] Modules, Handlers, and the Distributed Configuration Model

**Cluster:** `applicationHost.config` vs per-app `web.config` and configuration inheritance/locking; the `<system.webServer>` section; how handler mappings select code for a path/verb; adding, removing, and ordering modules; feature delegation (read-only vs read/write) for delegated administration; appcmd and configuration as text you can diff and source-control.

IIS configuration is hierarchical: `applicationHost.config` (in `%windir%\System32\inetsrv\config\`) is the server root, and each application can override it in its own `web.config`. Child config inherits parent values unless a section is **locked** (`allowOverride="false"`), in which case any attempt to override it in a child `web.config` produces a 500. The `<system.webServer>` section in `web.config` is where you add or remove modules, define handler mappings (path pattern + verb → handler class), set response headers, and more. Handler selection is longest-path/most-specific-verb first. `appcmd.exe` is the command-line interface to the same config model — it reads and writes the same XML files, making your configuration diffable and source-controllable. Feature delegation lets server admins decide which sections app owners may override, enforcing a least-authority model in shared hosting.

**Handle:** Using only `web.config` (no GUI), register a handler mapping and add/remove a module for one application, then demonstrate via `appcmd` that the change is exactly the config delta you expected; explain how a locked section at the server level would have blocked it.

---

## Rung 6 — [Intermediate] Hosting ASP.NET Core: the ASP.NET Core Module, In-Process vs Out-of-Process

**Cluster:** Why ASP.NET Core does not run like classic ASP.NET in the managed pipeline; the ASP.NET Core Module (ANCM) as the native shim; in-process hosting (Kestrel hosted inside w3wp, IIS as the request handler) vs out-of-process (IIS reverse-proxies to a separate Kestrel process); the No Managed Code pool setting; the Hosting Bundle and module installation; how publish output and `web.config` wire ANCM up; forwarded headers and the IIS-as-reverse-proxy concerns.

ASP.NET Core runs on Kestrel, its own cross-platform HTTP server — it does not plug into the classic IIS managed pipeline the way ASP.NET 4.x did. Instead, IIS uses the **ASP.NET Core Module (ANCM)**, a native IIS module installed by the .NET Hosting Bundle. In **in-process** mode ANCM hosts Kestrel inside `w3wp.exe` itself, so IIS remains the active listener and there is no second process or inter-process hop — this is generally the higher-performance option. In **out-of-process** mode ANCM starts a separate `dotnet.exe` Kestrel process and reverse-proxies requests to it over loopback, which means IIS adds latency but the app process is fully independent. Either way the Application Pool must be set to **No Managed Code** (there is no classic managed runtime in the pool). The published `web.config` generated by `dotnet publish` contains the ANCM `<aspNetCore>` element that wires everything together. When running out-of-process, the app sees IIS's address as the client, so you must configure Forwarded Headers middleware to recover the real client IP and scheme.

**Handle:** Publish one ASP.NET Core app and host it both in-process and out-of-process, confirm which process is actually serving requests in each mode, set the pool to No Managed Code, and explain the tradeoffs (performance, process model, port usage) you would weigh when choosing between them.

---

## Rung 7 — [Advanced] TLS, Certificates, SNI, and HTTPS the Right Way

**Cluster:** Server certificates and the certificate store; HTTPS bindings and the role of SNI for multiple TLS sites on one IP; the certificate chain, trust, and common "not trusted" failures; centralized certificate store for farms; HSTS and redirecting HTTP to HTTPS; controlling protocol versions and cipher suites at the OS level (Schannel) and why IIS inherits it; certificate rotation without downtime. (Treat exact protocol/cipher recommendations as time-sensitive — verify current guidance.)

IIS stores server certificates in the Windows certificate store (typically `Local Machine\Personal`) and references them by thumbprint in HTTPS bindings. Without **SNI (Server Name Indication)**, a server can only present one certificate per IP/port combination because TLS negotiation happens before the Host header is readable. SNI solves this: the client sends the target hostname in the TLS `ClientHello`, allowing IIS to select the right certificate per site — all on the same IP and port. Trust failures (the browser's padlock warning) almost always trace to a missing intermediate certificate in the chain, a mismatch between the certificate's Subject/SAN and the hostname, or an expired certificate. Protocol versions and cipher suites are governed by **Schannel**, the Windows TLS stack, not by IIS itself — you configure them in the registry or via tools like IIS Crypto; IIS simply inherits whatever Schannel allows. Always verify current recommended cipher suites and protocol versions against authoritative sources, as these evolve. HSTS (`Strict-Transport-Security`) instructs browsers to refuse plain HTTP for a domain for a set duration; set a short `max-age` initially and lengthen it once confident. Zero-downtime certificate rotation involves importing the new certificate, updating the binding to reference the new thumbprint, and then removing the old certificate — order matters.

**Handle:** Bind a certificate to an HTTPS site using SNI so it coexists with another TLS site on the same IP, force HTTP-to-HTTPS redirect with HSTS, then validate the deployed configuration with an external TLS scanner and explain every finding; describe your zero-downtime rotation procedure.

---

## Rung 8 — [Advanced] Authentication, Authorization, and URL Rewrite

**Cluster:** IIS authentication schemes — Anonymous, Basic, Windows (NTLM/Kerberos/Negotiate), client certificate mapping — and how the chosen scheme interacts with the app's own auth; the anonymous user identity and how it differs from pool identity; authorization rules and IP/domain restrictions; the URL Rewrite module — inbound rules, regex patterns, conditions, redirects vs rewrites; outbound rewriting; common patterns (canonical host, enforce HTTPS, reverse-proxy via ARR).

IIS authentication is a pipeline module that runs before your app code and sets `IIS_IUSR` (for anonymous requests) or a real Windows identity on the request context. **Windows Authentication** (Negotiate, offering NTLM as fallback or pure Kerberos) is the right choice for intranet apps where the client is domain-joined and can present a Kerberos ticket without prompting the user — the authenticated principal flows into your app as `HttpContext.User`. The **anonymous user** identity (defaulting to the built-in `IUSR` account) is distinct from the pool identity and controls file-system read access for unauthenticated requests. The **URL Rewrite** module adds regex-based inbound rule evaluation after authentication: a **redirect** sends the client a new URL (visible, round-trip), while a **rewrite** silently changes the URL the pipeline sees (transparent). Common patterns include canonicalising the `Host` header to strip or add `www`, enforcing HTTPS before auth runs, and reverse-proxying to a backend via the Application Request Routing (ARR) extension. The Kerberos delegation pitfall: if the app needs to impersonate the caller against a second back-end service, it requires constrained delegation configured in Active Directory — IIS alone cannot grant this.

**Handle:** Configure Windows Authentication on an intranet app and confirm the authenticated principal flows to the app, then author a URL Rewrite ruleset that canonicalises the host and path and redirects legacy URLs; explain when each request is redirected (client sees it) versus rewritten (transparent) and the Kerberos delegation pitfall.

---

## Rung 9 — [Expert] Logging, Diagnostics, and Failed Request Tracing

**Cluster:** W3C access logs (fields, where they go, log rotation, what to capture for forensics); HTTP.sys logging vs IIS logging; status and substatus codes (e.g. the families behind 401.x, 403.x, 500.x) and reading them diagnostically; Failed Request Tracing (FRET) rules to capture the full pipeline trace of a failing request; ETW/event-log signals; ANCM stdout and the diagnostic logs specific to ASP.NET Core hosting; correlating IIS logs with application logs.

IIS writes W3C-format access logs to disk by default, one file per site per period, recording fields like client IP, method, URI stem, query string, status code, substatus code, time-taken, and bytes sent/received. The **substatus code** is the most underused diagnostic field: `401.1` is credentials rejected, `401.2` is logon type not permitted, `403.14` is directory listing denied, `500.19` is a configuration error in `web.config` — each substatus points to a different root cause. **Failed Request Tracing (FRET)** is IIS's deep-dive mechanism: you define a rule (match on status range, URL pattern, or time-taken threshold) and IIS writes an XML trace capturing every pipeline event, the module that handled it, timing, and any error detail — it is the single most powerful tool for diagnosing mysterious failures that leave no application log. For ASP.NET Core, ANCM stdout logging and the ANCM internal diagnostic log (`enhancedDiagnosticEnabled`) capture startup failures before the Kestrel process is healthy. Correlating IIS logs with application logs usually requires a consistent request identifier (e.g., a correlation ID header) injected early in the pipeline.

**Handle:** Reproduce a failing request, then use status/substatus codes plus a targeted Failed Request Tracing rule to pinpoint exactly which pipeline stage or module caused it; for an ASP.NET Core app, capture and read ANCM startup diagnostics; produce a written root-cause from the evidence.

---

## Rung 10 — [Master] Performance, Hardening, and Production Architecture

**Cluster:** Output and kernel (HTTP.sys) caching, compression (static vs dynamic), and connection/keep-alive tuning; pool sizing, web gardens, and when concurrency helps or hurts; request limits, timeouts, and Dynamic IP Restriction / request filtering as DoS and abuse defenses; reducing attack surface (remove unused modules, server-header suppression, least-privilege pool identities, locked-down config); web farms with shared config and the Application Request Routing/load-balancing story; a defensible hardening baseline and a repeatable, source-controlled deployment of the whole configuration. (Keep specific limits/thresholds qualitative — verify against current docs and your workload.)

Performance work in IIS has two layers: caching and compression before the app is touched, and pool/process tuning to handle load efficiently. HTTP.sys **kernel-mode caching** serves responses entirely from kernel space for eligible requests, bypassing `w3wp.exe` entirely — the gain is substantial for static or rarely-changing content, but the eligibility rules (no auth, no query string by default, etc.) must be understood. **Static compression** is computed once and stored on disk; **dynamic compression** re-compresses on each request and has a CPU cost to weigh against bandwidth savings. Web gardens (multiple worker processes per pool) can increase throughput on multi-core machines but break any in-process shared state. Hardening means removing modules you do not use (each is attack surface), suppressing the `Server: Microsoft-IIS/x.x` response header, using the most restrictive pool identity that still works, and locking `applicationHost.config` sections against per-app override where appropriate. Request filtering and Dynamic IP Restrictions act as the first-line DoS defense at the IIS layer, blocking malformed requests, oversized bodies, and high-frequency callers before they hit application code. For web farms, IIS supports a **shared configuration** where `applicationHost.config` lives on a UNC share and all nodes read it — enabling coordinated config changes — paired with ARR for load balancing. The end goal of this rung is a configuration that is fully expressed as text files, checked into source control, and deployable identically to a second node with no manual steps.

**Handle:** Take a working app and produce a documented production baseline: enable appropriate caching/compression, set request-filtering and rate limits, strip unused modules and identifying headers, enforce least-privilege pool identity, and capture the entire configuration as text that can be redeployed identically to a second node in a farm; defend each choice as performance, availability, or security.
