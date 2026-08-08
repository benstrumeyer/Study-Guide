Iis. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/high-level-lesson.md)
5. [Iis Mental Model And First Site](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L01-iis-mental-model-and-first-site.md)
6. [Sites Apps Vdirs And The Tree](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L02-sites-apps-vdirs-and-the-tree.md)
7. [Application Pools Identity And Recycling](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L03-application-pools-identity-and-recycling.md)
8. [Bindings Host Headers And The Request Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L04-bindings-host-headers-and-the-request-pipeline.md)
9. [Modules Handlers And Configuration Model](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L05-modules-handlers-and-configuration-model.md)
10. [Hosting Aspnet Core Ancm In Out Of Process](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L06-hosting-aspnet-core-ancm-in-out-of-process.md)
11. [Tls Certificates Sni And Https Hardening](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L07-tls-certificates-sni-and-https-hardening.md)
12. [Authentication Authorization And Url Rewrite](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L08-authentication-authorization-and-url-rewrite.md)
13. [Logging Diagnostics And Failed Request Tracing](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L09-logging-diagnostics-and-failed-request-tracing.md)
14. [Performance Hardening And Production Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/lessons/L10-performance-hardening-and-production-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/iis/dictionary.md)


Part 1. Index.

IIS, Internet Information Services.
From "I hosted a site" to "I configure and harden IIS for production.NET workloads."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: iis mental model and first site
L02: sites apps vdirs and the tree
L03: application pools identity and recycling
L04: bindings host headers and the request pipeline
L05: modules handlers and configuration model
L06: hosting aspnet core ancm in out of process
L07: tls certificates sni and https hardening
L08: authentication authorization and url rewrite
L09: logging diagnostics and failed request tracing
L10: performance hardening and production architecture


Part 2. Rubric.

IIS, Internet Information Services: 1, 10 Self Assessment Rubric.

IIS is deceptively approachable at the surface, you can host a site in ten minutes, and genuinely deep once you get into pipeline internals, authentication stacks, TLS configuration, and hardened production deployments. This rubric is intentionally honest: most working.NET developers sit in the 4, 6 range, and reaching 8+ requires deliberate hands on time with failure scenarios and security configuration. Rate yourself on what you can do reliably, not what you have seen once.


Part 3. Concepts.

IIS, Internet Information Services: The Concepts Ladder.

IIS is Microsoft's web server that ships as a Windows role. It sits between the network and your application code, accepting HTTP/HTTPS connections, enforcing policy, and handing requests to the right handler. Learning IIS well means understanding three things at once: the object model (sites, apps, pools), the request pipeline (the chain of modules that process every request), and the configuration system (hierarchical XML files that control both). The rungs below take you from first install to production hardening in order, each one assumes the previous.

Rung 1, Beginner What IIS Actually Is, and Your First Hosted Site.

Cluster: The role of a web server; IIS as a Windows feature/role; the IIS Manager (inetmgr) GUI; the three core objects you will live in, Site, Application, Application Pool; the physical path to URL mapping; how a request reaches content under wwwroot; HTTP vs HTTPS at a glance.

IIS is a Windows Server Role (and an optional Windows feature on desktop) that you enable through Server Manager or the Windows Features dialog. Once installed, the IIS Manager snap in (inetmgr) gives you a GUI that organises everything into three core objects: a Site (a hostname/port binding plus a root path), an Application (a unit of code with its own root and pool), and an Application Pool (an isolated worker process that actually runs things). When a browser sends a request, HTTP.sys, a kernel mode driver, catches it, matches the binding, and dispatches to the right worker process, which finds the file under the physical path you configured. HTTPS works the same way but adds a TLS handshake before any HTTP bytes flow; you will configure that properly in Rung 7.

Handle: Install the IIS role/feature on a Windows machine, create one new site bound to a port, point it at a folder of static files, browse to it from another machine on the network, and explain out loud the path a request took from browser to file.

Rung 2, Beginner Sites, Applications, Virtual Directories, and the Containment Tree.

Cluster: The hierarchy: server becomes sites becomes applications becomes virtual directories; the difference between an application (its own root, its own pool) and a virtual directory (just a path alias); how URL segments map onto the tree; default documents; multiple apps under one site; why nesting apps changes behavior.

The IIS object model is a strict tree: the server contains Sites, each Site contains one or more Applications (the root application is mandatory), and each Application can have Virtual Directories hanging off it. A virtual directory is nothing more than a URL to filesystem alias, it does not get its own application pool and it inherits the application settings of its parent. An application, by contrast, is a true isolation boundary: it gets its own pool, its own configuration scope, and its own web.config root. When IIS resolves a URL it walks the tree longest match first, so hits the application before the root application. Default documents let you serve index.html when no filename is specified.

Handle: Build one site that contains a root app plus a child application at (in a different pool) and a virtual directory at pointing to a folder outside the site root; demonstrate that each responds correctly and explain why and behave differently.

Rung 3, Novice Application Pools: Worker Processes, Identity, and Recycling.

Cluster: The w3wp worker process and the pool that backs it; pool isolation as a fault and security boundary; pool identity (ApplicationPoolIdentity vs built in vs custom domain accounts) and what it controls for file/resource access; idle timeout and on demand start; recycling triggers (scheduled, memory based, request count, config changes) and the overlapped recycle behavior; the practical cost of recycles to in memory state.

Every Application Pool maps to one or more w3wp.exe worker processes. The pool is your primary fault isolation unit: a crash in one pool's worker does not tear down other pools. The pool identity is the Windows account under which w3wp.exe runs, ApplicationPoolIdentity is the modern default, creating a unique virtual account per pool that you grant NTFS rights to by name. You can also use built in accounts (NetworkService, LocalSystem) or a real domain account when the app needs to authenticate to network resources like SQL Server or file shares. Pools recycle (restart their worker process) on a schedule, on memory thresholds, or on a request count; during an overlapped recycle the old and new workers briefly coexist so in flight requests complete, but any in memory state (caches, sessions, singleton objects) that was not externalised is lost. Idle timeout shuts down a pool's worker after a configured period of no traffic, causing a cold start delay on the next request.

Handle: Create a dedicated pool for an app, set its identity to a custom account, grant that account NTFS rights to the content folder, then configure idle timeout and a recycle condition; observe w3wp start, stop on idle, and recycle, and articulate what each event does to running requests and cached state.

Rung 4, Novice Bindings, Host Headers, and How a Request Is Routed.

Cluster: Binding tuples (protocol, IP, port, host header); name based virtual hosting via Host header so many sites share one IP/port; how HTTP.sys terminates the connection in kernel mode and dispatches to the right worker process; the integrated request pipeline as an ordered series of events; modules and handlers as the units that do work; managed vs native modules.

A binding is the four tuple that tells IIS which incoming connections belong to a site. By specifying a distinct Host header value (e.g., vs ) on the same IP and port you get name based virtual hosting, dozens of sites on a single IP. HTTP.sys receives the raw TCP connection in kernel mode, reads the Host header, matches it to a registered URL reservation, and forwards the request to the correct w3wp process. Inside that process the integrated request pipeline fires a sequence of named events (BeginRequest, AuthenticateRequest, AuthorizeRequest, MapHandler, ExecuteHandler., EndRequest); modules subscribe to these events and can inspect or modify the request/response at each stage, while a handler does the actual response work (e.g., the static file handler or the ASP.NET handler). Modules can be native (C++ code running in process) or managed (.NET code), though managed modules require a managed pipeline mode pool.

Handle: Host two distinct sites on the same IP and port distinguished only by host header, verify each resolves correctly, then list the pipeline events a request passes through and name which module/handler is responsible for serving a static file versus a managed request.

Rung 5, Intermediate Modules, Handlers, and the Distributed Configuration Model.

Cluster: applicationHost.config vs per app web.config and configuration inheritance/locking; the section; how handler mappings select code for a path/verb; adding, removing, and ordering modules; feature delegation (read only vs read/write) for delegated administration; appcmd and configuration as text you can diff and source control.

IIS configuration is hierarchical: applicationHost.config (in ) is the server root, and each application can override it in its own web.config. Child config inherits parent values unless a section is locked, in which case any attempt to override it in a child web.config produces a 500. The section in web.config is where you add or remove modules, define handler mappings (path pattern + verb becomes handler class), set response headers, and more. Handler selection is longest path/most specific verb first. appcmd.exe is the command line interface to the same config model, it reads and writes the same XML files, making your configuration diffable and source controllable. Feature delegation lets server admins decide which sections app owners may override, enforcing a least authority model in shared hosting.

Handle: Using only web.config (no GUI), register a handler mapping and add/remove a module for one application, then demonstrate via appcmd that the change is exactly the config delta you expected; explain how a locked section at the server level would have blocked it.

Rung 6, Intermediate Hosting ASP.NET Core: the ASP.NET Core Module, In Process vs Out of Process.

Cluster: Why ASP.NET Core does not run like classic ASP.NET in the managed pipeline; the ASP.NET Core Module (ANCM) as the native shim; in process hosting (Kestrel hosted inside w3wp, IIS as the request handler) vs out of process (IIS reverse proxies to a separate Kestrel process); the No Managed Code pool setting; the Hosting Bundle and module installation; how publish output and web.config wire ANCM up; forwarded headers and the IIS as reverse proxy concerns.

ASP.NET Core runs on Kestrel, its own cross platform HTTP server, it does not plug into the classic IIS managed pipeline the way ASP.NET 4.x did. Instead, IIS uses the ASP.NET Core Module (ANCM), a native IIS module installed by the.NET Hosting Bundle. In in process mode ANCM hosts Kestrel inside w3wp.exe itself, so IIS remains the active listener and there is no second process or inter process hop, this is generally the higher performance option. In out of process mode ANCM starts a separate dotnet.exe Kestrel process and reverse proxies requests to it over loopback, which means IIS adds latency but the app process is fully independent. Either way the Application Pool must be set to No Managed Code (there is no classic managed runtime in the pool). The published web.config generated by contains the ANCM element that wires everything together. When running out of process, the app sees IIS's address as the client, so you must configure Forwarded Headers middleware to recover the real client IP and scheme.

Handle: Publish one ASP.NET Core app and host it both in process and out of process, confirm which process is actually serving requests in each mode, set the pool to No Managed Code, and explain the tradeoffs (performance, process model, port usage) you would weigh when choosing between them.

Rung 7, Advanced TLS, Certificates, SNI, and HTTPS the Right Way.

Cluster: Server certificates and the certificate store; HTTPS bindings and the role of SNI for multiple TLS sites on one IP; the certificate chain, trust, and common "not trusted" failures; centralized certificate store for farms; HSTS and redirecting HTTP to HTTPS; controlling protocol versions and cipher suites at the OS level (Schannel) and why IIS inherits it; certificate rotation without downtime. (Treat exact protocol/cipher recommendations as time sensitive, verify current guidance.)

IIS stores server certificates in the Windows certificate store (typically ) and references them by thumbprint in HTTPS bindings. Without SNI (Server Name Indication), a server can only present one certificate per IP/port combination because TLS negotiation happens before the Host header is readable. SNI solves this: the client sends the target hostname in the TLS ClientHello, allowing IIS to select the right certificate per site, all on the same IP and port. Trust failures (the browser's padlock warning) almost always trace to a missing intermediate certificate in the chain, a mismatch between the certificate's Subject/SAN and the hostname, or an expired certificate. Protocol versions and cipher suites are governed by Schannel, the Windows TLS stack, not by IIS itself, you configure them in the registry or via tools like IIS Crypto; IIS simply inherits whatever Schannel allows. Always verify current recommended cipher suites and protocol versions against authoritative sources, as these evolve. HSTS  instructs browsers to refuse plain HTTP for a domain for a set duration; set a short initially and lengthen it once confident. Zero downtime certificate rotation involves importing the new certificate, updating the binding to reference the new thumbprint, and then removing the old certificate, order matters.

Handle: Bind a certificate to an HTTPS site using SNI so it coexists with another TLS site on the same IP, force HTTP to HTTPS redirect with HSTS, then validate the deployed configuration with an external TLS scanner and explain every finding; describe your zero downtime rotation procedure.

Rung 8, Advanced Authentication, Authorization, and URL Rewrite.

Cluster: IIS authentication schemes, Anonymous, Basic, Windows (NTLM/Kerberos/Negotiate), client certificate mapping, and how the chosen scheme interacts with the app's own auth; the anonymous user identity and how it differs from pool identity; authorization rules and IP/domain restrictions; the URL Rewrite module, inbound rules, regex patterns, conditions, redirects vs rewrites; outbound rewriting; common patterns (canonical host, enforce HTTPS, reverse proxy via ARR).

IIS authentication is a pipeline module that runs before your app code and sets IIS IUSR (for anonymous requests) or a real Windows identity on the request context. Windows Authentication (Negotiate, offering NTLM as fallback or pure Kerberos) is the right choice for intranet apps where the client is domain joined and can present a Kerberos ticket without prompting the user, the authenticated principal flows into your app as HttpContext.User. The anonymous user identity (defaulting to the built in IUSR account) is distinct from the pool identity and controls file system read access for unauthenticated requests. The URL Rewrite module adds regex based inbound rule evaluation after authentication: a redirect sends the client a new URL (visible, round trip), while a rewrite silently changes the URL the pipeline sees (transparent). Common patterns include canonicalising the Host header to strip or add www, enforcing HTTPS before auth runs, and reverse proxying to a backend via the Application Request Routing (ARR) extension. The Kerberos delegation pitfall: if the app needs to impersonate the caller against a second back end service, it requires constrained delegation configured in Active Directory, IIS alone cannot grant this.

Handle: Configure Windows Authentication on an intranet app and confirm the authenticated principal flows to the app, then author a URL Rewrite ruleset that canonicalises the host and path and redirects legacy URLs; explain when each request is redirected (client sees it) versus rewritten (transparent) and the Kerberos delegation pitfall.

Rung 9, Expert Logging, Diagnostics, and Failed Request Tracing.

Cluster: W3C access logs (fields, where they go, log rotation, what to capture for forensics); HTTP.sys logging vs IIS logging; status and substatus codes (e.g. the families behind 401.x, 403.x, 500.x) and reading them diagnostically; Failed Request Tracing (FRET) rules to capture the full pipeline trace of a failing request; ETW/event log signals; ANCM stdout and the diagnostic logs specific to ASP.NET Core hosting; correlating IIS logs with application logs.

IIS writes W3C format access logs to disk by default, one file per site per period, recording fields like client IP, method, URI stem, query string, status code, substatus code, time taken, and bytes sent/received. The substatus code is the most underused diagnostic field: is credentials rejected, is logon type not permitted, is directory listing denied, is a configuration error in web.config, each substatus points to a different root cause. Failed Request Tracing (FRET) is IIS's deep dive mechanism: you define a rule (match on status range, URL pattern, or time taken threshold) and IIS writes an XML trace capturing every pipeline event, the module that handled it, timing, and any error detail, it is the single most powerful tool for diagnosing mysterious failures that leave no application log. For ASP.NET Core, ANCM stdout logging and the ANCM internal diagnostic log (enhancedDiagnosticEnabled) capture startup failures before the Kestrel process is healthy. Correlating IIS logs with application logs usually requires a consistent request identifier (e.g., a correlation ID header) injected early in the pipeline.

Handle: Reproduce a failing request, then use status/substatus codes plus a targeted Failed Request Tracing rule to pinpoint exactly which pipeline stage or module caused it; for an ASP.NET Core app, capture and read ANCM startup diagnostics; produce a written root cause from the evidence.

Rung 10, Master Performance, Hardening, and Production Architecture.

Cluster: Output and kernel (HTTP.sys) caching, compression (static vs dynamic), and connection/keep alive tuning; pool sizing, web gardens, and when concurrency helps or hurts; request limits, timeouts, and Dynamic IP Restriction / request filtering as DoS and abuse defenses; reducing attack surface (remove unused modules, server header suppression, least privilege pool identities, locked down config); web farms with shared config and the Application Request Routing/load balancing story; a defensible hardening baseline and a repeatable, source controlled deployment of the whole configuration. (Keep specific limits/thresholds qualitative, verify against current docs and your workload.)

Performance work in IIS has two layers: caching and compression before the app is touched, and pool/process tuning to handle load efficiently. HTTP.sys kernel mode caching serves responses entirely from kernel space for eligible requests, bypassing w3wp.exe entirely, the gain is substantial for static or rarely changing content, but the eligibility rules (no auth, no query string by default, etc.) must be understood. Static compression is computed once and stored on disk; dynamic compression re compresses on each request and has a CPU cost to weigh against bandwidth savings. Web gardens (multiple worker processes per pool) can increase throughput on multi core machines but break any in process shared state. Hardening means removing modules you do not use (each is attack surface), suppressing the response header, using the most restrictive pool identity that still works, and locking applicationHost.config sections against per app override where appropriate. Request filtering and Dynamic IP Restrictions act as the first line DoS defense at the IIS layer, blocking malformed requests, oversized bodies, and high frequency callers before they hit application code. For web farms, IIS supports a shared configuration where applicationHost.config lives on a UNC share and all nodes read it, enabling coordinated config changes, paired with ARR for load balancing. The end goal of this rung is a configuration that is fully expressed as text files, checked into source control, and deployable identically to a second node with no manual steps.

Handle: Take a working app and produce a documented production baseline: enable appropriate caching/compression, set request filtering and rate limits, strip unused modules and identifying headers, enforce least privilege pool identity, and capture the entire configuration as text that can be redeployed identically to a second node in a farm; defend each choice as performance, availability, or security.


Part 4. High Level Lesson.

IIS, Internet Information Services: The Complete Mini Course.

IIS (Internet Information Services) is Microsoft's web server, built into Windows Server (and available on desktop Windows). It sits between the network and your application code: accepting HTTP/HTTPS connections, enforcing policy, and handing requests to the right handler. Learning IIS well means understanding three things at once: the object model (sites, applications, application pools), the request pipeline (the ordered chain of modules and handlers every request passes through), and the configuration system (hierarchical XML files that control both). By the end of Level 10 you will be able to take a bare Windows Server, install IIS, host both static content and ASP.NET Core apps, secure them with proper TLS and authentication, diagnose any failure from log evidence, and harden and reproduce the whole configuration as version controlled text across a farm of servers.

The ten levels build strictly on each other, each assumes everything before it. Levels 1, 2 give you the object model. Levels 3, 4 give you process isolation and request routing. Level 5 gives you the configuration system itself. Level 6 hosts modern.NET. Levels 7, 8 secure the edge. Level 9 gives you the diagnostic toolkit. Level 10 assembles everything into a defensible production baseline.

How to use this lesson: Read it top to bottom once for the arc, then use it as a spoken Q&A reference, ask to go deeper on any concept, request a walkthrough of any XML snippet, or ask "what would you check first" for any failure scenario. Every concept in the source concept map is covered here; nothing is dropped, only compressed.

The 10 Level Map.

Level 1, What IIS Actually Is, and Your First Hosted Site.

Capability: Install the IIS role/feature, create a site bound to a port, serve static files, and narrate the full request path from browser to file.

Concept cluster: the role of a web server; IIS as a Windows feature/role; IIS Manager (inetmgr); the three core objects, Site, Application, Application Pool; physical path to URL mapping; HTTP vs HTTPS at a glance.

Teaching.

Think of IIS as a concierge, not a room. The concierge (IIS) does not live in the room (your files) and does not care what's in it, its entire job is to accept an arrival (an HTTP request), match it against a registry (its configuration), and route it to the right place. Every part of that job is a named, inspectable, configurable object.

IIS is not a third party download, it ships as a Windows Feature (client editions) or Windows Server Role. Enabling it installs several distinct pieces with distinct jobs, and understanding the separation matters enormously for diagnosis later:
HTTP.sys, a kernel mode driver that owns the TCP ports and accepts raw HTTP connections. It runs in the kernel, which is why IIS survives application crashes without the port disappearing.
WAS (Windows Activation Service), reads the IIS configuration and manages the worker process lifecycle: starting one when a request arrives for a pool that isn't running, killing idle ones.
W3SVC (World Wide Web Publishing Service), coordinates with HTTP.sys to route requests to the right worker process.
w3wp.exe, the worker process itself, one per application pool by default. Your application code runs here.
inetmgr.exe, the GUI. It is just a front end that reads and writes XML configuration files; nothing it does is magic.

When someone says "IIS crashed," they almost always mean a w3wp.exe crashed, not HTTP.sys, not WAS. HTTP.sys almost never crashes because it does very little; w3wp.exe crashes because application code does things that kill processes (stack overflows, unhandled exceptions, OOM). This layering is intentional: your app dying should never take down the OS's ability to answer HTTP requests at all.

The three objects you live in:
Site, the front door. Bound to one or more IP/port/hostname combinations. Always contains at least one application (the mandatory root application at ).
Application, a logical unit of code or files mapped to a URL prefix, running in one Application Pool.
Application Pool, the actual worker process. This is where memory, identity, and isolation decisions live.

The full path a request takes, for a static HTML response:
Browser resolves hostname becomes IP (DNS/hosts file).
Browser opens TCP connection.
HTTP.sys completes the TCP handshake at kernel level, no user mode code has run yet.
HTTP.sys parses headers, matches Host header + port against its URL reservation table (populated from applicationHost.config by WAS at startup).
HTTP.sys queues the request in the target pool's kernel mode request queue.
w3wp.exe for that pool dequeues it (WAS launches the worker first if none is running).
The worker runs the request through the integrated pipeline (auth, authorization, URL rewrite, handler selection, etc.).
The static file handler maps the URL path onto a physical file path and streams it back.
The response returns through the pipeline, then HTTP.sys, to the browser.

The critical insight: steps 1, 3 happen entirely in the kernel; steps 6, 9 happen in a user mode process that can die without affecting the kernel's ability to accept the next connection. That's what makes IIS production grade rather than a toy.

Configuration lives in XML. The master file is applicationHost.config at. Every site, application, pool, binding, and module registration lives there. Child applications get their own web.config files that extend or override selected parent settings (full depth in Level 5). Every click in IIS Manager is a write to this file, you can read and edit it directly.

When something goes wrong, the answer is almost always in one of the three core objects: wrong binding on the site, wrong physical path on the application, or a pool identity that can't read the files. Knowing the three objects tells you where to look first.

Prove it: Install the IIS role/feature, create one new site bound to a port, point it at a folder of static files, browse to it from another machine on the network, and narrate out loud the exact path the request took from browser to file.

Level 2, Sites, Applications, Virtual Directories, and the Containment Tree.

Capability: Navigate the full containment hierarchy, distinguish an Application from a Virtual Directory, configure default documents, reason about nested applications.

Concept cluster: hierarchy server becomes sites becomes applications becomes virtual directories; Application (own root, own pool) vs. Virtual Directory (path alias only); URL segment to tree mapping; default documents; multiple apps under one site; nesting behavior changes.

Teaching.

IIS's object model is a strict tree, stored in applicationHost.config:

Every site must have a root application at. Every application must have a root virtual directory at. Both are created automatically with the site; you create additional ones deliberately.

An Application is a true isolation boundary. It has: (1) its own application pool, a crash in one app's pool does not touch another's; (2) its own configuration root, its web.config at its physical root is authoritative for its subtree; (3) its own in process state, session, MemoryCache, static variables are scoped to its worker process and cannot be shared across pools; (4) its own recycle lifecycle, recycling one pool never touches another.

A Virtual Directory is nothing more than a name to physical path alias. It has no pool, no process, no configuration boundary. It is a child of an Application (never a sibling of a Site), meaning its full URL path is the parent application's path plus its own alias. Requests to it are handled by the owning application's worker process and pool identity, even if the physical folder lives outside the site root entirely, or on a UNC share.

How a request walks the tree for: IIS matches the site by binding, then walks applications for the longest matching path prefix, wins over. It strips, is left with, checks for a matching virtual directory inside (finds none, uses the root vdir), and looks up under that application's physical root. For where is a virtual directory on the root application: the longest matching application path is still (because is not an application path), then IIS finds the virtual directory inside the root application and maps logo.png there, served under the root pool's identity, not some separate one.

This is why a virtual directory looks identical to a nested application in the URL bar but behaves completely differently underneath: same looking path, different isolation, different config scope, different security context.

Default documents are a filename list IIS tries when a request targets a bare directory path ( or ), index.html, default.html, etc. This is configured per Application ( in web.config); a virtual directory inherits its owning application's list and cannot override it independently (unless promoted to an application).

A common beginner trap is putting real code at a Virtual Directory instead of an Application, since there's no pool selector on that dialog, the code silently inherits the parent app's pool, bitness, and CLR settings, which is rarely what you want. The fix in IIS Manager is literally called Convert to Application, it wraps the element into a new element with its own pool assignment.

Also note: applications can nest by URL depth  but they are siblings in the config tree regardless, there is no automatic parent child inheritance between them just because their paths nest. 's web.config does not inherit anything special from 's just because the URL looks nested.

Prove it: Build one site with a root app plus a child application at in a different pool, and a virtual directory at pointing outside the site root; demonstrate all three respond correctly and explain precisely why and behave differently.

Level 3, Application Pools: Worker Processes, Identity, and Recycling.

Capability: Create and configure Application Pools, choose identities deliberately, configure idle timeout and recycling, and explain exactly what state each event destroys.

Concept cluster: w3wp.exe and the pool backing it; pool isolation as fault/security boundary; pool identity (ApplicationPoolIdentity vs built in vs custom domain accounts); idle timeout and on demand start; recycling triggers and overlapped recycle behavior; the cost of recycles to in memory state.

Teaching.

Every Application Pool maps to one (by default) w3wp.exe worker process. This is your primary fault isolation unit: separate memory space, separate handles, separate security token per pool. A memory leak or crash in App A's pool cannot touch App B's pool, IIS simply respawns the crashed worker. This is the strongest isolation short of separate machines.

Pool identity is the Windows security principal the worker process runs under, and it governs: what files/folders the process can read or write (NTFS ACLs), whether it can open named pipes/registry keys/network resources, whether it can authenticate to SQL Server with Windows auth, and whether it can delegate credentials further (Kerberos delegation, Level 8).

Four identity options, in order of what you should actually use:
ApplicationPoolIdentity (the correct default), a synthetic virtual account auto created per pool. No password to manage, least privilege by construction. You grant NTFS rights to it by name even though it doesn't appear in Local Users and Groups (you must search the local machine, not the domain, in the object picker, or use icacls directly, which always works).
NetworkService / LocalService, legacy, rarely correct today.
LocalSystem, full admin power; almost never appropriate. If you're elevating to LocalSystem to fix an "access denied," that's a signal your NTFS permissions are wrong, not that you need more privilege.
Custom domain account, needed when the app must authenticate to a remote resource (SQL Server via Windows auth, a file share, an SMTP relay needing Kerberos). Give it only what it needs. Group Managed Service Accounts (gMSAs) are the modern best practice here, auto rotating passwords, no manual credential toil.

A very common beginner mistake: granting NTFS rights to IUSR (the anonymous request identity) instead of the pool identity (the process identity). They are different accounts controlling different things, IUSR governs the inbound anonymous request's file access check; the pool identity governs what the worker process itself can touch. Grant rights to.

Idle timeout (default 20 minutes, verify current default) shuts down the worker after no requests for that long, freeing RAM on low traffic servers at the cost of a cold start delay on the next request (CLR load, app startup, cache warm up all paid again). Mitigate via idle timeout = 0, or the applicationInitialization feature which pre warms a fresh worker with configured warm up URLs before routing real traffic to it.

Recycling replaces the current worker with a fresh one, IIS's pragmatic answer to gradual leaks and state corruption rather than requiring every app to be perfectly leak free. Triggers: regular time interval (default 1740 minutes / 29 hours), specific times of day (more predictable, schedule for 3 AM, not whenever the server happened to boot), virtual/private memory thresholds, request count, or any configuration change (which always triggers an automatic recycle).

Overlapped recycling (default, and the behavior to actually understand): IIS starts the new worker, waits for it to signal readiness, routes new requests there, lets the old worker drain in flight requests, then terminates it once drained (or after an overlap timeout). From the outside this is nearly invisible, no dropped requests, just a brief window with two workers alive.

What a recycle destroys, and this is the lesson most developers learn the hard way: in process session state, in process cache (MemoryCache, static dictionaries), background threads/IHostedService instances, open connections (they drain and reopen), and any static field state. Anything that survives must be externalized, Redis, a distributed cache, a database. If your app has expensive warm up (loading an ML model, pre populating a cache, JIT/Razor compilation), that cost repeats on every recycle unless you address it with Application Initialization.

Prove it: Create a dedicated pool, set its identity to a custom account, grant that account NTFS rights to the content folder, configure idle timeout and a recycle condition, then observe w3wp start, stop on idle, and recycle, and articulate what each event does to running requests and cached state.

Level 4, Bindings, Host Headers, and How a Request Is Routed.

Capability: Define bindings as tuples, explain name based virtual hosting, describe HTTP.sys's kernel mode routing, and trace a request through the integrated pipeline naming which module/handler serves which kind of content.

Concept cluster: binding tuples (protocol, IP, port, host header); name based virtual hosting; HTTP.sys kernel mode termination and dispatch; the integrated pipeline as ordered events; modules vs. handlers; managed vs. native modules.

Teaching.

A binding is the four tuple telling IIS which incoming connections belong to which site. No two active sites can share an identical tuple, but two sites can share the same IP and port as long as their host headers differ. That's the entire mechanism behind name based virtual hosting: dozens of sites on one IP.

HTTP.sys is the real listener, not IIS. It's a Windows kernel mode driver that: accepts TCP connections at registered IP:port pairs; reads the raw HTTP request line and headers including; matches the parsed host against its internal routing table (the URL namespace, populated from bindings); queues the request to the correct pool's kernel mode queue; and hands off to w3wp.exe once dequeued. Because this runs in the kernel, HTTP.sys can handle enormous connection volume without user mode context switches per packet, and it also does kernel mode response caching and keep alive handling that benefits every site for free.

Binding match priority, most to least specific: (1) exact IP + exact port + exact host header, (2) + exact port + exact host header, (3) exact IP + exact port + no host header (a per IP wildcard), (4) + exact port + no host header (a catch all). If nothing matches, HTTP.sys returns 400 Bad Request before the request even reaches IIS, the site never knows the request existed. This is a critical diagnostic distinction: a 400 on arrival means "no binding matched, check DNS/bindings"; a 404 means "binding matched fine, the resource wasn't found." An unassigned host header binding (e.g., a leftover "Default Web Site" with a blank host name) becomes a catch all that can silently swallow requests meant for named sites, always give every site in a multi site setup an explicit host header, or disable the Default Web Site.

The integrated pipeline (IIS 7+) merges native and managed request processing into one unified ordered sequence, this replaced the old "Classic" mode where managed code only ran for requests explicitly mapped to ASP.NET, and you'll essentially never see Classic mode on a modern stack. The named stages, in order: BeginRequest becomes AuthenticateRequest becomes PostAuthenticateRequest becomes AuthorizeRequest becomes PostAuthorizeRequest becomes ResolveRequestCache (output cache short circuits here if hit) becomes PostResolveRequestCache (URL Rewrite runs here) becomes MapRequestHandler (handler selection) becomes PostMapRequestHandler becomes AcquireRequestState becomes PreExecuteRequestHandler becomes ExecuteRequestHandler (the handler actually runs) becomes ReleaseRequestState becomes UpdateRequestCache becomes LogRequest becomes EndRequest. This order is fixed and non configurable, you design around it, not against it. Even when a stage short circuits (like an output cache hit), cleanup stages (14, 17) still run.

Modules vs. handlers, the precise distinction: a module subscribes to one or more pipeline events and does cross cutting work (authentication, compression, logging, URL rewriting); many modules run per request; a module almost never writes the response body. A handler is selected exactly once, at MapRequestHandler, and is the single thing responsible for producing the response body. Static files get the StaticFileModule/Handler; ASP.NET Core requests get the AspNetCoreModuleV2 handler (Level 6); the Default Document Module is a module (not a handler) that rewrites bare to before handler selection, which is why the static file handler ends up serving your default page without ever seeing a bare. Modules can be native (unmanaged C++, e.g. StaticFileModule, UrlRewriteModule, no CLR overhead) or managed (.NET, implementing IHttpModule, requiring the Integrated pipeline mode).

Prove it: Host two distinct sites on the same IP and port distinguished only by host header, verify each resolves correctly (including via ), then list the pipeline stages a request passes through and name which module/handler serves a static file versus a managed request.

Level 5, Modules, Handlers, and the Distributed Configuration Model.

Capability: Work fluently with the config hierarchy, add/remove modules and handler mappings via web.config alone, understand locking and delegation, and verify configuration deltas with appcmd.

Concept cluster: applicationHost.config vs. per app web.config and inheritance/locking; handler mapping selection; adding/removing/ordering modules; feature delegation (read only vs. read/write); appcmd and configuration as diffable text.

Teaching.

IIS configuration is a strict hierarchy, think of it as a building lease. applicationHost.config (server root, at ) is the owner's lease: it defines every site, pool, global module/handler registration, and, crucially, the delegation rules governing what tenants may change. Per application web.config files are the tenant's interior decoration: customizable, but only within rooms the owner unlocked.

Each level inherits from its parent and may override or extend, subject to locking. The merge is section by section (a named block like ), not line by line. Collections inside a section (the handler list, the module list) default to, a child starts with the full parent list and can add to it. Whether it can remove a parent entry depends on whether that specific entry carries.

Locking mechanics: every section has an overrideModeDefault (Allow or Deny) set in the schema. A server admin can override this per location with a block. This is feature delegation, the mechanism behind "you can't change that": the admin decides which sections app owners can touch  versus which are reserved (Locked/). Violate it and you get HTTP 500.19, a configuration error, with the detailed local error page naming the exact offending section and file.

Modules vs. handlers, precisely, at the config level: modules implement IHttpModule and hook pipeline events, running for every request that passes through their registered stage regardless of URL. Handlers are matched by a specific path glob + verb combination at MapRequestHandler, and IIS scans the merged handler list top to bottom, picking the first match, so order matters, and a narrow pattern (like ) is safer than a broad one competing with existing entries.

The section (in both applicationHost.config and web.config) is where nearly everything IIS specific lives.

appcmd.exe  reads and writes the same config files the GUI touches, and, critically, shows the merged effective configuration, i.e. what IIS will actually use at runtime, including everything inherited. This makes it more trustworthy than reading a single web.config in isolation when debugging routing.

Practical example of adding a handler and removing a module, entirely in web.config:

means IIS does not pre check that a file exists on disk before invoking the handler, necessary for programmatically generated routes. The only works if the target entry isn't in applicationHost.config; if it is, you cannot remove it from an app level config, full stop, that's the point of locking. wipes an entire inherited collection; it's occasionally necessary (ASP.NET Core's generated web.config uses it for handlers) but if used carelessly on you silently strip authentication, request filtering, and compression with no startup error, the site just behaves wrong.

Prove it: Using only web.config (no GUI), register a handler mapping and add/remove a module for one application, then demonstrate via appcmd before/after snapshots that the change is exactly the config delta you expected; explain how a locked section at the server level would have blocked it.

Level 6, Hosting ASP.NET Core: ANCM, In Process vs. Out of Process.

Capability: Publish an ASP.NET Core app, host it both in process and out of process, confirm which process is actually serving requests, and reason about the tradeoffs.

Concept cluster: why ASP.NET Core doesn't run in the classic managed pipeline; ANCM as the native shim; in process (Kestrel hosted inside w3wp) vs. out of process (IIS reverse proxies to separate Kestrel); No Managed Code pool setting; Hosting Bundle; publish output and web.config wiring; forwarded headers and reverse proxy concerns.

Teaching.

Classic ASP.NET loaded aspnet isapi.dll, an ISAPI filter that bootstrapped the CLR directly into w3wp.exe; managed HttpModules/HttpHandlers ran in that same process with deep hooks into IIS internals (System.Web), which is exactly why it could never be made cross platform. ASP.NET Core deliberately severed that coupling: it runs on Kestrel, its own cross platform HTTP server, and can run anywhere, Docker, Linux systemd, a console app. IIS is just one possible deployment surface, requiring a native shim to bridge the two different protocols at the boundary: the ASP.NET Core Module (ANCM), a native Win32 DLL (aspnetcorev2.dll) installed by the.NET Hosting Bundle (distinct from the SDK, SDK alone will not register ANCM, and hosting without the bundle produces a 500.0 error).

Think of ANCM as an electrical adapter with two distinct modes:

In process hosting (default since.NET Core 3.x): ANCM starts the.NET runtime inside w3wp.exe itself, using the IISHttpServer transport in place of Kestrel, so there is no network hop at all between IIS and your app. One process; maximum throughput. The Application Pool must be set to No Managed Code, meaning IIS itself does not try to load the legacy v2/v4 CLR (ANCM manages the modern runtime independently, letting both try would conflict).

Out of process hosting: ANCM launches a separate dotnet.exe process with Kestrel listening on an automatically assigned loopback port, and forwards every request there, relaying the response back. Two processes; w3wp.exe is a thin forwarding shell. More isolation (a crash in your app kills only dotnet.exe, not the IIS worker) at the cost of a small latency hop. Pool is still No Managed Code.

The published web.config (generated by, not hand authored) does the wiring:

hostingModel is the single attribute switching between the two models. processPath is dotnet for framework dependent deploys, or the app's own for self contained ones. (wrapped in the element) is essential boilerplate, without it, ANCM's handler cascades into nested child applications and breaks them with unrelated 500 errors.

Forwarded headers: in out of process mode (and in any topology where IIS truly proxies), the request Kestrel sees has IIS's loopback address as the client IP, not the real caller's. IIS carries the real values in. Your app must call early in the pipeline (before auth, before anything reading Request.Scheme or the remote IP) to recover them. In process mode is less exposed to this because HttpContext is populated directly from native IIS request data, but it's still relevant if any further proxy sits upstream.

Publish output  contains your app DLL and dependencies, the generated web.config, the exe (for self contained/Windows targeted builds), appsettings.json, and static content. Framework dependent deploys rely on the runtime already being present via the Hosting Bundle; self contained deploys bundle their own runtime.

Prove it: Publish one ASP.NET Core app and host it both in process and out of process; confirm which process is actually serving requests in each mode (e.g. return the current process name/ID from the app); set the pool to No Managed Code; explain the performance/process model/isolation tradeoffs you'd weigh when choosing.

Level 7, TLS, Certificates, SNI, and HTTPS the Right Way.

Capability: Bind certificates with SNI so multiple TLS sites share one IP, enforce HTTPS with HSTS, validate the deployment externally, and execute zero downtime certificate rotation.

Concept cluster: server certificates and the certificate store; HTTPS bindings and SNI; the certificate chain, trust, and common failures; Centralized Certificate Store for farms; HSTS and HTTP becomes HTTPS redirect; Schannel controlled protocol/cipher configuration; certificate rotation without downtime. (Exact protocol/cipher recommendations are time sensitive, verify current guidance.)

Teaching.

The handshake, layer by layer: (1) TCP handshake, accepted by HTTP.sys in kernel mode; (2) the client's TLS ClientHello carries the SNI extension, the target hostname, sent in plaintext, before encryption is established; (3) HTTP.sys reads SNI and matches it against the binding table to select a certificate; (4) HTTP.sys returns the certificate and negotiates a cipher suite; (5) key exchange derives session keys; (6) only now does encrypted HTTP traffic flow. IIS itself is a passenger for steps 1, 5, the heavy lifting is HTTP.sys (kernel mode) and Schannel (schannel.dll, Windows's TLS engine).

Before SNI existed, a server had to pick one certificate to present before knowing which hostname the client wanted, forcing either a single multi SAN certificate or one IP per site. SNI solves this: the client whispers its destination name first, so the server can pick the right certificate per site, all on one IP.

Certificate store locations: server certificates with private keys live in Local Machine Personal, this is where IIS looks. Intermediate CA certificates belong in Local Machine Intermediate Certification Authorities; root CAs the OS trusts live in Local Machine Trusted Root Certification Authorities. IIS assembles the full chain (leaf + intermediates) automatically from these stores when presenting to clients, if an intermediate isn't installed there, the chain served is incomplete. This is the single most common cause of "not trusted" errors that appear on some clients (mobile browsers especially) but not others (desktop browsers cache/fetch intermediates via AIA more aggressively).

HTTPS binding tuple. Checking "Require Server Name Indication" on the binding means HTTP.sys will only select this certificate when the client's SNI matches, safe for public sites today since all modern browsers send SNI. The live ground truth of what HTTP.sys will actually do is, inspect this directly when something doesn't match IIS Manager's display.

Schannel is the OS level TLS knob, not IIS. Protocol versions (TLS 1.0/1.1/1.2/1.3) and cipher suites are set in the registry ( and the cipher suite ordering policy path), and because it's OS wide, disabling TLS 1.0 there disables it for every Windows process using Schannel, IIS, SQL Server, WinRM, everything. Tools like IIS Crypto write these keys for you via named policies rather than manual registry editing. Changes require a service or server restart to take effect, Schannel reads its config at boot / HTTP service restart, not live. Treat the specific ciphers/protocols to enable as something you verify against current authoritative sources (Mozilla SSL Config Generator, SSL Labs, NIST SP 800 52) rather than a fixed list, the safe set shifts as weaknesses are discovered.

HSTS ( response header) tells the browser to never send plain HTTP to this origin again for seconds, the browser rewrites to internally, before any network request leaves the client, defeating SSL stripping and the exposed first request problem a server side redirect alone leaves open. Start with a short (minutes) until confident, then ramp to a year; includeSubDomains extends the policy; preload (submission to browser baked lists) is a serious, hard to reverse commitment, don't add it lightly, since a subsequently broken certificate becomes a hard, un bypassable browser error for every visitor.

Centralized Certificate Store (CCS) solves per node certificate management for farms: a UNC share holding PFX files named by hostname, which every node reads automatically instead of requiring per node manual imports.

Zero downtime rotation procedure: import the new cert into Local Machine Personal becomes update the site's HTTPS binding to reference the new thumbprint becomes verify via and a browser/SSL Labs check becomes then remove the old certificate. Order matters: bindings reference certificates by thumbprint, and HTTP.sys swaps to the new one for new connections while any already negotiated TLS sessions continue on their already derived keys, no need to stop IIS at all. Automate this loop where possible with an ACME client like for publicly trusted certs.

Prove it: Bind a certificate to an HTTPS site using SNI so it coexists with another TLS site on the same IP, force HTTP becomes HTTPS redirect with HSTS, validate with an external TLS scanner and explain every finding, and describe your zero downtime rotation procedure.

Level 8, Authentication, Authorization, and URL Rewrite.

Capability: Configure and combine IIS authentication schemes, understand identity flow into the app, write authorization rules, and build a URL Rewrite ruleset distinguishing redirects from rewrites.

Concept cluster: authentication schemes (Anonymous, Basic, Windows/NTLM/Kerberos/Negotiate, client certificate mapping) and interaction with app level auth; anonymous user identity vs. pool identity; authorization rules and IP/domain restrictions; URL Rewrite, inbound rules, regex, conditions, redirect vs. rewrite; outbound rewriting; canonical host/HTTPS enforcement/ARR reverse proxy patterns.

Teaching.

Picture a lobby guard (authentication) and a receptionist who normalizes visitor names (URL Rewrite), both are shared infrastructure sitting in front of every department (your app), doing cross cutting work your code never has to.

Authentication modules, evaluated in a fixed internal order (not the order you list them), with Anonymous always last as the catch all:
Anonymous Authentication, any unauthenticated request is accepted under the anonymous identity, IUSR by default. If you need anonymous file reads to use the pool identity instead (e.g., pool runs as a managed account that owns the content), enable "Connect as Application Pool Identity."
Basic Authentication, credentials sent Base64 encoded in the Authorization header, trivially reversible, so it must always ride over HTTPS.
Windows Authentication (Negotiate), the intranet workhorse. Negotiate tries Kerberos first (ticket based, requires a correctly registered SPN, supports delegation), falling back to NTLM (challenge response, works without a domain controller on the request path, but cannot delegate credentials). List Negotiate before NTLM in config so Kerberos is attempted first.
Client Certificate Mapping, the client's TLS certificate (Level 7) maps to a Windows account via AD or a local mapping table, the most friction free machine to machine auth, no password prompts at all.

How identity reaches the app: classic ASP.NET sets Thread.CurrentPrincipal/HttpContext.Current.User directly. For ASP.NET Core, ANCM is the bridge, in process, the Windows token is natively available to the CLR; out of process, it's forwarded via the header. Either way you need UseAuthentication/UseAuthorization wired up and an attribute, without it, ASP.NET Core never even triggers the auth challenge and hands anonymous requests straight to your code. A very common bug: leaving Anonymous enabled alongside Windows Auth, IIS then never sends the that would make the browser negotiate credentials, so every request is silently anonymous even though IsAuthenticated reads true.

Authorization Rules  run after authentication and are a blunt allow/deny instrument by user, role, verb, or IP, evaluated top down, first match wins. IP and Domain Restrictions is a separate feature enforcing rules by client IP/reverse DNS before authentication even runs, good for locking an admin endpoint to a management subnet.

URL Rewrite (a separately installed module) evaluates every request against regex/wildcard patterns with three parts: Match (pattern against the URL, capturing groups becomes, ), Conditions (server variables like, captures becomes, ), and Action. The action is the crux of the whole lesson:
Redirect, sends the client an HTTP 3xx; the client makes a brand new request; the address bar visibly changes. Use 301/308 (permanent) for canonical URL enforcement, 302/307 for temporary. 308 preserves the HTTP method (important for POST endpoints, a 301 downgrades POST to GET on redirect, silently losing the body).
Rewrite, silently substitutes the URL IIS continues processing internally; the client never knows; no extra round trip. Use for path normalization, legacy URL mapping, and reverse proxy forwarding.

Always set on rules that fire a redirect or rewrite, otherwise later rules re evaluate the original URL against a request that's already being redirected, confusing, and a common source of redirect loops (the classic bug: an HTTPS enforcement rule without a condition excluding already HTTPS requests fires on its own redirect target forever). Outbound rules operate on the response (headers/body) rather than the request, useful for fixing up absolute URLs a proxied backend emits, but they force full response buffering, so never use them on streaming endpoints (SSE, chunked transfer), exclude those via a preCondition.

The Kerberos double hop trap: your app authenticates the user fine via Windows Auth, but when it tries to call a second backend (SQL Server, another service) using that identity, it fails. The DC issues a Kerberos ticket scoped to the IIS SPN; forwarding that identity to a second hop requires a fresh ticket for the second service's SPN, which by design cannot be reused, IIS alone cannot grant this. Fix via Constrained Delegation (KCD) configured in AD (recommended, scoped to specific target SPNs), Resource Based Constrained Delegation (configured on the target side), or, simplest and most common, avoid impersonation entirely and connect to the backend as a dedicated service account, passing only the username for display/audit.

Prove it: Configure Windows Authentication on an intranet app and confirm the authenticated principal flows to the app (e.g., a endpoint), then author a URL Rewrite ruleset that canonicalizes the host and path and redirects legacy URLs; explain precisely when a request is redirected versus rewritten, and the Kerberos delegation pitfall.

Level 9, Logging, Diagnostics, and Failed Request Tracing.

Capability: Read W3C logs and substatus codes diagnostically, write targeted Failed Request Tracing rules, capture ANCM startup diagnostics, and produce an evidence based root cause.

Concept cluster: W3C access logs (fields, rotation, forensics); HTTP.sys logging vs. IIS logging; status/substatus code families; Failed Request Tracing (FRET/FREB) rules; ETW/Event Log signals; ANCM stdout and diagnostic logs; correlating IIS and application logs.

Teaching.

Think of IIS as an airport with sequential checkpoints. Without logging you only know "someone didn't board." Each diagnostic layer answers a progressively sharper question: W3C access logs say a request arrived and what happened to it; status/substatus codes say roughly which gate rejected it; Failed Request Tracing says exactly which module, at what millisecond offset, and why; ANCM stdout/debug logs say what the ASP.NET Core process itself saw at startup; application logs say what happened inside your code.

W3C access logs write one line per completed request under, one directory per site, a very common mistake is grepping the wrong site's directory on a multi site server. Beyond the defaults (date, time, client IP, method, URI stem/query, status, substatus, time taken), enable, (critical on multi site servers), and body size fields for real forensics. Logs default to UTC, a frequent correlation bug is comparing them against local time Event Viewer entries or app logs without accounting for the offset. Logging is buffered by default (flush manually with if you need to guarantee capture before a crash). Rotation is time or size based; IIS never deletes old logs itself, that's on you.

Status vs. substatus: the substatus is IIS's own addition and is never sent to the client, it only appears in logs and local error pages. Key families to have memorized:
401.x (auth failure): 401.1 credentials rejected; 401.2 logon type/negotiation failed; 401.3 NTFS ACL denies the authenticated user (check, an anonymous request denied here means grant IUSR, not some other account); 401.4/401.5 rejected by a filter/ISAPI app.
403.x (forbidden): 403.4 SSL required; 403.6 IP rejected; 403.14 directory listing denied; 403.18 wrong app pool.
500.x (server error): 500.19 is the config error trap, always means web.config is malformed or references a locked/unrecognized section (e.g., a section when the URL Rewrite module isn't installed at all, IIS then treats the whole section as unknown and locked). 500.30, 500.38 are the ANCM family, each pinpoints a distinct ASP.NET Core startup failure stage (500.30 in process start failure, 500.33 handler load failure, 500.37 startup timeout, 500.38 app DLL not found, etc.), seeing any of these means go straight to ANCM diagnostics.

Failed Request Tracing (FRET/FREB) is IIS's most powerful and most underused tool. A rule defines a URL pattern, a status code condition, and which pipeline providers to capture. Crucially, FRET evaluates every matching request but only writes the trace file if the status condition is met, so you can safely leave a rule enabled on production with negligible overhead, since only actual failures cost disk I/O. The output is a timestamped XML trace of every pipeline event the request touched; look specifically for the MODULE SET RESPONSE ERROR STATUS event, it names the exact module that set the error and why. Always cap the max file count (50, 100) to avoid silently filling the disk if you forget to disable a broad rule.

ANCM diagnostics for ASP.NET Core startup failures: enable with a stdoutLogFile path, but the directory must already exist and the pool identity must have write access, since ANCM will not create the directory itself and silently produces nothing if it's missing. For deeper insight into what ANCM itself did (not your app), the debugLevel/debugFile handlerSettings attributes write a verbose trace of process launch and port handshake steps, invaluable for a 500.37 timeout where you're not even sure the process launched. Always disable both after capturing what you need, they cost meaningful I/O and can fill disks in a crash loop.

Correlating logs across layers requires a shared identifier, a custom correlation ID response header your app emits, logged as a custom IIS field, or (loosely) timestamp matching accounting for the window and UTC offset.

The diagnostic discipline: read the IIS log first (status/substatus/time taken tell you if IIS rejected it before the app ran, or the app hung), then the Event Log (pool crashes, ANCM startup events), then enable FRET only if still unclear, then ANCM stdout if 500.3x. Write a one paragraph root cause statement before changing anything: "At time, a method request to URL returned status.substatus. FRET shows module set the error at elapsed ms because reason. Root cause: X. Fix: Y."

Prove it: Reproduce a failing request, use status/substatus plus a targeted FRET rule to pinpoint exactly which pipeline stage or module caused it; for an ASP.NET Core app, capture and read ANCM startup diagnostics; produce a written root cause from the evidence.

Level 10, Performance, Hardening, and Production Architecture.

Capability: Tune caching/compression, right size pools, layer DoS defenses, harden attack surface, and deploy a reproducible, source controlled configuration to a web farm.

Concept cluster: output and kernel (HTTP.sys) caching, static vs. dynamic compression, connection/keep alive tuning; pool sizing, web gardens, when concurrency helps or hurts; request limits, timeouts, Dynamic IP Restriction/request filtering as DoS defenses; attack surface reduction (unused modules, server header suppression, least privilege identities, locked config); web farms with shared configuration and ARR; a defensible, source controlled hardening baseline. (Keep specific limits/thresholds qualitative, verify against current docs and your workload.)

Teaching.

Every knob in this level should be justifiable in exactly one word: performance, availability, or security. If you can't say which, don't touch it.

Caching has two layers you must keep straight. HTTP.sys kernel mode caching serves eligible responses entirely from kernel space, bypassing w3wp.exe entirely, substantial throughput gains for static/rarely changing content, but eligibility rules exclude authenticated responses and (by default) requests with query strings. The output cache (user mode, inside the IIS pipeline) caches the result of executing a handler, appropriate for dynamic content stable for a short window (a DB backed page refreshing every 30 seconds). Target the right layer: large static binaries becomes kernel cache; short lived dynamic API responses becomes output cache; anything that must never be stale becomes bypass both and set in the app.

Compression comes in two flavors with opposite cost profiles. Static compression runs once per file and caches the compressed copy, CPU cost paid once, savings permanent. Dynamic compression re compresses on every response, a CPU for bandwidth trade that is favorable on CPU underloaded servers sending large payloads, and actively harmful on CPU saturated servers under load (a classic hardening pitfall: enabling dynamic compression blind, without measuring CPU headroom first, makes response times worse not better). Limit dynamic compression to MIME types that actually benefit  and exclude already compressed types.

Pool sizing and web gardens: a web garden  runs multiple worker processes for one pool. This is incompatible with in process ASP.NET Core hosting, IIS will start multiple w3wp.exe instances but only one actually hosts Kestrel/IISHttpServer, so requests routed to the others fail with 502/503, silently. Out of process web gardens just create multiple redundant proxies to the same Kestrel, overhead with no benefit. The correct lever for modern.NET is almost always: one pool, one worker process, adequate cores, Kestrel/async managing its own concurrency. If you need horizontal scale, add farm nodes, not processes within a pool.

Request Filtering and Dynamic IP Restriction are the cheapest possible defenses because they run before any handler executes, no application code runs at all. Request Filtering blocks unneeded verbs (deny TRACE), oversized URLs/query strings/bodies, disallowed extensions (, ), and dangerous sequences. Set limits from observed traffic (check / in your logs first) rather than round numbers, a classic post deploy outage is capping maxAllowedContentLength at 1MB and then discovering legitimate 5MB profile photo uploads. Dynamic IP Restriction watches per IP request rates and temporarily blocks abusive sources, not a WAF replacement, but built in and free, stopping the crudest enumeration/brute force patterns at the edge.

Attack surface reduction: every loaded module is both executable code in the pipeline (a vulnerability surface) and, via response headers, a fingerprint. Remove modules you don't use, WebDAV, CGI, ISAPI extensions, Server Side Includes, unused auth providers, but do this one at a time with regression testing between each removal, since a module can have a silent dependency (e.g., Windows Auth used by just one admin health check endpoint) that breaks invisibly if pulled without checking. Suppress the header (removeServerHeader, IIS 10+ only, verify version support before relying on it), and /, free removals of an attacker's free billboard.

Least privilege pool identity, ranked worst to best: LocalSystem (never), NetworkService/LocalService (rarely correct, shared blast radius across pools), ApplicationPoolIdentity (the correct default, no inherent rights beyond what's explicitly granted), or a dedicated gMSA when genuine network identity needs exist (Kerberos delegation, Windows auth SQL). Grant read only on content, write only on the specific subfolders the app writes to (logs, uploads), never modify rights on the whole site root.

Web farms and shared configuration: Shared Configuration exports applicationHost.config to a UNC share that every farm node reads, so a change on one node propagates everywhere, but the encryption key for secure config sections must be identical across all nodes, or a re imaged node silently fails to decrypt shared config and drifts. Application Request Routing (ARR) turns an IIS instance into a reverse proxy/load balancer with health probing and optional session affinity (prefer stateless apps over affinity where possible). Content itself (binaries, static assets) must also stay identical across nodes, via a UNC share, DFSR replication, or a CI/CD deploy pipeline; shared config alone does not solve this.

Configuration as text, the end goal of this entire ladder: everything above lives in XML, applicationHost.config at the machine level, web.config per application. A production deployment should be captured as a repeatable PowerShell script (using WebAdministration/IISAdministration modules) that can take a bare Windows Server with IIS installed and reproduce pools, bindings, modules, security settings, compression, and caching with zero manual GUI steps, checked into source control, redeployable identically to a second node. Never commit raw applicationHost.config to a shared/public repo unredacted, it can contain hashed/encrypted credentials; use the config export wizard's encryption and store the key in a secrets vault.

Prove it: Take a working app and produce a documented production baseline: enable appropriate caching/compression, set request filtering and rate limits, strip unused modules and identifying headers, enforce least privilege pool identity, and capture the entire configuration as text redeployable identically to a second farm node, defending each choice as performance, availability, or security.

Glossary.

ANCM (ASP.NET Core Module), Native IIS module (aspnetcorev2.dll) bridging IIS's pipeline to an ASP.NET Core app. Installed via the Hosting Bundle.

ANCM stdout Log, File where ANCM writes the hosted process's stdout before the app is fully started; the fastest way to see unhandled startup exceptions.

Anonymous Authentication, Accepts unauthenticated requests under the anonymous user identity (IUSR by default). Enabled by default.

appcmd, CLI admin tool at; reads/writes the same config as the GUI and reports merged effective config.

Application, Unit within a Site mapping a URL path prefix to a physical directory, running in one designated Application Pool. Has its own config root.

Application Pool, Isolated container running one or more applications inside one or more Worker Processes; the primary fault/security isolation unit.

ApplicationPoolIdentity, Auto created virtual account per pool, minimal privilege, no password to manage. The correct default.

Application Request Routing (ARR), IIS extension providing HTTP load balancing, health monitoring, and reverse proxy across a farm; typically paired with URL Rewrite.

applicationHost.config, Master IIS config file at. Defines all sites, pools, and delegation rules.

Authorization Rules, access control entries allowing/denying by user/role, evaluated top to bottom, first match wins.

Basic Authentication, Base64 encoded credentials in the Authorization header; must be paired with HTTPS.

Binding, tuple telling IIS which incoming connections belong to a site.

Centralized Certificate Store (CCS), Shared UNC folder of certificates for farms; IIS matches hostname to filename automatically.

Certificate Rotation, Replacing an expiring/compromised cert without downtime: import new becomes rebind by thumbprint becomes verify becomes remove old.

Certificate Store, Windows repository for X.509 certs; IIS references Local Machine Personal by thumbprint.

Cipher Suite, Named TLS algorithm bundle; ordering/enablement controlled at the Schannel/OS level, not in IIS.

Client Certificate Mapping, Client presents an X.509 cert in the TLS handshake; IIS maps it to a Windows account.

Configuration Inheritance, Settings merge from applicationHost.config down through site/app/subdirectory web.config, child overriding parent unless locked.

Dynamic Compression, Per request response compression for non precompressible content; CPU cost per request.

Dynamic IP Restriction, Auto blocks/challenges IPs exceeding configured request rate thresholds.

Failed Request Tracing (FRT/FREB), Records a full XML pipeline event trace for requests matching configured criteria (status, time, severity).

Feature Delegation, Mechanism deciding which web.config sections app owners may override (Locked//).

Forwarded Headers, //, carrying real client IP/scheme/host through a reverse proxy; consumed via UseForwardedHeaders.

Handler Mapping, Rule mapping a URL pattern/extension to a specific handler (managed, FastCGI, CGI, static file).

Host Header, The request header; used by HTTP.sys to route among sites sharing an IP/port.

Hosting Bundle, Installer providing both.NET Runtime and ANCM in one step; required for IIS hosting (SDK alone is insufficient).

HSTS, header instructing browsers to use HTTPS exclusively for a duration.

HTTP.sys, Kernel mode HTTP listener handling raw connections, TLS offload, HTTP parsing, and kernel mode caching beneath IIS.

HTTP Status and Substatus Codes, IIS's secondary numeric field narrowing the cause of a status (e.g., 404.7 = extension denied by request filtering).

IIS (Internet Information Services), Microsoft's built in Windows web server platform.

IIS Manager (inetmgr), GUI MMC snap in for administering IIS; writes to applicationHost.config/web.config.

Idle Timeout, Pool setting shutting down the worker after N minutes of no requests (default 20); causes cold start on next request.

In Process Hosting, ASP.NET Core hosting model where the app runs inside w3wp.exe via ANCM/IISHttpServer; no loopback hop.

Inbound Rule (URL Rewrite), Rule inspecting the incoming request URL/headers/variables; can rewrite, redirect, or stop the request.

Integrated Pipeline, IIS 7+ architecture merging native and managed request processing into one unified ordered pipeline.

Kerberos / NTLM / Negotiate, Windows auth protocols; Negotiate tries Kerberos (ticket based, supports delegation, needs SPN) first, falls back to NTLM (no delegation).

Kerberos Double Hop, The scenario where a second authenticated hop needs delegation; requires explicit Constrained/Resource Based Delegation config.

Kernel Mode Caching, HTTP.sys feature storing eligible responses in kernel memory, served without entering user mode IIS.

Kestrel, Cross platform in process HTTP server built into ASP.NET Core; replaced by IISHttpServer in in process hosting.

Least Privilege Hardening, Running IIS components with minimum needed Windows permissions: ApplicationPoolIdentity, read only content ACLs, no unused modules.

Managed Module.NET module (IHttpModule) running in the Integrated Pipeline with full ASP.NET lifecycle access.

Module, Pluggable pipeline component handling a cross cutting concern for every request in scope.

Native Module, Unmanaged C/C++ pipeline module; higher performance, no CLR overhead.

No Managed Code, Pool CLR setting telling IIS not to load any CLR; required for ASP.NET Core pools (ANCM manages its own runtime).

Out of Process Hosting, ASP.NET Core model where the app runs in a separate dotnet.exe, with ANCM reverse proxying to it over loopback.

Outbound Rule (URL Rewrite), Rule modifying the HTTP response (body/Location header); requires buffering, incompatible with streaming.

Output Caching, IIS feature storing a full handler generated response (user mode or kernel) keyed by URL/query/headers/vary.

Overlapped Recycle, Default recycle mode: new worker starts and is ready before the old one is terminated, for near zero downtime recycling.

Pool Recycling, Periodic/triggered replacement of a pool's worker process; clears in memory state, resets handles/leaks.

Redirect vs Rewrite, Redirect sends a 3xx to the client (address bar changes, new request); Rewrite silently substitutes the URL IIS processes internally (transparent).

Request Filtering, Blocks malformed/oversized/disallowed requests before any handler runs (URL length, verbs, extensions, body size).

Reverse Proxy, A server (IIS via ARR/URL Rewrite) forwarding client requests to back end servers and relaying responses.

Schannel, Windows TLS implementation; all HTTPS handshakes and cipher/protocol negotiation happen here, governed OS wide, not per IIS site.

Section Locking, (or schema default Deny) preventing child web.config from overriding a section; produces 500.19 if violated.

Server Certificate, X.509 cert bound to an HTTPS binding, presented during the TLS handshake; referenced by thumbprint.

Server Name Indication (SNI), TLS extension carrying the target hostname in plaintext during ClientHello, enabling per hostname certificate selection on one IP.

Site, Top level IIS container grouping Applications, associated with one or more Bindings.

system.webServer, XML section group (in both config files) holding all IIS specific settings: modules, handlers, rewrite, security, compression.

TLS / HTTPS Binding, A binding using https, associating IP/port/hostname with a certificate thumbprint, registered with HTTP.sys.

URL Rewrite, Extension module evaluating request URLs/variables against patterns to rewrite, redirect, set headers, or abort.

Virtual Directory, Name to physical path alias within an Application; no own pool, no own config boundary.

W3C Logging, Default IIS access log format: one line per request with fields like status, substatus, time taken, bytes.

Web Farm / Shared Configuration, Multiple IIS servers behind a load balancer sharing one applicationHost.config via a UNC path.

Web Garden, Pool configuration with multiple worker processes for the same pool; breaks in process ASP.NET Core and in memory state assumptions.

web.config, Per application XML file overriding/extending inherited IIS (and, for classic ASP.NET, system.web) configuration.

Windows Authentication, Kerberos/NTLM based auth using Windows domain/local accounts without a credential prompt on intranet clients.

Worker Process (w3wp.exe), User mode executable hosting one or more applications for a pool and executing the IIS pipeline; runs under the pool identity.

Verify version specific defaults, exact limits, registry paths, and current cipher/protocol recommendations against up to date Microsoft IIS documentation, this guide teaches the durable architecture, which changes far more slowly than the specific numbers.


Part 5. Iis Mental Model And First Site.

What IIS Actually Is, and Your First Hosted Site.
Stop treating IIS as magic: IIS is a process manager and request router that maps incoming network bytes to files or code, and every step of that journey is a named, configurable object you own.

Tier: Beginner Lesson handle: Install the IIS role/feature on a Windows machine, create one new site bound to a port, point it at a folder of static files, browse to it from another machine on the network, and explain out loud the path a request took from browser to file.

Intuition.

Imagine a hotel. When a guest arrives at the lobby and says "I'd like room 412," a concierge checks a master registry, leads them to the correct floor, unlocks the right door, and hands them whatever is inside the room. The concierge does not live in the room. The concierge does not care what is in the room. The concierge's entire job is: accept an arrival, match it against a registry, route it to the right place.

IIS is that concierge.

Your browser is the guest. The HTTP request is the guest saying "I want this URL." IIS holds the registry of sites, applications, and paths. It inspects the incoming request, the hostname, the port, the URL path, finds the matching entry in its registry, and hands off to whatever is responsible for producing a response: a folder of files, a running application, a.NET handler.

What makes this worth understanding deeply is that every part of the concierge's job is a named, inspectable, configurable object. Once you see those objects, and you will, in inetmgr, in config files, and in event logs, IIS stops being a black box you "publish to" and becomes a system you control.

The three objects you will live in for the rest of this guide are:
Site, the front door. Bound to one or more IP/port/hostname combinations.
Application, a logical unit of code or files within a site, mapped to a URL prefix.
Application Pool, the worker process that actually runs. The application pool is where memory, identity, and isolation decisions live.

Right now, they probably sound abstract. By the end of this lesson they will be concrete: you will have created one of each, you will have browsed a real page through them, and you will be able to point at each one in the GUI and describe its job.

What's Actually Happening.

IIS as a Windows Role.

IIS is not a third party download. It ships as a Windows Feature (on client editions like Windows 10/11) or a Windows Server Role (on Server editions). When you enable it, Windows installs several things:
HTTP.sys, a kernel mode driver that owns the TCP ports and accepts raw HTTP connections. HTTP.sys is the actual socket listener. It runs at the kernel level, which is part of why IIS can survive application crashes without the port disappearing.
WAS (Windows Activation Service), a service that reads the IIS configuration and manages the lifecycle of worker processes (w3wp.exe). WAS is what starts a new worker process when a request arrives for a pool that isn't running, and what kills idle processes when they time out.
W3SVC (World Wide Web Publishing Service), coordinates with HTTP.sys to route requests to the right worker process.
w3wp.exe, the actual worker process. One per application pool (by default). This is where your application code runs.
IIS Manager (inetmgr.exe), the GUI. A local console application that reads and writes the IIS configuration store.

These are all distinct processes and services with distinct jobs. When someone says "IIS crashed," they usually mean a w3wp.exe crashed, not HTTP.sys, not WAS. HTTP.sys almost never crashes because it does so little. w3wp.exe crashes because application code does things that kill processes: stack overflows, unhandled exceptions, out of memory. The layering is intentional: your application dying should not take down the OS's ability to answer HTTP requests.

The Configuration Store.

IIS stores its configuration in XML files. The master file is applicationHost.config, located at. Every site, application, pool, binding, and module registration lives in this file. Child applications can have their own web.config files that extend or override selected settings from the parent. This distributed model, with inheritance and lock down, is a significant topic that Lesson 5 covers in full. For now, just know: the GUI is writing XML. You can read and edit that XML directly.

What Happens When a Request Arrives.

Here is the full path from browser to file for a simple static HTML response:
Your browser resolves the hostname to an IP address (DNS or the hosts file).
Your browser opens a TCP connection to that IP on the specified port.
HTTP.sys receives the SYN packet and completes the TCP handshake at the kernel level. No user mode code has run yet.
HTTP.sys reads the request from the socket, parses the HTTP headers, and matches the incoming host header + port against its URL reservation table (populated from applicationHost.config by WAS at startup).
HTTP.sys queues the request to the appropriate application pool's kernel mode request queue.
The w3wp.exe worker process for that pool picks the request off the queue. If no worker process is running, WAS launches one first.
The worker process runs the request through the IIS integrated pipeline, a sequence of modules (authentication, authorization, URL rewrite, static file handler, etc.). Each module gets a chance to inspect or modify the request and response.
The StaticFileModule (for a plain HTML file) maps the URL path to a physical file path on disk, reads the file, and writes it into the response buffer.
The response travels back through the pipeline and then back through HTTP.sys to your browser.

The critical insight: step 1 3 happen entirely in the kernel. Steps 6 9 happen in a user mode process that can die without affecting the kernel's ability to accept the next connection. This architecture is why IIS is considered a production grade web server rather than a development toy.

Steps 1 3 (kernel) can never be taken down by an application crash in steps 6 9 (user mode), that separation is the architecture.

Sites, Applications, and Application Pools as Objects.

A Site is the unit of binding. A site says: "I listen on port 80, on all IP addresses, for the hostname myapp.local. Everything under that namespace belongs to me." A single site can have multiple bindings (HTTP on 80, HTTPS on 443, or multiple hostnames). A site always contains at least one application, the root application, mapped to.

An Application is the unit of code boundary. An application says: "I own the URL path under this site, and I run in application pool ApiPool." Applications are how you put multiple codebases under one hostname without them sharing a process or a configuration root. The root application  is created automatically when you create a site. You add more applications when you need more isolation, more on this in Lesson 2.

An Application Pool is the unit of process isolation. A pool says: "I am a worker process (or a set of them) running as a specific Windows identity, with specific memory and time limits, recycled on a specific schedule." When you change an application's pool, you change what process runs it, what account it runs as, and what isolation boundary it sits behind. Multiple applications can share one pool (they run in the same process, less isolation) or each get their own pool (more isolation, more resource overhead).

The crucial realization for beginners: when something goes wrong, the answer is almost always found in one of these three objects. The site has the wrong binding. The application points at the wrong physical path. The pool is running as an identity that can't read the files. Understanding the three objects tells you where to look.

The Workflow (Copy This).

This procedure gets IIS installed, a site created, and a static file served to another machine on your network. Perform every step in order. Each step ends with a verification check, do not skip them.

Step 1, Enable the IIS Role/Feature.

On Windows 10 or 11 (desktop):
Open Turn Windows features on or off (search for it in Start, or run OptionalFeatures.exe).
Expand Internet Information Services.
Check the top level checkbox. Windows will pre select the minimum set of features.
Also expand Internet Information Services World Wide Web Services Application Development Features and check ASP.NET 4.x (you will not use it today, but having it installed avoids surprises in later lessons).
Click OK and wait for the installation to finish. Windows may ask you to reboot; do so if prompted.

On Windows Server:
Open Server Manager.
Click Manage Add Roles and Features.
Choose Role based or feature based installation, then select your server.
On the Server Roles page, check Web Server (IIS).
Accept the additional features it requires (Management Tools, etc.).
On the Role Services page, accept the defaults. Check ASP.NET 4.x under Application Development as above.
Click Install and wait.

Verify: Open a browser on the same machine and navigate to. You should see the IIS default welcome page, a blue page that says "Internet Information Services." If you see this, IIS is installed, HTTP.sys is listening on port 80, and the Default Web Site is serving the default content. If you see a connection error, check that World Wide Web Publishing Service (W3SVC) is running in services.msc.

Step 2, Open IIS Manager.
Press Win + R, type inetmgr, press Enter.
Alternatively: Start search "IIS" open Internet Information Services (IIS) Manager.
The left hand panel is the Connections tree. You will see:
Your machine name at the top.
Application Pools, the list of pools.
Sites, the list of sites. You should already see Default Web Site here.
Click on Default Web Site in the Connections tree. The center panel changes to show the site's feature tiles. The right hand Actions panel shows things you can do to it.
Click on Application Pools in the Connections tree. You should see at least DefaultAppPool listed. This is the pool the Default Web Site runs in.

Spend a minute just clicking around. Click on DefaultAppPool in the Application Pools list, the Actions panel on the right shows Start, Stop, Recycle, Basic Settings, and Advanced Settings. Every knob you will ever turn on a pool is accessible through Advanced Settings. You do not need to know what all of them do today; just notice they exist.

Verify: You can see the Connections tree, Application Pools, and Sites. The Default Web Site is in a Started state (a small green arrow or "Started" label in the Sites list).

Step 3, Create a Folder of Static Files.

On your C: drive (or wherever you prefer), create the following structure:

Open index.html in any text editor and paste:

Open about.html and paste:

Save both files.

Verify: In File Explorer, you can see both files at. The files are not empty.

Step 4, Create a New Application Pool.

You will create a dedicated pool for this site. Giving each site its own pool is the correct habit, it provides process isolation.
In IIS Manager, click Application Pools in the Connections tree.
In the Actions panel on the right, click Add Application Pool.
Fill in:
Name: FirstSitePool.NET CLR Version: (you are serving static files; no.NET runtime is needed)
Managed Pipeline Mode: Integrated
Click OK.

You should see FirstSitePool appear in the Application Pools list with status Started.

Verify: FirstSitePool is listed and its status is Started. If it shows Stopped, right click it and choose Start. If it immediately stops again, check the Windows Event Log under Windows Logs Application for errors.

Step 5, Create the New Site.
In IIS Manager, right click Sites in the Connections tree and choose Add Website.
Fill in the dialog:
Site name: FirstSite
Application pool: Click Select. and choose FirstSitePool. Click OK.
Physical path:
Binding Type: http
IP Address:
Port:
Host name: leave blank (for now)
Click OK.

The site will appear in the Connections tree under Sites.

Why port 8080? Port 80 is already taken by the Default Web Site. Rather than fight over it today, you are putting your site on a different port. In real deployments you use host headers to share port 80 across many sites, Lesson 4 covers this fully.

Verify: In the Sites list, FirstSite shows status Started. Open a browser on the same machine and navigate to. You should see the "Hello from IIS" page. If you see a directory listing instead of your page, check that the file is named exactly index.html (not Index.html, not index.htm). If you see a 403 Forbidden error, proceed to the Pitfalls section, this is a permissions issue.

Step 6, Browse to It from Another Machine.

This step confirms that IIS is serving over the network, not just to localhost.
Find your machine's IP address. Open PowerShell and run:

Note the address (something like ).
Open Windows Firewall. Run wf.msc or search for Windows Defender Firewall with Advanced Security.
In the left panel, click Inbound Rules.
Click New Rule in the right panel.
Choose Port, click Next.
Choose TCP, enter 8080 in Specific local ports, click Next.
Choose Allow the connection, click Next through the remaining pages, and name the rule.
Click Finish.

Now from another machine on the same network (or from a VM on the same host), open a browser and navigate to. You should see the "Hello from IIS" page.

Verify: The other machine loads the page. Both the index.html page and the link work.

Step 7, Narrate the Request Path Out Loud.

Close the browser. Now do this exercise: open index.html in a browser again, and narrate what happened, step by step, in your own words. Use the following prompts:
"The browser turned the hostname into an IP address by."
"The TCP connection arrived at the machine and was accepted by."
"HTTP.sys matched the request to FirstSite because."
"WAS ensured the worker process was running by."
"The worker process found the file at."
"The StaticFileModule returned the file because."

If you can narrate this fluently, you have internalized the mental model. If any step feels fuzzy, re read the "What's Actually Happening" section above.

Produce the Artifact.

At the end of this lesson you should have:
A running IIS installation, verified by returning the IIS welcome page.
An application pool named FirstSitePool, visible in IIS Manager, status Started.
A site named FirstSite, bound to port 8080, physical path, running in FirstSitePool.
Two static files, index.html and about.html, served correctly from a browser on the same machine and from another machine on the network.
A firewall rule, allowing inbound TCP on port 8080.

This is the minimum deliverable. If all five are in place and working, you have completed the lesson.

Additionally, in IIS Manager, click on FirstSite in the Connections tree and then click Basic Settings in the Actions panel. Take note of the dialog: it shows the physical path and the application pool. This dialog is the single most useful sanity check when a site is behaving strangely, it confirms what path IIS is reading files from and what pool is running them.

Pitfalls.

Pitfall 1: 403 Forbidden on a static file you can see in File Explorer.

Symptom: You browse to and IIS returns a 403.2 (Directory Listing Denied) or 403.14.

Cause (most common): The default document is not configured, or the file is not named what IIS expects. IIS will not return a directory listing by default, and it will not guess your file's name.

Fix: In IIS Manager, click FirstSite, then double click Default Document in the feature tiles. Verify that index.html is in the list (it should be by default). If it is there and you still get a 403, check that the file on disk is actually named index.html, Windows is case insensitive but IIS's default document list is case sensitive on some configurations.

Secondary cause: The application pool identity does not have read access to the physical path. The default pool identity is ApplicationPoolIdentity, a virtual account whose effective name is. This account must have Read permission on. If you created the folder somewhere unusual (like ), Windows will have restricted NTFS permissions there.

Fix for permissions: Right click the folder in File Explorer Properties Security Edit Add. Type, click Check Names, click OK. Grant Read & Execute. Click OK.

Pitfall 2: Port conflict, site won't start because port 8080 is already in use.

Symptom: When you create the site or try to start it, IIS Manager shows an error about a binding conflict, or the site immediately shows Stopped status.

Cause: Another application (another IIS site, a local development server, a proxy, an app you forgot about) is already listening on port 8080.

Fix: Find what is using port 8080:

The last column is the PID. Open Task Manager, find that PID, and identify the process. Either stop that process or change your site to a different port (8090, 8100, etc.). Right click your site in IIS Manager and choose Edit Bindings to change the port.

Pitfall 3: The other machine can't reach the site, firewall.

Symptom: works fine but times out from another machine.

Cause: Windows Defender Firewall is blocking inbound connections on that port, even though IIS is listening.

Fix: Follow Step 6 of the workflow to create the inbound firewall rule. If you already created it and it still doesn't work, double check that the rule is Enabled (open wf.msc, find the rule in Inbound Rules, confirm the checkbox is checked). Also confirm you are using the correct IP address, if your machine has multiple network interfaces (Ethernet and Wi Fi, or a VPN adapter), make sure you are browsing to the right one.

Pitfall 4: IIS Manager shows the site as Started but the browser gets "connection refused".

Symptom: The site status in IIS Manager is Started, but the browser returns a connection refused error, not an IIS error page.

Cause: Something is wrong below the IIS level, HTTP.sys is not listening on that port. This can happen if WAS failed to register the URL with HTTP.sys, which usually happens when the applicationHost.config file is malformed.

Fix: Open PowerShell as Administrator and run:

Look for an entry for port 8080. If there is none, try stopping and starting the World Wide Web Publishing Service. If the site still won't listen, check the Windows Event Log under Windows Logs System for errors from HTTP.sys or WAS.

Pitfall 5: You enabled IIS but the Default Web Site is stopped.

Symptom: You browse to after installation and get a connection refused, not the IIS welcome page.

Cause: Either W3SVC is not running, or the Default Web Site was manually stopped.

Fix: Run in an Administrator command prompt. Then in IIS Manager, right click Default Web Site and choose Start. If starting it fails, the most likely reason is that something else is already on port 80 (Skype historically squatted on port 80, as does some antivirus software). Use to identify the process.

Pitfall 6: Confusion between "site" physical path and "application" physical path.

Symptom: You set the physical path on the site and files are not found, or vice versa.

Cause: When you create a site, you also create the root application  simultaneously. The physical path you enter in the Add Website dialog is actually the root application's physical path, not a property of the site object itself. This is a subtle but important distinction that Lesson 2 will explain, the site is just a binding container; the applications inside it hold the physical paths.

Fix for now: If you need to change the physical path, click on your site in the Connections tree, then click Basic Settings in the Actions panel. The path shown there is the root application's path. Change it there.

Terms Used.

HTTP.sys
A kernel mode driver built into Windows that listens on TCP ports and accepts HTTP connections. It is the actual socket listener underneath IIS. Because it runs in the kernel, it is isolated from user mode application crashes.

WAS (Windows Activation Service)
A Windows service that reads applicationHost.config and manages the lifecycle of IIS worker processes (w3wp.exe). WAS starts worker processes on demand and shuts them down when idle.

W3SVC (World Wide Web Publishing Service)
A Windows service that coordinates URL routing between HTTP.sys and the appropriate worker process. It is the user mode counterpart to the kernel mode URL queue that HTTP.sys maintains.

w3wp.exe
The IIS worker process. One instance runs per application pool (by default). This is where your application code and IIS pipeline modules execute.

applicationHost.config
The master IIS configuration file, located at. Contains all site, application, pool, binding, and module definitions. The IIS Manager GUI reads and writes this file.

Site
An IIS object that owns one or more network bindings (IP + port + optional hostname). A site defines the "front door" of a web presence. Contains one or more applications.

Application
An IIS object mapped to a URL path prefix within a site (e.g., ). Defines the root of a code or content boundary and references an application pool. Has a physical path that the URL prefix maps to.

Application Pool
An IIS object that represents a worker process (or set of worker processes). Defines the Windows identity the process runs as, the.NET CLR version loaded (if any), recycling policy, and process limits. Multiple applications can share one pool.

Root Application
The application mapped to the path within a site. Always exists, created automatically when you create a site. The physical path you set for a site in the Add Website dialog is actually the root application's physical path.

Binding
A combination of protocol (http/https), IP address (or "All Unassigned"), port, and optional hostname that a site listens on. The binding is how IIS knows which incoming requests belong to which site.

Physical Path
The folder on disk that an application's URL root maps to. When IIS receives a request for, it appends about.html to the physical path and looks for a file there.

StaticFileModule
An IIS pipeline module that handles requests for static files (HTML, CSS, JS, images, etc.) by reading the file from disk and writing it into the response. Does not execute code.

Default Document
A list of filenames that IIS tries to serve when a request arrives for a directory path with no filename (e.g., or ). index.html, index.htm, default.html, and default.asp are common defaults. If none of the default document filenames exist in the folder, IIS returns a 403 (unless directory browsing is enabled).

inetmgr
The command to launch IIS Manager (inetmgr.exe). The graphical administration console for IIS.

ApplicationPoolIdentity
The default Windows identity that an application pool runs as. It is a virtual account, automatically created per pool, with the effective username. It has low privilege and no network access by default, which is why it must be explicitly granted NTFS read permissions on the physical path.

Going Deeper.

What to Study Next.

Understand the XML underneath the GUI. Open in a text editor (run the editor as Administrator, or copy the file out first). Find the section. Read the XML for FirstSite. You will see your binding, your physical path, and your pool name expressed as plain XML attributes. Every click in IIS Manager is a write to this file. Knowing the raw format makes troubleshooting dramatically faster, and enables configuration as code via PowerShell or IIS CLI tools like appcmd.

Understand NTFS permissions and pool identity in detail. The single most common IIS beginner mistake is a pool identity that cannot read its own files. Read about ApplicationPoolIdentity and the identity. Understand when you would choose one over the other, and how to verify the effective permissions with the icacls command.

Try appcmd. IIS ships with a command line tool at. Run to see your sites, to see your pools. Everything you did in the GUI today has a one liner equivalent. Getting comfortable with appcmd will save you when you have to configure IIS on a Server Core machine with no GUI.

Bridge to Lesson 2.

You now have one site with one root application serving one folder. But real deployments are rarely so simple: you have a marketing site at, an API at, and an admin panel at, three codebases, three teams, potentially three separate deployments, all under one hostname. In Lesson 2 (Sites, Applications, Virtual Directories, and the Containment Tree), you will learn exactly how IIS models this with nested applications and virtual directories, what an application boundary actually isolates, and why it matters that an application has its own web.config root while a virtual directory does not.


Part 6. Sites Apps Vdirs And The Tree.

Sites, Applications, Virtual Directories, and the Containment Tree.
The hierarchy is the design: every URL you serve maps to an explicit node in a tree, learn the tree and you control the behavior.

Tier: Beginner Lesson handle: Build one site that contains a root app plus a child application at (in a different pool) and a virtual directory at pointing to a folder outside the site root; demonstrate that each responds correctly and explain why and behave differently.

Intuition.

Picture a shopping mall. The mall itself is a building with an address, that is your site. Inside the mall, each store is a separate business: it has its own lease, its own staff, its own back room stockroom, and its own cash register system. One store can go bankrupt and close without affecting the others. That is an application. Now imagine a corridor that leads from the main atrium to a shared parking garage that is technically outside the building footprint, the garage exists independently, but the corridor gives you a path into it. That is a virtual directory.

The analogy holds further than you might expect:
The mall address (street + number) maps to IIS bindings (IP + port + host header). You learned those in lesson 1; lesson 4 goes deeper.
Each store's lease defines what the store can and cannot do with the shared building infrastructure. An application's pool identity defines what Windows accounts the worker process runs as.
The parking garage corridor does not give the garage its own lease. A virtual directory does not give its target folder its own application pool.

When you browse to, IIS walks the containment tree from left to right, matching URL segments to nodes, and the deepest matching application node is the one that handles the request. Everything after that application's path becomes the path info passed to the handler. If is a child application and is only a virtual directory, they look identical in the URL but behave completely differently in terms of isolation, configuration scope, and security context.

That difference is the entire point of this lesson.

What's Actually Happening.

The containment tree.

IIS organizes its objects in a strict parent child hierarchy stored in applicationHost.config:

Every site must have at least one application, the root application at the path. Every application must have at least one virtual directory, its own root virtual directory at. These are not optional; IIS creates them automatically when you create a site, and you must create them explicitly when you add a child application.

This means the minimum object you are always dealing with is:

Applications.

An application is a scope boundary. Concretely, it means:
Its own application pool. The worker process (w3wp.exe) that runs the root app and the worker process that runs can be completely different OS processes running under completely different Windows identities. If crashes, the root application keeps serving requests.
Its own configuration root. web.config files are inherited from parent to child in the URL hierarchy, but an application marks a boundary where certain locked settings cannot flow downward (you will explore locking in lesson 5). More immediately: an application's web.config at its physical root is authoritative for that application's subtree.
Its own session and in process state. Any in memory state, static variables, MemoryCache, in process session, is scoped to the worker process. Two applications in two pools cannot share that memory.
Separate recycle lifecycle. Recycling pool A does not touch pool B. This matters at 2 a.m. when you want to recycle a misbehaving microservice without blowing away sessions in the main site.

Virtual directories.

A virtual directory is just a name to path mapping. It has no pool, no process, no configuration boundary. It is literally a pointer that says "when a URL segment matches this name, look for files starting at this physical path."

A virtual directory is always owned by an application, it is a child of an application node, not a sibling. In the tree above, is a virtual directory inside the root application. That means:
Requests to are handled by the root application's worker process and pool.
The physical path of can be anywhere on disk, even a UNC share like, but the security identity that reads those files is the root application pool's identity, not some separate identity.
There is no separate web.config scope boundary at. Configuration from the root application flows straight through.

How a request walks the tree.

When a request for arrives:
IIS matches it to a site by binding (port + host header).
IIS walks the application list for that site, looking for the longest matching path prefix. matches, so the request is dispatched to the application.
Within that application, IIS strips the application path  and is left with. It looks for a virtual directory match inside, finding none, it uses the root virtual directory, which maps to the physical root of on disk.
The handler (static file handler, ASP.NET Core module, etc.) looks for relative to that physical root.

If instead the request is:
Same site match.
Longest matching application path: (the root application), because is not an application path, it is only a virtual directory name.
IIS strips from the path, leaving. It then checks virtual directories inside the root application and finds. It maps the remainder, logo.png, into the physical path that points to.
The static file handler reads logo.png from that physical path using the root application pool's identity.

This walk and match behavior is why a virtual directory feels seamless to the browser, the URL looks identical to a nested application path, but is entirely different internally.

Default documents.

Each application (not virtual directory) has a default document list. When a request arrives for a directory (a path ending in ), IIS checks for files matching that list in order. The default list typically includes index.html, default.html, default.asp, index.htm, and a few others, verify the current defaults in IIS Manager for your version. Each application can override or extend this list in its web.config using the section.

Virtual directories inherit the default document list from the application that owns them; they cannot independently override it unless they are promoted to applications (which changes their nature entirely).

The Workflow (copy this).

This procedure builds the tree described in the lesson handle: one site, a root application, a child application at in its own pool, and a virtual directory at pointing outside the site root. All steps use IIS Manager; PowerShell equivalents follow each major step.

Prerequisites: IIS is installed and you completed lesson 1. You have permission to create directories under or equivalent.

Step 1, Create the folder structure on disk.

Create three separate folders. Deliberately put the shared folder outside the site root to make the point about virtual directories:

Drop a simple HTML file in each so you can verify each path responds:

Step 2, Create a dedicated application pool for the child app.

In IIS Manager:
Expand the server node in the left pane.
Click Application Pools.
In the Actions pane on the right, click Add Application Pool.
Name it DemoApp2Pool. Leave the.NET CLR version and managed pipeline mode at defaults for now (lesson 3 covers these in depth).
Click OK.

PowerShell equivalent:

You now have two pools: DefaultAppPool (which you will assign to the root app) and DemoApp2Pool (for ).

Step 3, Create the site and its root application.

In IIS Manager:
Right click Sites and choose Add Website.
Fill in:
Site name: DemoSite
Application pool: DefaultAppPool (the root app gets this pool)
Physical path:
Binding: HTTP, port, leave host name blank (or use demosite.local if you have added a hosts file entry)
Click OK.

IIS automatically creates the root application and its root virtual directory pointing to. You did not have to do those manually; creating the site implied them.

PowerShell equivalent:

Step 4, Add the child application at /app2.

In IIS Manager:
Expand Sites becomes DemoSite.
Right click DemoSite and choose Add Application.
Fill in:
Alias: app2
Application pool: DemoApp2Pool from this is the key difference from a virtual directory
Physical path:
Click OK.

You will see app2 appear under DemoSite in the left pane with a slightly different icon than a virtual directory, it shows as an application (a globe icon, on most IIS versions).

PowerShell equivalent:

Step 5, Add the virtual directory at /shared.

In IIS Manager:
Right click DemoSite and choose Add Virtual Directory.
Fill in:
Alias: shared
Physical path:
Click OK.

Notice the dialog: there is no application pool selector. That is not an oversight, virtual directories do not have pools.

You will see shared appear under DemoSite with a folder icon (different from the app2 globe icon). This visual distinction in IIS Manager is your quick reminder of which is which.

PowerShell equivalent:

Note the parameter, the virtual directory is attached to the root application, not to the site or to app2.

Step 6, Verify all three paths respond.

Open a browser or use curl/PowerShell's:

Expected results:
returns "Root App, /"
returns "Child App, /app2"
returns "Hello from the shared virtual directory."

If returns 403 Forbidden, the application pool identity  does not have read permission on. Fix it:

Step 7, Confirm pool separation.

Open Task Manager becomes Details tab (or use PowerShell) while both the root app and have been accessed:

You will see two w3wp.exe processes. To confirm which pool each belongs to:

Output will show each worker process's PID alongside its pool name, DefaultAppPool and DemoApp2Pool listed separately. This is the concrete evidence of process isolation.

Step 8, Inspect the raw config.

Open in a text editor (requires admin). Search for DemoSite. You will find something like:

This XML is the ground truth. IIS Manager is just a GUI over this file. Notice:
is a child of the root, not a separate.
is a sibling element with its own applicationPool attribute.
Each has exactly one as its content root.

Stare at this XML for a moment. The distinction between and is right there in the element names. When you are debugging a misbehaving deployment at 11 p.m., knowing how to read this file directly, rather than clicking through IIS Manager, will save you.

Produce the Artifact.

The deliverable for this lesson is the running IIS configuration you built above, plus this reference card that you should keep for the remainder of the guide.

IIS Containment Reference Card.

Minimal web.config for the child app (to make the isolation tangible).

Place this at:

This overrides the default document list only for the application. The root application's default document list is unaffected. This is configuration isolation in action, the child application's web.config is authoritative for its own subtree.

Pitfalls.

Pitfall 1, Adding a virtual directory when you needed an application.

Symptom: You add as a virtual directory, drop an ASP.NET Core app there, and requests return 500 or the app silently falls back to the parent site's behavior. Or worse, it seems to work but shares sessions and in memory state with the root app.

Why it happens: A virtual directory has no application pool. The request is handled by the root app's worker process, which may not have the right configuration, bitness, or CLR version for your child app.

Fix: Right click the virtual directory in IIS Manager and choose Convert to Application. Assign it its own pool. This changes the element to an element in applicationHost.config and creates a root virtual directory inside it automatically.

Pitfall 2, Forgetting that the virtual directory path is relative to the application, not the site.

Symptom: You add a virtual directory named to a child application  thinking it will be accessible at, but it is actually at.

Why it happens: Virtual directories are children of applications, not of sites. The full URL path is the application path concatenated with the virtual directory alias. If you want to be accessible from the root, the virtual directory must belong to the root application.

Fix: In PowerShell, check which application a virtual directory belongs to:

The output shows both the application path and the virtual directory path. If the virtual directory is under but you wanted it under, delete it and re create it under the root application.

Pitfall 3, NTFS permissions on virtual directories pointing outside the site root.

Symptom: Requests to return 401 Unauthorized or 403 Forbidden even though the file clearly exists on disk.

Why it happens: IIS's built in application pool accounts  only have the default permissions granted to them when the pool is created. When the physical path is outside, the pool identity typically has no read rights at all.

Fix: Grant the correct pool identity read permission on the external folder:

The flag applies recursively. Use for read only access to objects and containers. Never grant more than needed, if the virtual directory is read only content, the pool identity does not need write or modify rights.

Pitfall 4, Assuming child application web.config inherits everything from the parent.

Symptom: You configure a custom HTTP header or a URL rewrite rule at the root application's web.config and expect it to apply to, but it does not (or vice versa: you expect isolation and find that a parent setting bleeds through).

Why it happens: IIS configuration inheritance is real but selective. Some settings are locked at the server level and cannot be overridden by a child application. Others flow freely down the hierarchy. Which is which depends on the lock attributes in applicationHost.config and the schema files in. Lesson 5 covers this in full detail.

Short rule of thumb for now: Security sensitive settings (authentication, request filtering) tend to be lockable and sometimes locked by default. Content shaping settings (default documents, custom errors, URL rewrite) tend to flow down unless deliberately locked.

Pitfall 5, The IIS Manager icon doesn't visually distinguish VDirs from Applications at a glance on older versions.

Symptom: You created what you think is an application but it behaves like a virtual directory, or you cannot figure out which nodes are applications and which are virtual directories.

Fix: Do not trust icons alone. Right click any node under your site and look at the context menu. Applications show "Basic Settings," "Advanced Settings," and "Manage Application" options. Virtual directories show "Basic Settings" and do not show "Manage Application." When in doubt, check applicationHost.config directly, the XML never lies.

Pitfall 6, Nesting applications inside applications without realizing the config implications.

Symptom: You have a root app at, an application at, and you add another application at. The app's configuration seems to override or conflict with unexpectedly.

Why it happens: Applications can nest. is a child of the site, not a child of in the config tree, all applications are siblings under, regardless of URL depth. But URL routing still walks longest prefix first, so a request to is dispatched to, not to. This is usually what you want. The surprise is when you expect 's web.config to govern requests, it does not, because is a separate application scope.

Fix: Design your application boundaries deliberately. If you want to inherit configuration from, consider whether should really be a separate application or just a folder inside the application. There is no automatic parent child relationship between sibling applications just because their URL paths nest.

Terms Used.

Site
The top level IIS object that groups one or more applications under a set of bindings (IP address, port, and optionally a host header). A site is not itself a request handler; it routes incoming connections to applications.

Application
A URL path scoped scope boundary inside a site. Has exactly one assigned application pool. Has its own configuration root (the web.config at its physical root). Requests dispatched to an application run in that application's pool's worker process.

Application pool
A named configuration that controls one or more w3wp.exe worker processes. Defines the process identity, CLR version, recycling policy, and more. Covered in depth in lesson 3.

Virtual directory
A name to physical path mapping that lives inside an application. It has no pool and introduces no configuration boundary. A request matched to a virtual directory runs in the owning application's pool.

Root application
The application whose URL path is within a site. Every site must have one. It is created automatically when you create a site.

Root virtual directory
The virtual directory whose path within an application is. It defines the physical folder that is the content root for that application. Every application must have one.

Containment tree
The hierarchical structure. This tree determines configuration inheritance, request routing, and security scope.

Alias
The URL segment name you assign to an application or virtual directory. has the alias app2. The alias combined with the parent application path forms the URL accessible path.

Default document
A filename IIS returns when a request targets a directory (bare path ending in ). Configured per application via the section. Each application maintains its own ordered list.

applicationHost.config
The master IIS configuration file at. Contains the full site, application, and virtual directory tree in XML. IIS Manager writes to this file; you can edit it directly with admin rights.

w3wp.exe
The IIS worker process executable. One or more instances run per active application pool. Each instance handles requests for all applications assigned to that pool.

Convert to Application
An IIS Manager action that promotes a virtual directory to an application, adding an applicationPool assignment and wrapping the virtual directory's path mapping inside a new element in the config.

Going Deeper.

The natural next question after "what runs where" is "what does each thing run as." Application pools are where the answer lives, the pool identity determines which Windows account makes file system calls, network calls, and registry reads on behalf of your application. A virtual directory pointing to a UNC share, a child application that needs write access to a database, a site that must stay isolated from a neighboring tenant, all of these require deliberate pool identity choices.

Lesson 3 opens the application pool and examines the worker process lifecycle, the built in identity types (ApplicationPoolIdentity, NetworkService, custom accounts), and the recycling policy that silently resets your in memory state on a schedule. After that lesson, you will be able to make an informed decision every time you click "Add Application Pool", rather than accepting whatever the default happens to be.

Additionally, once you are comfortable with the containment tree, you should read the raw applicationHost.config for any real site you manage or inherit. The tree you see in IIS Manager is a view over that XML; the XML is the configuration. Diff it before and after any change to build intuition for what each GUI action actually does. This habit pays dividends in lesson 5, where you will manipulate the configuration directly.


Part 7. Application Pools Identity And Recycling.

Application Pools: Worker Processes, Identity, and Recycling.
The production pain layer: Pools are the process, security principal, and lifecycle policy that make or break a real deployment.

Tier: Novice Lesson handle: Create a dedicated pool for an app, set its identity to a custom account, grant that account NTFS rights to the content folder, then configure idle timeout and a recycle condition; observe w3wp start, stop on idle, and recycle, and articulate what each event does to running requests and cached state.

Intuition.

Imagine a restaurant kitchen. The dining room (IIS) takes orders from customers (HTTP requests) and routes them to whichever kitchen station handles that dish. Each kitchen station is staffed by a cook who has their own key ring, access only to the walk in coolers and equipment they need, nothing more. If the station for station B catches fire, it doesn't burn down station A. The head chef can also decide: if no orders come in for forty minutes, send the cook home for the night (idle timeout). At midnight, even if the kitchen is busy, rotate the staff so nobody works a double, bring in a fresh crew while the old crew finishes their last ticket (overlapped recycle).

That kitchen station is an application pool. The cook is w3wp.exe. The key ring is the pool identity. The end of shift rotation is a recycle.

When you click "Publish" from Visual Studio and IIS just magically works, it is usually because the Default Application Pool is doing all of this invisibly. Understanding pools explicitly means you can:
Run a high value app as a locked down account that cannot touch anything outside its own folder.
Crash one app without bringing down the whole server.
Tune recycle windows so they happen at 3 AM instead of during the CEO's demo.
Diagnose why cached data vanishes every twenty minutes.

That last one is the most common "IIS mystery" on production servers. You will never be confused by it again after this lesson.

What's Actually Happening.

The worker process: w3wp.exe.

When the first request arrives for a site, IIS (specifically the Windows Process Activation Service, WAS) spawns a worker process: w3wp.exe. This is a normal Win32 process, you can see it in Task Manager. The process hosts the CLR (for.NET apps), loads IIS modules, reads configuration, and then handles requests in a managed thread pool.

Each application pool maps to exactly one w3wp.exe at steady state (unless you deliberately configure a web garden with multiple workers, which is uncommon and largely a relic of pre.NET async days). If you have four application pools, you have up to four w3wp processes, each fully isolated from the others at the OS level: separate memory space, separate handles, separate token.

Why this matters: a memory leak in App A's pool does not consume memory in App B's pool. An unhandled exception that crashes w3wp for App A does not affect App B at all. IIS simply respawns the crashed worker. App isolation at the process level is the strongest isolation model short of running on separate machines.

The pool identity: what token w3wp runs under.

Every process on Windows runs under a security principal, an account that determines what the process is allowed to read, write, execute, and connect to. w3wp is no different. The account it runs under is called the pool identity, and it controls:
Which files and folders on disk the app can read or write (via NTFS permissions).
Whether the app can open named pipes, registry keys, or network resources.
Whether the app can authenticate to SQL Server with Windows authentication.
Whether the app can delegate credentials further (Kerberos delegation, a topic for rung 8).

IIS ships with four identity options:

ApplicationPoolIdentity is the correct default. When IIS creates a pool named MyApp, it creates a virtual account whose SID you can grant NTFS rights to as, even though no such account appears in Local Users and Groups. This is elegant: no password to rotate, no account to manage, least privilege by construction.

A custom domain account becomes necessary when your app needs to authenticate to a remote resource, a SQL Server instance on another box using Windows auth, a file share on a NAS, an SMTP relay that requires Kerberos. In that case you create a service account in Active Directory, give it only the permissions it needs (principle of least privilege), set a strong password, configure the pool to run as that account, and grant the account rights to the content directory.

Every setting described above is just an attribute on an element in applicationHost.config. A pool named MyApp with a custom identity and a 3 AM recycle looks like this on disk:

NTFS permissions and the content folder.

The pool identity needs at minimum Read & Execute on the content folder so IIS can read your deployed files. If your app writes to disk, logs, temp files, uploaded content, it needs Write (or Modify) on those specific subdirectories, not on the entire site root.

A common mistake is granting the IUSR account (the anonymous authentication identity) instead of the pool identity. IUSR handles the inbound request's anonymous user context; the pool identity handles the process that runs your code. They are different things. Grant NTFS rights to (for ApplicationPoolIdentity) or to your custom account.

Idle timeout: the cook going home.

If no requests arrive for a pool within the idle timeout window (default: 20 minutes), WAS shuts down the w3wp process. This saves RAM on servers hosting many low traffic sites.

When the next request arrives after shutdown, WAS spawns a new w3wp. That startup takes time, loading the CLR, running application startup code, warming caches, opening database connection pools. The first request after a cold start is noticeably slow. For a low traffic internal tool this is fine. For a user facing site where you care about first request latency, you either:
Set idle timeout to 0 (never shut down on idle).
Enable Always Running mode (the pool starts proactively at IIS startup, before any request arrives).
Configure application initialization (a separate feature that pre warms the app after any start or recycle).

Recycling: the shift rotation.

A recycle terminates the current w3wp process and starts a fresh one. This is IIS's built in answer to gradual memory leaks, handle leaks, and accumulating state corruption. It is a pragmatic escape hatch: instead of requiring every app to be perfectly leak free, IIS periodically replaces the process.

Recycles can be triggered by:
Regular time interval: every N minutes (default: 1740 minutes, about 29 hours).
Specific times of day: e.g., 3:00 AM and 3:00 PM. More predictable than interval based.
Virtual memory limit: if the process's virtual memory exceeds a threshold, recycle.
Private memory limit: if the process's private (committed) bytes exceed a threshold, recycle.
Request count: after N requests, recycle. Rarely used in modern apps.
Configuration change: IIS automatically recycles the pool when its configuration changes.

Overlapped recycling (enabled by default) is the key behavior to understand. When a recycle is triggered, IIS does not kill w3wp immediately. Instead it:
Starts a new w3wp process.
Waits for it to initialize and signal readiness.
Routes new incoming requests to the new process.
Lets the old process drain, it finishes any in flight requests.
Shuts down the old process once it is drained (or after a configurable overlap timeout).

From the outside, a properly configured overlapped recycle is nearly invisible. No requests are dropped; there is just a brief period where two worker processes are alive simultaneously. The overlap timeout is the window the old process has to finish draining; if it does not drain in time, IIS terminates it.

What a recycle does to in memory state is the lesson most developers learn the hard way:
In process session state is lost. Any HttpSessionState or ASP.NET session stored in process is gone.
In process cache (MemoryCache, static dictionaries, etc.) is lost. Your cache is cold after a recycle.
Background threads are killed. Any IHostedService or background worker is stopped and restarted.
Open connections drain; the new process opens fresh ones.
Static fields are re initialized. Any state your app keeps in static variables starts over.

If your app has a warm up cost, loading a machine learning model, pre populating a cache, compiling Razor views, that cost is paid again after every recycle. This is why teams move expensive startup work to distributed caches (Redis) or out of process session stores that survive process restarts.

The full lifecycle in sequence.

Every arrow into or out of Running discards in process state, sessions, caches, and static fields all restart cold.

The Workflow (copy this).

This workflow assumes you are on a Windows Server machine with IIS installed and have administrator rights. You completed rung 1 (you have at least one site) and rung 2 (you understand what an application is).

Step 1, Create a dedicated application pool.
Open IIS Manager (inetmgr).
In the Connections pane, click the server node (top level).
Double click Application Pools in the center pane.
In the Actions pane on the right, click Add Application Pool.
Fill in:
Name: MyApp (use the app's real name, no spaces recommended).NET CLR Version: if hosting ASP.NET Core (the Core Module manages the CLR); v4.0 for classic ASP.NET.
Managed Pipeline Mode: Integrated (leave this unless a legacy app requires Classic).
Click OK.

You now have an empty pool. No w3wp is running yet.

Step 2, Assign the pool to your application.
In the Connections pane, expand Sites, find your site, and click the application you want to assign (e.g., the root application or a sub app).
In the Actions pane, click Basic Settings.
In the Application Pool field, click Select., choose MyApp, click OK, then OK again.

Step 3, Configure the pool identity.

Option A: Keep ApplicationPoolIdentity (recommended default)

No action needed. Skip to step 4. The identity is.

Option B: Use a custom account
In Application Pools, click MyApp, then click Advanced Settings. in the Actions pane.
Scroll to Process Model Identity.
Click the button next to ApplicationPoolIdentity.
Select Custom account, click Set.
Enter the username (e.g., ) and password. Click OK twice.

Step 4, Grant the identity NTFS rights to the content folder.
Open File Explorer and navigate to your site's root folder (e.g., ).
Right click the folder becomes Properties becomes Security tab becomes Edit. becomes Add.
In the object picker, enter:
For ApplicationPoolIdentity: (exactly this; it will resolve even though it looks synthetic)
For a custom account:
Click Check Names to verify, then OK.
Grant at minimum Read & Execute. If the app writes to this folder, also grant Write (or Modify).
Click OK to apply.

Verify from PowerShell (optional sanity check):

You should see the pool identity in the access list.

Step 5, Configure idle timeout.
In Application Pools, click MyApp becomes Advanced Settings.
Under Process Model, find Idle Time out (minutes).
Set it to:
to disable (pool never shuts down on idle).
(default) for low traffic or memory sensitive servers.
A higher value if you want longer idle tolerance but can accept some cold start latency.
Click OK.

Step 6, Configure a recycle condition.
In Advanced Settings., scroll to Recycling.
Under Regular Time Interval (minutes), set to to disable interval based recycling (you'll replace it with a time of day schedule).
Click the button next to Specific Times.
Click Add, enter (3 AM), click OK.
Optionally set a Private Memory Limit (KB), a reasonable starting point is several hundred MB expressed in KB; verify a sensible value for your app's memory profile against current docs.
Click OK.

Step 7, Observe the worker process.
Make a request to your site (load it in a browser).
Open Task Manager becomes Details tab. Sort by Image Name and look for w3wp.exe. Right click it becomes Properties to see the account it runs under.
Alternatively, from an elevated PowerShell prompt:
Let the site go idle for the duration of your idle timeout. Refresh Task Manager, w3wp.exe should disappear.
Make another request. Watch w3wp.exe reappear. Note the startup latency on that first request.

Step 8, Trigger a manual recycle and observe it.
In Application Pools, right click MyApp becomes Recycle.
IIS will spin up a replacement w3wp, drain the old one, and terminate it. This is nearly instant if no requests are in flight.
In Task Manager, if you watch quickly enough during a recycle under load, you may briefly see two w3wp.exe processes, that is the overlapped recycle window.
Notice that any in memory state your app held (cached data, background worker state) is now gone.

Produce the Artifact.

Below is a reference checklist and configuration summary. Fill in the bracketed values for your actual deployment, then keep it as a runbook entry.

Pitfalls.

Pitfall 1: Granting permissions to IUSR instead of the pool identity.

Symptom: 401 Unauthorized or 500 errors when the app tries to read its own files, even though the site looks configured correctly.

Cause: The developer opened the NTFS permissions dialog and added IUSR (the anonymous request identity) rather than (the process identity). These are different accounts. IUSR controls who the anonymous HTTP request is authenticated as; the pool identity controls what the worker process can touch at the OS level.

Fix: Add to the NTFS ACL with Read & Execute. Remove IUSR unless you actually need it for something specific (you usually don't need to grant IUSR NTFS rights separately, IIS handles the request level token separately from the process token).

Pitfall 2: Mystery cache invalidation every 20 minutes (or 29 hours).

Symptom: In process cache is populated on first use, but the app behaves as if the cache is cold periodically. The interval matches the idle timeout or the recycle interval.

Cause: Either the idle timeout is firing and killing w3wp (which empties all in process state), or the recycle timer is firing. The default recycle interval is about 29 hours, so this may not be obvious on a busy server, but idle timeout at 20 minutes is a very common culprit for low traffic sites.

Fix:
Set idle timeout to if the app must stay warm.
Move caches that must survive process restarts to a distributed cache (Redis, SQL Server cache, etc.).
Accept the behavior and document it: cold start is fine if first request latency is tolerable.

Pitfall 3: Running everything under DefaultAppPool or LocalSystem.

Symptom: No immediate errors, but the app runs as a highly privileged account, LocalSystem has full local admin rights. If the app is ever compromised, the attacker owns the server.

Cause: Developer accepted the default pool assignment without thinking about identity, or deliberately elevated to LocalSystem to resolve an access error without investigating the root cause.

Fix:
Use ApplicationPoolIdentity (the default) for most apps.
Grant only the NTFS rights that app actually needs.
Use a least privilege domain service account only when you genuinely need network resource access.
If you are elevating to LocalSystem to fix an error, that is a signal the NTFS permissions are wrong, fix those instead.

Pitfall 4: Recycle fires during peak traffic.

Symptom: Users report occasional slow responses or brief errors at the same time every day (or after every 29 hours of uptime). Application logs show startup activity mid day.

Cause: The default recycle interval fires unpredictably relative to your traffic pattern. If the interval was set when the server started at 9 AM, the recycle fires 29 hours later at around 2 PM, peak traffic.

Fix:
Disable the regular interval recycle.
Set a specific time recycle at your lowest traffic window (e.g., 3 AM).
Enable application initialization so the new w3wp pre warms before taking traffic.
Use overlapped recycling (enabled by default) to avoid dropped requests during the transition.

Pitfall 5: Forgetting to set to "No Managed Code" for ASP.NET Core.

Symptom: ASP.NET Core app deployed; IIS serves a 500 error. The pool is configured with CLR v4.0.

Cause: For in process hosting, ASP.NET Core uses the ASP.NET Core Module (ANCM) to host its own CLR. If the pool loads the classic.NET CLR (v4.0), there can be conflicts. The recommended configuration for ASP.NET Core pools is, ANCM loads the.NET runtime itself.

Fix: In Advanced Settings for the pool, set to. (Rung 6 covers ANCM in depth; this is the preview of that connection.)

Pitfall 6: The ApplicationPoolIdentity account doesn't appear in the object picker.

Symptom: You type in the NTFS permissions dialog and click Check Names; it says the name cannot be found.

Cause: The pool identity is a virtual account managed by the kernel; it does not appear in AD or Local Users and Groups. The object picker defaults to searching remote directories and may not find it.

Fix: In the object picker dialog, click Locations. and select the local machine (not the domain). Then type and click Check Names again. It will resolve this time. Alternatively, use icacls from an elevated command prompt:

This bypasses the picker entirely and works reliably.

Pitfall 7: Web garden misconfiguration.

Symptom: You enabled multiple worker processes per pool (Maximum Worker Processes 1) to increase throughput, but now session state is broken and request affinity is inconsistent.

Cause: A web garden runs multiple w3wp processes for the same pool. Requests are load balanced across them. Any in process state (session, cache) is per process, so two consecutive requests from the same user may hit different processes with different state.

Fix: Web gardens are a niche pattern that rarely improves modern apps (async.NET handles concurrency within a single process effectively). Set Maximum Worker Processes back to. If you genuinely need horizontal scale, put a proper load balancer in front of multiple servers, not multiple workers in a single pool, and use out of process session and cache stores.

Terms Used.

w3wp.exe
The IIS worker process executable. One instance runs per application pool (in the default single worker configuration). It hosts the CLR, loads IIS modules, and handles HTTP requests on behalf of the pool.

WAS (Windows Process Activation Service)
The Windows service responsible for managing the lifecycle of worker processes, spawning them on demand, shutting them down on idle timeout, and replacing them during recycles.

Application Pool
A configuration object in IIS that defines an isolated execution environment: which worker process to use, what identity to run under, and what lifecycle policies to apply. One or more applications are assigned to a pool.

Pool Identity
The Windows security principal (account) under which w3wp.exe runs. Controls file system, registry, and network access available to the worker process.

ApplicationPoolIdentity
A synthetic virtual account automatically created by IIS for each pool, named. It is the recommended default: least privilege, no password to manage, scoped to the pool.

NTFS ACL
Access Control List on an NTFS file system object. Grants or denies specific rights (Read, Write, Execute, etc.) to specific security principals. The pool identity must appear here with at least Read & Execute for IIS to serve files.

Idle Timeout
The duration (in minutes) of request inactivity after which WAS shuts down w3wp to free resources. Default is 20 minutes. Set to 0 to disable.

Recycle
The replacement of the current w3wp process with a fresh one. Flushes all in process memory, cache, sessions, and background threads. Can be triggered by time, memory usage, request count, or manually.

Overlapped Recycle
The default recycle behavior: the replacement w3wp starts and initializes before the old w3wp is shut down, so no requests are dropped during the transition. Both processes exist briefly in parallel.

Start Mode
Pool setting controlling whether w3wp starts proactively at IIS startup (AlwaysRunning) or only when the first request arrives (OnDemand, the default).

Web Garden
A pool configuration with Maximum Worker Processes greater than 1, running multiple w3wp instances for the same pool. Uncommon in modern deployments; breaks in process state assumptions.

IUSR
The built in anonymous authentication account. Controls the identity of the inbound HTTP request when anonymous authentication is enabled, distinct from the pool identity, which controls the process itself.

Private Memory Limit
A recycle trigger: if w3wp's private (committed) memory exceeds a threshold, IIS recycles the process. A safety valve against memory leaks.

Going Deeper.

Experiment with Process Monitor (Sysinternals): Filter on w3wp.exe during a startup or recycle. You will see every file opened, every registry key read, and every network connection attempted, under the exact security token of the pool identity. This is the fastest way to diagnose "access denied" errors in production.

Study application initialization: The applicationInitialization feature in IIS lets you define warm up URLs that IIS pre fetches against a newly started w3wp before routing real traffic to it. This turns the cold start problem from a user visible latency spike into an invisible background event. Combine this with and on the application.

Read about Windows service accounts and Managed Service Accounts (MSAs): For domain joined servers where you need a custom pool identity, Group Managed Service Accounts (gMSAs) are the modern best practice. They have auto rotating passwords managed by Active Directory, no password to store in IIS, no rotation toil, no expired credentials causing 3 AM outages. Worth knowing before you set up a plain service account.

Bridge to rung 4: Now that you understand what a pool is and what process backs it, the next question is: how does a request find its pool in the first place? The answer is bindings and host headers, the routing table that lives in http.sys, below IIS itself. Rung 4 takes you from the network card to the handler, explaining exactly how HTTP.sys matches an incoming TCP connection to a site, and how that site maps to a pool.


Part 8. Bindings Host Headers And The Request Pipeline.

Bindings, Host Headers, and How a Request Is Routed.
The request's journey: From the moment a browser sends a TCP packet to the moment your code runs, IIS makes a series of precise routing decisions, understanding them lets you host many sites on shared infrastructure and diagnose failures from first principles.

Tier: Novice Lesson handle: Host two distinct sites on the same IP and port distinguished only by host header, verify each resolves correctly, then list the pipeline events a request passes through and name which module/handler is responsible for serving a static file versus a managed request.

Intuition.

Picture a physical mail sorting facility. Every piece of mail that arrives gets inspected against three pieces of information: the building address (IP), the dock number (port), and the company name on the label (host header). The dock workers, HTTP.sys, receive every parcel that arrives at the building. They read the label and sort each parcel into the correct internal mailbox. Your IIS sites are those mailboxes. The parcels never reach the wrong one, even though they all arrive at the same physical building.

Now, inside each mailbox, there is a processing line, the request pipeline. The parcel is handed off from station to station: first a security checkpoint, then a caching check, then a dispatcher who decides whether the parcel needs a machine handler (static file) or a human handler (your application code). Each station is a module or a handler. The order is fixed and predictable. Knowing the line lets you intercept at exactly the right point.

This model, kernel level sorting followed by an ordered pipeline of modules, is the backbone of every IIS feature you will configure from here on: authentication, URL rewrite, and custom middleware all plug into exactly this pipeline.

What's Actually Happening.

The Binding Tuple.

Every IIS site has one or more bindings. A binding is a four part tuple:

Example:
Protocol is almost always http or https, though IIS also supports net.tcp, net.pipe, and other bindings for WCF scenarios.
IP address is either a specific IPv4/IPv6 address or (all unassigned). Most production servers use unless a site needs to be pinned to one NIC.
Port is the TCP port; 80 for HTTP and 443 for HTTPS are standard. Nothing stops you from using 8080, 4433, or any other port.
Host header (sometimes called the "host name" in IIS Manager) is optional but critical for name based virtual hosting. When supplied, IIS only routes requests to this site when the HTTP header in the incoming request matches this value. When omitted, this binding acts as a wildcard and catches any host header that does not match a more specific binding.

No two active sites can share an identical four part tuple. That is the only uniqueness constraint. Two sites can share the same IP and port as long as their host headers differ, that is the entire basis of name based virtual hosting.

HTTP.sys: The Kernel Mode Listener.

When IIS starts, it does not open TCP sockets itself. Instead, it registers each binding with HTTP.sys, a kernel mode driver that ships with Windows. HTTP.sys owns the TCP port and performs the first layer of routing.

What HTTP.sys does, precisely:
Accepts TCP connections at registered IP:port pairs.
Reads and parses the HTTP/1.1 request line and headers (including the header).
Matches the parsed host against its routing table (called the URL namespace). Each registered binding corresponds to a namespace entry.
Queues the request into the correct kernel mode request queue associated with the target site's application pool worker process.
The worker process (w3wp.exe) dequeues the request and hands it into the managed pipeline.

Because HTTP.sys operates in kernel mode, it can serve hundreds of thousands of simultaneous connections without a user mode context switch per packet. It also handles connection keep alive, request buffering, and kernel mode response caching, things that benefit every site without any per site configuration.

The practical consequence: if HTTP.sys has not registered a binding for a given IP:port combination, no connection will ever reach IIS. This is why "you must run IIS or use to register the prefix" is a common stumbling block for developers running self hosted Kestrel on port 80.

Name Based Virtual Hosting: How Two Sites Share One IP.

The HTTP header was introduced in HTTP/1.1 and is now universally sent by every client. Its value is the hostname the client intended to reach, the thing the user typed or clicked. HTTP.sys reads this header and uses it to discriminate between sites that share the same IP:port.

Routing priority order when HTTP.sys matches a binding:
Exact IP + exact port + exact host header (most specific)
(all IPs) + exact port + exact host header
Exact IP + exact port + no host header (wildcard catch all for that IP)
+ exact port + no host header (catch all for anything on that port)

If no binding matches, HTTP.sys returns a 400 Bad Request before the request ever enters IIS. The site is never aware the request existed.

This means you can confidently host api.example.com and admin.example.com on the same server, same IP, same port, as long as DNS resolves both names to that IP and each site has the appropriate host header in its binding.

The IIS Integrated Request Pipeline.

Once HTTP.sys has queued a request and the worker process (w3wp.exe) picks it up, the request enters the integrated pipeline, IIS's ordered series of event stages. "Integrated" refers to the fact that both native IIS modules and managed ASP.NET modules participate in the same unified pipeline rather than running in separate phases (the old "classic mode" kept them separate; you will essentially never encounter classic mode on a modern stack).

The pipeline stages, in order:

Each stage fires in sequence. A module can handle a stage and optionally short circuit the remaining stages (for example, the output cache short circuits at stage 6 if a cached response exists, jumping straight to EndRequest). Nothing in stages 14, 17 is skipped even when short circuiting, IIS guarantees cleanup.

Modules vs. Handlers: The Distinction That Matters.

These two terms are often confused. The distinction is precise:
A module subscribes to one or more pipeline events and does cross cutting work: authentication, logging, compression, URL rewriting. A module almost never writes the response body. There can be many modules active in a single pipeline pass.
A handler is selected once, at stage 8 (MapRequestHandler), and is responsible for producing the actual response body. Only one handler runs per request.

Static file handler (StaticFileModule / StaticFile): When the URL maps to a file on disk with a recognized extension (or no extension that triggers anything else), the Static File Handler opens the file and streams it into the response. It sets based on the MIME type table. No managed code involved. Fast path.

ASP.NET Core Module (ANCM): When the URL matches an ASP.NET Core application, the ANCM handler takes over. In in process mode it calls directly into the.NET runtime hosted inside w3wp.exe. In out of process mode it proxies to a separate Kestrel process. This is covered in depth in L06.

Default Document Module: Not a handler. A module that runs early and rewrites the URL from to (or your configured default document) before the handler is selected. This is why StaticFileHandler ends up serving the default document, it never sees a bare.

Directory Browsing Handler: If enabled, serves an HTML directory listing for requests to a directory path with no matching default document. Disabled by default for security.

A common troubleshooting mistake is trying to diagnose handler behavior by looking at module configuration and vice versa. Keeping the module/handler distinction crisp saves real time.

The Workflow (Copy This).

Goal: Host two sites, and, on the same machine, same IP, same port (80), distinguished only by host header. Verify each serves its own content.

Prerequisites: IIS installed with the Management Console, two content directories ready, local administrator rights.

Step 1, Create content directories

Create two folders with distinct placeholder pages:

Each directory needs an index.html so IIS's Default Document module has something to serve.

Step 2, Create the first site in IIS Manager
Open IIS Manager (inetmgr).
In the Connections pane, right click Sites becomes Add Website.
Fill in:
Site name:
Physical path:
Binding type: http
IP address: (the wildcard)
Port:
Host name:
Click OK.

IIS creates the site, creates a new application pool named by default, and registers the binding with HTTP.sys.

Step 3, Create the second site

Repeat the process:
Right click Sites becomes Add Website.
Fill in:
Site name:
Physical path:
Binding type: http
IP address:
Port:
Host name:
Click OK.

At this point you have two sites, both listening on, distinguished only by host header. Neither conflicts with the other because the host header differs.

Step 4, Add hosts file entries (local dev only)

Since and are not real DNS names, tell your machine to resolve them to localhost. Open as administrator and add:

Save the file. On a real server with real DNS, you would skip this step, DNS would already point both names to your server's IP.

Step 5, Verify in a browser

Navigate to, you should see "Hello from Alpha", you should see "Hello from Bravo"

If both resolve correctly, HTTP.sys is routing by host header exactly as expected.

Step 6, Verify with curl (optional but illuminating)

The curl test makes the mechanism concrete: the same IP:port returns completely different content based solely on what you put in the header. This is name based virtual hosting in its clearest form.

Step 7, Inspect the pipeline via Failed Request Tracing (optional preview)

You will cover FREB in depth in L09, but a quick preview reinforces the pipeline:
In IIS Manager, select becomes Failed Request Tracing Rules becomes Add.
Trace all requests with status 200, verbosity Verbose.
Make a request to.
Open the resulting XML log in the browser (it has an XSLT stylesheet).
Observe the pipeline events listed in order: AUTH START, AUTHORIZE START, RESOLVE REQUEST CACHE, MAP REQUEST HANDLER, EXECUTE REQUEST HANDLER (where StaticFileModule runs), and so on.

The trace makes abstract pipeline stages concrete and timestamped. Remember to disable the tracing rule after this exercise, verbose tracing on every request is expensive.

Produce the Artifact.

Below is the binding configuration expressed as the relevant applicationHost.config XML fragment and a matching hosts file. Use this as your reference template.

applicationHost.config, sites section (excerpt)

The bindingInformation attribute encodes the binding tuple as. The means all unassigned IPs.

hosts file entries (dev machine)

Pipeline stage map (fill in for your own reference)

For a managed ASP.NET Core request, MapRequestHandler selects the ASP.NET Core Module handler instead, and ExecuteRequestHandler invokes ANCM rather than the static file module.

Pitfalls.

Pitfall 1, Omitting the host header creates a wildcard that swallows everything

If you create a binding with no host header on port 80, that binding catches every request on port 80 whose header does not match a more specific binding. If your "Default Web Site" has a blank host header, it will intercept requests that should go to your named sites. Always specify a host header on every site in a multi site configuration, and remove or disable the Default Web Site if you are not using it.

Fix: In IIS Manager, edit each binding and confirm the Host name field is populated. Or in config, confirm bindingInformation ends with a non empty hostname.

Pitfall 2, Hosts file changes not taking effect

The hosts file is read and cached. On Windows, clears the DNS resolver cache. If you still see stale resolution, confirm the file was saved by the correct user (requires administrator) and that the path is exactly, editors sometimes silently save to hosts.txt.

Fix: Open PowerShell as administrator becomes becomes retry.

Pitfall 3, Port 80 already in use by another process

If another process (Skype, a Node server, another web server, IIS Express) is already bound to port 80, HTTP.sys will refuse to register your binding and the site will fail to start. IIS Manager shows the site state as "Stopped" with an event log error.

Fix:

Stop the conflicting process or move it to a different port.

Pitfall 4, HTTPS bindings require a certificate before the site starts

An HTTPS binding without an associated certificate in the machine certificate store will fail. HTTP.sys cannot establish TLS without a certificate. The site will refuse to start, and the error is easy to misread as a firewall issue.

Fix: Install a certificate first (self signed is fine for dev; see L07 for production). Then assign it to the binding via IIS Manager becomes Bindings becomes Edit becomes SSL certificate dropdown.

Pitfall 5, Assuming the pipeline order is configurable per module

Modules fire in a defined order. You can remove a module, but you cannot arbitrarily change when in the pipeline it fires relative to the fixed stage events. If you want authentication to fire before URL rewrite, you cannot change that, rewrite already runs at PostResolveRequestCache (stage 7), after authentication (stage 2). Design around the fixed stage order rather than trying to fight it.

Fix: Know the stage map. Before adding a module, find out which stage it subscribes to. This is documented in the module's reference page in the IIS docs.

Pitfall 6, The Default Web Site binding conflicts with your named sites

Out of the box, the Default Web Site has a binding of with an empty host header. This is a catch all. In a single site setup it works fine. In a multi site setup it intercepts any request that does not match a more specific binding, which might include requests to your named sites if there is a timing or precedence issue.

Fix: Either delete the Default Web Site, stop it, or give it an explicit host header if you want to use it.

Pitfall 7, Expecting 404 when you should be expecting 400

When a request arrives with a header that matches no binding at all, HTTP.sys returns, not. A 404 means the site was found but the resource was not. A 400 at this stage means the binding table had no match. This is a quick diagnostic: 400 on arrival becomes check bindings and DNS; 404 on arrival becomes binding matched, check file system and handler mapping.

Terms Used.

Binding
A four part tuple that tells HTTP.sys which incoming connections to route to a given site. A site may have multiple bindings.

Binding tuple
Shorthand for the four fields that compose a binding: protocol, IP address, port number, and host header. No two active sites may share an identical tuple.

Host header
The HTTP request header sent by every HTTP/1.1 and later client. Its value is the hostname the client intended to reach. HTTP.sys uses this header to disambiguate between sites sharing the same IP and port.

HTTP.sys
The Windows kernel mode HTTP listener and router. It owns TCP ports registered by IIS, accepts connections, parses request headers, and routes each request into the correct worker process queue based on the URL namespace.

URL namespace
HTTP.sys's internal routing table. Each registered binding corresponds to a namespace entry (a URL prefix). HTTP.sys matches incoming requests against this table to determine which worker process queue receives the request.

Name based virtual hosting
Hosting multiple websites on a single IP address and port, differentiated by the header. The mechanism that makes shared hosting economically viable.

Integrated pipeline
The unified, ordered sequence of request processing stages that IIS uses in modern mode. Both native IIS modules and managed.NET modules participate in the same pipeline.

Pipeline stage / event
A named point in the integrated pipeline where modules may register to do work. Examples: AuthenticateRequest, MapRequestHandler, ExecuteRequestHandler. Stages fire in a fixed, non configurable order.

Module
A pipeline participant that subscribes to one or more stages and performs cross cutting work (authentication, compression, logging, URL rewrite). Many modules may participate in a single request. A module does not normally write the response body.

Handler
The single pipeline participant selected at the MapRequestHandler stage that is responsible for generating the response body. Only one handler executes per request. Examples: Static File Handler, ASP.NET Core Module.

Static File Handler (StaticFileModule)
The IIS handler that serves files directly from the file system for requests that map to a physical file. It does not involve managed code.

Handler mapping
The IIS configuration that associates URL patterns (by extension, path, or wildcard) with specific handlers. Configured under each site or globally in applicationHost.config.

MapRequestHandler
Pipeline stage 8; the point where IIS evaluates handler mappings and selects the handler that will run. Everything before this stage is pre handler processing.

w3wp.exe
The IIS worker process. One instance runs per application pool (by default). It dequeues requests from HTTP.sys, runs the integrated pipeline, and sends responses back through HTTP.sys.

FREB (Failed Request Event Buffering / Failed Request Tracing)
An IIS diagnostic feature that captures the full pipeline event trace for a request. Useful for observing exactly which stages fired, in which order, and how long each took.

Going Deeper.

With bindings and the pipeline internalized, you have the conceptual backbone for every IIS feature that follows. The next two rungs build directly on it:

L05, Modules, Handlers, and the Distributed Configuration Model
You now know the pipeline stages; L05 teaches you how to add, remove, and lock modules and handlers, and how that configuration is inherited (or blocked) from server level down to application level. The question "why can't my app override this setting?" becomes answerable.

L06, Hosting ASP.NET Core: ANCM, In Process vs Out of Process
The handler slot at ExecuteRequestHandler is the only thing that changes when you move from static file serving to a.NET application. L06 shows you exactly what ANCM puts into that slot, how the two hosting models differ at the process level, and what deployment artifacts are required.

Topics worth reading on your own now:
The command, lists all URL namespace registrations, useful for diagnosing port conflicts and understanding what HTTP.sys actually sees.
applicationHost.config, the master IIS configuration file at. Read through the and sections; you will recognize everything from the last three lessons.
IIS Architecture documentation on Microsoft Learn, the "IIS 10.0 Architecture" article has a good diagram of the HTTP.sys becomes worker process becomes pipeline flow that reinforces everything in this lesson.
HTTP/1.1 RFC section on the Host header, understanding that the spec requires the Host header on all HTTP/1.1 requests explains why name based virtual hosting is universally reliable today (and why HTTP/1.0, which did not require it, could not support it).


Part 9. Modules Handlers And Configuration Model.

Modules, Handlers, and the Distributed Configuration Model.
Configuration as text: IIS settings live in a hierarchy of XML files you can read, diff, and source control, and knowing where each setting lives is how you reason about inheritance, delegation, and why a locked section blocked your change.

Tier: Intermediate Lesson handle: Using only web.config (no GUI), register a handler mapping and add/remove a module for one application, then verify the exact config delta with appcmd.

Intuition.

Picture a large apartment building. The building owner sets rules that apply to every unit: no pets over 30 lbs, no structural modifications. Individual tenants can decorate their own apartments, paint, furniture, but they cannot knock down load bearing walls, and they cannot give themselves permissions the owner has explicitly locked away.

IIS configuration works exactly like this.

applicationHost.config is the lease signed by the building owner (the server administrator). It defines every site, every application pool, and the rules that govern what tenants are allowed to change. web.config files are the tenant's interior decoration: they can customize settings within their own application, but only in the rooms the owner unlocked.

Modules are the plumbing the building supplies, the elevator, the fire suppression system, the mail system. They run for every request passing through a pipeline. Handlers are more like a specific desk clerk: when a request arrives asking for a particular kind of thing (a file, a endpoint, a catch all route), the handler is the one piece of code IIS calls to produce a response.

When you click around IIS Manager, you are editing this same text. The GUI is a front end for XML. Learning to write the XML directly means your configuration becomes a file you can store in Git, diff in a code review, and apply reproducibly across environments. That is the intermediate to advanced jump this lesson is about.

What's Actually Happening.

The configuration file hierarchy.

IIS uses a configuration system built on top of the same schema as ASP.NET's earlier config system, but extended significantly. The key files, in order of precedence from most general to most specific:

Each file inherits every setting from its parent and may override or extend those settings, subject to locking. This is called the distributed configuration model.

applicationHost.config is the authoritative file for the entire server. It contains:
All site definitions
All application pool definitions
Global module and handler registrations
Feature delegation rules that say which sections a child web.config is allowed to touch

Per app web.config files sit inside the application's content folder. They contain:
Application specific overrides to sections (if the server allows it)
ASP.NET / ASP.NET Core configuration
Any other framework settings

How a section gets inherited.

When IIS evaluates configuration for a request, it merges the config hierarchy from root to the matching path, child settings winning over parent settings. The merge is section by section, not line by line. A section is a named block like or.

Collections inside sections (like the list of handlers or modules) merge using collection inheritance rules. The default behavior for and is, meaning child apps start with the parent's full list and can add to it or remove entries. But whether a child can remove a parent entry depends on whether that entry is locked.

Locking: the mechanism behind "you can't change that".

Every configuration section has an overrideModeDefault set in the schema file. Common values:

The server administrator can change this per location using blocks in applicationHost.config:

This is feature delegation: the administrator controls which features tenants (application owners) can configure. In IIS Manager this appears as the "Feature Delegation" node under the server root, but underneath it is just overrideMode attributes in applicationHost.config.

Modules vs. Handlers: the precise distinction.

These two terms are close enough that they are often confused. The difference is architectural:

Modules implement IHttpModule (in classic.NET) or the native IHttpModule interface. They hook into specific pipeline events, BeginRequest, AuthenticateRequest, AuthorizeRequest, MapRequestHandler, ExecuteRequestHandler, LogRequest, and so on. A module runs for every request that passes through its registered pipeline, regardless of what URL or file extension was requested. Examples: the FormsAuthentication module, the UrlRewrite module, the WindowsAuthentication module.

Handlers are registered for a specific path/verb combination. When MapRequestHandler fires, IIS scans the handler list in order and picks the first entry whose path glob and verb list match the incoming request. That handler, and only that handler, gets called to produce the response body. Examples: StaticFileModule (serves, ), AspNetCoreModuleV2 (catches everything for an ASP.NET Core app), WebDAVModule (handles PUT/DELETE on certain paths).

The pipeline processes modules at every event; it processes exactly one handler per request.

The section.

Almost everything IIS specific in a web.config lives under. The sub sections you will use most:

appcmd: the command line view into config.

appcmd.exe lives at. It reads and writes the same config files the GUI touches, and it prints XML or tabular output you can capture and diff. This makes it the right tool for verifying "did my web.config change actually do what I expected?"

Key commands you will use today:

Run these before and after making a config change to produce a clean diff.

The Workflow (Copy This).

This walkthrough has three acts: (1) baseline snapshot with appcmd, (2) config changes via web.config only, no GUI clicks, (3) post change snapshot and diff. You need administrator privileges for appcmd reads against applicationHost.config but the web.config edits themselves can be done as the file owner.

Prerequisites: A site and application already configured in IIS (from L01, L04). The application has its own web.config. You are running an elevated command prompt.

Act 1, Capture your baseline.

Step 1. Open an elevated command prompt and navigate to a scratch folder:

Step 2. Snapshot the current handler list for your application:

Replace with your actual site and app path. This writes the merged, effective handler configuration, everything the application would actually see at runtime, including inherited entries from applicationHost.config.

Step 3. Snapshot the current module list:

Step 4. Open both files and read them. You are looking for:
The list of entries under, note any entries tagged or. Those cannot be removed by a child web.config.
The list of entries under. Same locking cues.

Act 2, Make changes via web.config only.

Open the web.config for your application (, or wherever you placed the app content).

Step 5. Add a custom handler mapping.

Say you want all requests for paths matching to be handled by a custom HTTP handler class MyApp.ReportHandler in your ASP.NET application. Add this inside:

Attribute notes:
name, must be unique across the merged handler list for this app. If you reuse an existing name, the child entry replaces the parent entry with that name.
path, a glob. matches any URL ending in. Use to match everything (the catch all pattern used by ASP.NET Core).
verb, comma separated HTTP methods, or for all.
type, the fully qualified.NET type name and assembly (for managed handlers). For native handlers, use modules instead.
resourceType, File means IIS checks the file exists on disk first; Unspecified means pass the request through regardless.
requireAccess, the minimum IIS access level (None, Read, Write, Script, Execute).

Step 6. Remove a module for this application only.

Suppose you want to disable the WebDAVModule for your application (a common security hardening step) without touching the server wide config. Add a inside:

Important: The works only if the module entry in applicationHost.config does not have. If it does, IIS will return HTTP 500.19 (configuration error) the moment it tries to read your web.config.

Step 7. Save web.config. IIS detects the change automatically (it watches for file modifications) and recycles the application, you do not need to restart the site or the pool manually.

Act 3, Verify the delta.

Step 8. Capture post change snapshots:

Step 9. Diff the before and after files:

(Use diff if you have Git for Windows or WSL installed, it produces more readable output.)

What you expect to see:
contains a new entry that was not in.
is missing the entry that was present before.

If fc shows no differences, double check that IIS actually read the updated web.config. You can force a config refresh by running or by touching applicationHost.config, but usually the file change watcher fires within a second or two.

Step 10. Confirm the handler is reachable. Make a GET request to a URL in your application:

You should get an HTTP response from your handler (200, 404 from within your app, or similar) rather than a 404 from IIS itself (which would indicate the handler was not matched) or a 403.14 (directory listing denied, which means IIS found no handler and fell back to the default).

Produce the Artifact.

Below is a complete, minimal web.config that demonstrates every concept from this lesson. Drop this into a new application folder, take the before/after appcmd snapshots, and the diff will be clean and obvious.

What appcmd should show after applying this.

Run (substitute your actual site/app path):

You will see the merged list: every handler inherited from applicationHost.config, plus the new ReportHandler entry, and the WebDAV entry absent. The output is what IIS actually uses, not just what is in the web.config file. This is why appcmd is more trustworthy than reading the web.config alone when debugging routing issues.

Pitfalls.
"HTTP Error 500.19, The configuration section cannot be used at this path".

What happened: You added a or section to your web.config, but the server level config has for that section (or the schema default is Deny).

The fix: Either ask the server administrator to change feature delegation for that section (in IIS Manager: Server node becomes Feature Delegation becomes select the section becomes set to Read/Write), or open applicationHost.config yourself if you have server admin rights and add:

Do this deliberately, unlocking handlers globally is a significant security concession on shared hosting.
"My didn't remove anything, the module is still running".

What happened: The entry in applicationHost.config has, which makes it immune to child elements.

The fix: Remove the lockItem attribute from the entry in applicationHost.config if you have server admin rights. If you do not, you cannot remove that module from within the application, that is the point of lockItem.

You can confirm this is the cause by running:

and looking for next to the module name you are trying to remove.
Handler not matching, getting IIS 404 instead of your handler.

What happened: Your handler's path glob did not match, or another handler earlier in the merged list consumed the request first.

The fix: Run:

Read the full merged list in order. The first entry whose path and verb match your test URL wins. Your ReportHandler may be below an earlier catch all. Use followed by re adding the entries in your preferred order, but be careful, removes all inherited handlers including the static file handler and the 404 handler, so re add what you need.

A safer approach: use a very specific path pattern (like ) rather than, so your handler only competes for its own extension.
"My appcmd diff shows no changes but I edited the web.config".

What happened: with no flag reads the merged effective config. If IIS has not yet picked up your web.config change (rare but possible right after a save), wait a moment and re run. More commonly, you edited the wrong web.config, there may be another copy at a different path that the application actually uses.

The fix: Run:

The physicalPath attribute tells you exactly which folder IIS considers the application root. Verify your web.config is in that folder.
Using carelessly.

inside or wipes the entire inherited list. This is occasionally necessary (ASP.NET Core apps use it for handlers to prevent double handling), but if you do it in without re adding the modules you need, you will strip out authentication, request filtering, and static compression, silently, without any startup error. The site will serve requests but behave unexpectedly.

The fix: Only use when you have a specific reason and know exactly which modules/handlers you need to re add. Check the before snapshot to see what you are clearing.
Handler type attribute format is wrong.

For managed handlers, the type attribute must be, the assembly name without the extension. Getting this wrong produces a runtime error, not a config error, so IIS loads fine but requests to that handler return 500.

The fix: Double check with the assembly's actual namespace and assembly name. You can inspect the assembly name with:

Terms Used.

applicationHost.config
The root configuration file for an IIS server, stored in. Contains all site, pool, and global module/handler definitions. Requires administrator rights to edit directly.

web.config
A per application (or per directory) configuration file that overrides or extends settings inherited from parent levels. Lives inside the application's content folder.

Distributed configuration model
IIS's system in which configuration is split across a hierarchy of files (root config down to per directory web.config), each inheriting from its parent and able to override within the bounds the parent allows.

Configuration inheritance
The automatic propagation of settings from a parent config level to all child levels. A child sees all parent settings without re declaring them.

overrideMode
An attribute (Allow or Deny) on a block in applicationHost.config, or as a section schema default, that controls whether child web.config files may change a given section.

lockItem
An attribute on an individual element within a collection that prevents child configuration from removing or replacing that specific entry.

Feature delegation
The IIS Manager surface for setting overrideMode per section per location. Determines which configuration sections application owners can control versus which are reserved for server administrators.

Module
A component that hooks one or more pipeline events and runs for every request in scope. Registered in.

Handler
A component registered for a specific path glob and verb combination. IIS selects exactly one handler per request by scanning the merged handler list in order. Registered in.

Handler mapping
A single entry in specifying the name, path, verb, and target type or modules attribute. The mapping is what IIS evaluates to select a handler.

The XML section in web.config (and applicationHost.config) that contains IIS specific configuration: modules, handlers, static content, security, error pages, and more.

appcmd
The IIS command line administration tool. Reads and writes the same config the GUI uses, and can report the merged effective configuration for any site or application path, making it the authoritative tool for verifying what IIS will actually do.

A special element inside a collection section  that discards all inherited entries before adding new ones. Resets the list to only what the current file explicitly adds.

An element that removes one specific named entry from the inherited collection, without affecting other entries.

500.19
The IIS HTTP status substatus indicating a configuration error: the web.config file contains a setting in a section that is locked at a parent level. The error page itself names the offending section.

Going Deeper.

What to study next on this rung.
Schema files, Read to see every section's overrideModeDefault. This tells you why some sections are unlockable by default and others are not, without needing to test by trial and error.
appcmd for bulk migration, appcmd can export entire site or server configurations as XML scripts. Explore for config as code deployment patterns. Combined with your diff and snapshot workflow, this is how you move IIS config through environments reliably.
Configuration tracing, When a 500.19 occurs, the detailed error page in the browser (when viewed locally) includes the exact line number and file path that caused the lock violation. Train yourself to read it rather than guessing.
web.config transform files, In deployment pipelines, files let you patch web.config per environment (dev vs. staging vs. prod) without maintaining separate full copies. This is the practical complement to the distributed config model: environment specific overrides as tracked transform files rather than hand edited configs.

The bridge to L06.

You now understand how IIS decides which handler processes each request. In L06, that knowledge becomes load bearing: the ASP.NET Core Module (ANCM) is itself a handler, specifically, a native IIS module that registers a catch all handler mapping  for your ASP.NET Core application. Understanding that ANCM is just a handler, registered exactly as you registered ReportHandler above, makes the in process versus out of process hosting distinction concrete rather than magical. L06 will show you what the module does with the request once it catches it, and why the two hosting models produce fundamentally different process topologies.


Part 10. Hosting Aspnet Core Ancm In Out Of Process.

Hosting ASP.NET Core: the ASP.NET Core Module, In Process vs Out of Process.
The shim that changed everything: ANCM bridges the native IIS pipeline to modern.NET's self hosted web server, understand it and you control how your app lives inside Windows.

Tier: Intermediate Lesson handle: Publish one ASP.NET Core app and host it both in process and out of process, confirm which process is actually serving requests in each mode, set the pool to No Managed Code, and explain the tradeoffs you would weigh when choosing between them.

Intuition.

Before ASP.NET Core, hosting a.NET web app on IIS was conceptually simple: IIS loaded the CLR directly into its own worker process (w3wp.exe), handed the request to managed code, and got a response back, all inside one process. The pipeline was monolithic by design. You configured it in IIS Manager, and the framework lived inside IIS.

ASP.NET Core broke that contract on purpose. The framework is deliberately host agnostic: it runs on Kestrel (its own built in cross platform web server), and Kestrel can run anywhere, inside a Docker container, as a Linux systemd service, or as a plain console app. IIS is just one possible deployment surface, and a special one at that.

The problem is that IIS and Kestrel speak different protocols at their boundary. IIS is a native Win32 server; Kestrel is a managed.NET process. Connecting them required a native shim. That shim is the ASP.NET Core Module (ANCM).

Think of ANCM like an electrical adapter. Your app is a European plug (Kestrel, self contained, cross platform). The wall socket is IIS (native, Win32, its own pipeline). ANCM is the adapter in between. Depending on which hosting model you choose, that adapter works in two different ways:
In process: The adapter is so tight that the European device and the wall socket are effectively fused together. Kestrel runs inside w3wp.exe. IIS is the request handler. One process, maximum efficiency.
Out of process: The adapter is a cable. IIS stays fully itself (native), and Kestrel runs in a separate process. IIS receives the request, forwards it over a loopback connection to Kestrel, and relays the response back. Two processes, more isolation.

The rest of this lesson unpacks exactly how that adapter is installed, configured, and verified, and when you would pick one mode over the other.

What's actually happening.

The classic managed pipeline (what ANCM replaced).

In classic ASP.NET, IIS loaded aspnet isapi.dll as a native ISAPI filter, which bootstrapped the CLR into w3wp.exe. Managed HttpModules and HttpHandlers ran inside that same process. The integration was deep: System.Web had direct hooks into IIS internals, which is exactly why it could never be made cross platform.

ASP.NET Core deliberately severed that coupling. There is no System.Web. The framework speaks HTTP at the Kestrel layer, not at an IIS internal layer.

What ANCM is.

ANCM is a native IIS module, a Win32 DLL (aspnetcorev2.dll) registered in IIS's global module list. It is installed by the.NET Hosting Bundle, a combined installer that puts both the.NET runtime and ANCM onto the server machine.

ANCM is activated per application via web.config. When IIS processes a request destined for a site that has ANCM configured, this module intercepts the request before any other managed handling can occur.

In process hosting (the default since.NET Core 3.x).

In in process mode, ANCM acts as the request handler for IIS. It:
Starts the.NET runtime inside w3wp.exe (the IIS worker process).
Bootstraps your application, effectively calling your Program.cs entry point, but instructs the application to use the IIS HTTP Server (IISHttpServer) instead of Kestrel as its transport.
Routes every incoming IIS request directly to that in process server.
Sends the response back through IIS's native response pipeline.

The result: only one process exists. w3wp.exe is simultaneously the IIS worker and the.NET host. There is no network hop between IIS and your app. Throughput is measurably higher than out of process because requests never leave the process boundary.

The Application Pool for an in process app must be set to No Managed Code. This sounds paradoxical, you are running managed code, but it means IIS itself should not try to load the.NET Framework CLR (the old, v4 CLR). ANCM loads the modern.NET runtime on its own. Letting IIS also try to load a CLR would cause conflicts.

Out of process hosting.

In out of process mode, ANCM acts as a reverse proxy shim inside IIS. It:
Launches a separate dotnet.exe process (or a framework dependent executable) that bootstraps your application with Kestrel listening on a loopback address and a randomly assigned port.
Forwards every incoming IIS request to that Kestrel process over HTTP (loopback, not external).
Relays Kestrel's response back through IIS to the client.

The result: two processes. w3wp.exe is a thin forwarding shell; your actual app runs in a separate dotnet.exe process. IIS's process management (recycling, identity, etc.) controls w3wp.exe, but your app process has its own lifetime, managed by ANCM.

The Application Pool is still set to No Managed Code for the same reason: you do not want IIS loading the old CLR.

Same public request in both cases; the loopback hop only exists out of process.

The Hosting Bundle.

ANCM is not installed by the.NET SDK. It is installed by the.NET Hosting Bundle, which you download separately from the.NET downloads page. The bundle installs:
The.NET Runtime (the shared framework needed to run apps).
The ASP.NET Core Runtime.
ANCM itself, registered as a global native module in IIS.

If you install the SDK on a developer machine and try to host in IIS without the Hosting Bundle, IIS will not know ANCM exists. The web.config will reference a module that doesn't exist, and you will get a 500.0 error. On production servers, always install the Hosting Bundle, not just the runtime.

After installing the Hosting Bundle, you must restart IIS (iisreset) or at minimum recycle the affected Application Pools, because ANCM is loaded at pool startup.

How web.config wires ANCM.

When you publish an ASP.NET Core app, the SDK generates a web.config in the output folder. This file is not the same as a classic ASP.NET web.config full of configuration. It has one job: tell IIS which module handles the app, and in which mode.

A typical generated web.config looks like this:

Key attributes, references ANCM by its registered name. V2 is the current version that supports both hosting models.
processPath, for framework dependent deployments, this is dotnet. For self contained deployments, this is the of your published app.
arguments, the DLL passed to dotnet, or left empty for a self contained exe.
hostingModel, or. This single attribute is the switch between the two modes.
stdoutLogEnabled, set to true only for diagnostics; leave false in production. When enabled, stdout/stderr from your app is written to the file at stdoutLogFile., prevents the ANCM handler from leaking into child applications nested under this one. Almost always correct to include this.

Forwarded headers and the reverse proxy concern.

In out of process mode (and in some in process reverse proxy topologies), IIS sits in front of Kestrel. The request Kestrel sees has IIS's loopback address as the client IP, not the original caller's IP. The original scheme (https), host header, and client IP are carried in, and headers that IIS adds.

For your application to see the real client IP and know it was reached over HTTPS, you must call UseForwardedHeaders in your middleware pipeline:

Call this before authentication middleware and before anything that inspects HttpContext.Connection.RemoteIpAddress or HttpContext.Request.Scheme.

In in process mode this is less critical because IIS IS the server, HttpContext is populated directly from IIS's native request data. But it is still worth configuring if your app sits behind any further layer.

The ASP.NET Core IIS integration middleware (added via CreateDefaultBuilder or the explicit UseIIS / UseIISIntegration call) handles some of this automatically. Understanding the mechanism is still important so you know what to do when it goes wrong.

The No Managed Code pool setting.

When you create an Application Pool for an ASP.NET Core site in IIS Manager, you will see a.NET CLR Version dropdown. Set it to No Managed Code.

This setting controls whether IIS's own CLR hosting (the old v2/v4 CLR loader built into IIS) attempts to initialize. For ASP.NET Core apps, you always want because:
ANCM manages its own runtime initialization independently.
If IIS also tries to load a CLR, you get process initialization conflicts.
It is a signal to anyone reading the config that this pool is not a classic.NET Framework pool.

Do not confuse this with the Managed Pipeline Mode (Integrated vs Classic). For ASP.NET Core, Integrated pipeline mode is correct. The "No Managed Code" is specifically the CLR version, not the pipeline mode.

Publish output structure.

When you run, the output directory contains:
Your app's DLL (MyApp.dll) and its dependencies.
web.config, ANCM wiring (generated by the SDK; do not hand edit unless necessary).
MyApp.exe (for self contained or Windows targeted framework dependent publishes), the host process.
appsettings.json and any static content.
A wwwroot folder if your app has one.

You deploy this entire folder to the IIS site's physical path. You do not need to copy the.NET runtime to the site folder if you used a framework dependent publish (the runtime is already on the machine via the Hosting Bundle). For a self contained publish, the runtime is in the publish folder itself.

The workflow (copy this).

Prerequisites.
IIS is installed and running (covered in L01).
You have a site and Application Pool created (covered in L01, L03).
The.NET Hosting Bundle is installed on the server machine. Download it from the official.NET downloads page. Run iisreset after installing.
You have a.NET SDK installed on your development machine.

Step 1, Create a minimal ASP.NET Core app.

On your development machine, open a terminal:

Open Program.cs. The minimal template gives you something like:

The process name and ID in the response is your proof of which mode is running, this is the diagnostic you'll use in steps 4 and 6.

Step 2, Publish the app.

Inspect the output:

You should see IisDemo.dll, IisDemo.exe, web.config, appsettings.json, and dependency files.

Open web.config and confirm is the default (it is, since.NET Core 3.x).

Step 3, Create the IIS site and Application Pool.

In IIS Manager:
Application Pools becomes Add Application Pool
Name: IisDemoPool.NET CLR Version: No Managed Code
Managed Pipeline Mode: Integrated
Click OK.
Sites becomes Add Website
Site name: IisDemo
Application pool: IisDemoPool
Physical path:
Binding: HTTP, port (or any free port), host name blank
Click OK.
Grant the pool identity read/execute access to. In PowerShell:

Step 4, Verify in process mode.

Open a browser and navigate to. You should see output like:

The process name is w3wp, the IIS worker process. That is your confirmation: in in process mode, your application's code is running directly inside w3wp.exe. There is no separate dotnet process.

In Task Manager or Process Explorer, find w3wp.exe. You will NOT see a separate dotnet.exe for this app.

Step 5, Switch to out of process mode.

Edit. Change one attribute:

Save the file. IIS detects changes to web.config automatically and recycles the application. No manual restart needed.

Step 6, Verify out of process mode.

Refresh. You should now see:

The process name is now dotnet, a separate process. In Task Manager, you will see both w3wp.exe (the IIS worker pool, thin forwarding shell) and a separate dotnet.exe (your actual app).

The port that dotnet.exe listens on internally is a loopback port chosen by ANCM, you do not configure it and it is not externally accessible.

Step 7, Enable stdout logging temporarily (for diagnostics).

If the app fails to start, enable stdout logging to see what went wrong. Edit web.config:

Create the logs folder first:

The pool identity needs write access to the logs folder. Stdout logs are named with a timestamp and PID, look for the newest file. Disable stdout logging once you have captured what you need. Leaving it enabled in production causes log files to grow without bound.

Step 8, Switch back to in process and confirm pool setting.

Set hostingModel back to inprocess in web.config. In IIS Manager, double check:
IisDemoPool becomes Basic Settings becomes.NET CLR Version is No Managed Code.
Managed Pipeline Mode is Integrated.

Refresh the browser. Process name should be w3wp again.

Produce the artifact.

Below is the complete web.config you will end up with for each mode. Keep both versions and the switching instruction as your operational reference.

In process web.config.

Out of process web.config.

Process identity decision table.

Forwarded headers middleware snippet.

Add at the top of Program.cs.

Pitfalls.
Installing the Runtime without the Hosting Bundle.

Symptom: HTTP 500.0, ANCM In Process Handler Load Failure, or IIS returns a blank page / generic server error.

Cause: The runtime alone does not install ANCM. You installed the or the, but not the Hosting Bundle.

Fix: Download and install the.NET Hosting Bundle from the.NET downloads page. Run iisreset after installation. Verify ANCM is registered by opening IIS Manager becomes server node becomes Modules and searching for AspNetCoreModuleV2.
Application Pool CLR version set to v4.0 instead of No Managed Code.

Symptom: App starts but behaves oddly, or you see CLR initialization errors in Event Viewer.

Cause: The pool has selected, so IIS tries to load the legacy CLR. ANCM also tries to load the modern runtime. They conflict.

Fix: In IIS Manager, open the pool's Basic Settings. Set.NET CLR Version to No Managed Code. Restart the pool.
Forgetting in web.config.

Symptom: A child application nested under this site (e.g., ) stops working, returning 500 errors even though the child app has nothing to do with ASP.NET Core.

Cause: IIS configuration inheritance means the and elements cascade down into child applications. ANCM then intercepts requests meant for a completely different handler.

Fix: Always include wrapping your section. The dotnet publish SDK generates this by default; check that you have not stripped it when hand editing.
Physical path permissions insufficient.

Symptom: HTTP 500.19, Configuration error, or HTTP 403.14, Forbidden.

Cause: The Application Pool identity  does not have read access to the publish folder, or does not have execute access on the DLL.

Fix: Grant RX (read, execute) to the pool identity on the publish folder. If you are writing stdout logs, grant F (full control) or at minimum W (write) on the logs subfolder only. Use icacls as shown in Step 3.
Leaving stdoutLogEnabled="true" in production.

Symptom: Disk fills up over days/weeks. Performance degrades.

Cause: Every request causes stdout flush operations. Log files accumulate under stdoutLogFile path with no rotation.

Fix: in web.config after you finish diagnostics. Use structured logging to a proper sink (Application Insights, Seq, Windows Event Log) for production observability.
Out of process: app doesn't restart after a crash.

Symptom: App returns 502.3 or 503 after the dotnet.exe process crashes. Stays down.

Cause: ANCM has a startup retry limit and a rapid fail protection timer. If the child process crashes too many times in a short window, ANCM stops trying to restart it.

Fix: In web.config, you can adjust rapidFailsPerMinute on the element. Check the Application Event Log for ANCM 1005/1006 events that explain why the process is not being restarted. Fix the underlying crash first.
In process: UseForwardedHeaders not called, real client IP missing.

Symptom: Logs show as client IP for all requests. HTTPS redirect loops or mixed content errors because Request.Scheme returns http inside the app.

Cause (out of process): IIS is a reverse proxy; Kestrel sees the loopback connection.

Cause (in process through another upstream proxy): If IIS itself is behind a load balancer or ARR, the forwarded headers still need to be consumed.

Fix: Add UseForwardedHeaders as shown in the artifact section. Also verify that KnownProxies or KnownNetworks is configured if your proxy is not.
Deploying a self contained app but using.

Symptom: 502.5, Process Failure. ANCM cannot find dotnet on PATH, or finds the wrong version.

Cause: Self contained publish embeds the runtime; you do not need (or want) to invoke the system dotnet host. The published folder contains IisDemo.exe, which should be invoked directly.

Fix: For self contained publishes, change processPath to the exe name:

generates the correct web.config automatically, this problem only surfaces when you hand edit web.config or copy config from a framework dependent deployment.

Terms used.

ANCM (ASP.NET Core Module)
A native IIS module (aspnetcorev2.dll) that bridges IIS's Win32 request pipeline to an ASP.NET Core application. Installed via the.NET Hosting Bundle.

In process hosting
A hosting model where ANCM starts the.NET runtime and your app inside w3wp.exe. The IIS HTTP Server (IISHttpServer) replaces Kestrel as the transport. Highest performance; one process.

Out of process hosting
A hosting model where ANCM starts a separate dotnet.exe process running Kestrel, and IIS forwards requests to it over a loopback connection. More process isolation; two processes; slight additional latency.

Hosting Bundle
A combined installer that places the.NET Runtime, the ASP.NET Core Runtime, and ANCM onto a Windows server. Distinct from the.NET SDK. Required on every IIS host machine.

No Managed Code
The Application Pool.NET CLR Version setting that tells IIS not to initialize the legacy v2/v4 CLR. Always used for ASP.NET Core pools because ANCM manages its own modern runtime initialization.

Kestrel
The cross platform, managed HTTP server built into ASP.NET Core. In in process hosting it is replaced by IISHttpServer. In out of process hosting it runs in the child process and is the actual HTTP listener.

IISHttpServer
The in process IIS transport adapter for ASP.NET Core. It implements the same IServer interface Kestrel does but routes requests directly through the IIS native pipeline without a loopback hop.

web.config (ANCM context)
In ASP.NET Core deployments, web.config has a narrow role: it configures the ANCM handler and the element. It is generated by. It is not a general.NET configuration file; appsettings.json holds application settings.

processPath
The attribute that specifies what executable ANCM should launch. dotnet for framework dependent; the app's for self contained.

hostingModel
The attribute that switches between inprocess and outofprocess. The single knob you flip to change the entire architectural model.

stdoutLogEnabled
An attribute that captures stdout/stderr from the app process to a file. Invaluable for startup failures; leave false in normal operation.

Forwarded Headers
HTTP headers (, ) that IIS (as a reverse proxy in out of process mode) adds to carry the original client IP and scheme to the downstream Kestrel process. Consumed via UseForwardedHeaders middleware.

A attribute in web.config that prevents ANCM handler configuration from cascading into nested IIS child applications. Standard boilerplate in published web.config files.

Rapid fail protection
An ANCM out of process feature that stops restarting the child process if it crashes repeatedly within a time window. Prevents runaway restart loops; visible in the Event Log.

Going deeper.

You now have a working mental model of what ANCM does and how web.config exercises it. The logical next investments:

Understand CreateDefaultBuilder and the IIS integration call. When you call, the builder automatically calls UseIIS when it detects an in process IIS environment, and UseIISIntegration when it detects out of process. These methods set up the correct transport and configure forwarded header consumption automatically. Reading the ASP.NET Core source for these methods cements your model of what the Hosting Bundle + ANCM wire up vs. what the framework configures itself.

Explore environment variables passed by ANCM. In out of process mode, ANCM sets ASPNETCORE PORT and ASPNETCORE APPL PATH in the child process's environment. These let Kestrel know where to listen and what base path it's mounted at. Understanding this is useful when you see port conflicts or base path routing bugs. Concretely, the dotnet.exe child process ANCM launches sees an environment shaped like:

ASPNETCORE PORT is the loopback port ANCM picked and is expecting Kestrel to bind to; if your app's Program.cs hardcodes a different port with UseUrls, the two disagree and requests never arrive.

Read the ANCM event log entries. When ANCM fails to start your app, it writes structured events to the Windows Application Event Log with source. These events are the fastest path to diagnosis. Knowing codes like 1000 (startup failure), 1005 (process failure), and 1006 (rapid fail triggered) will save hours of guesswork.

Study self contained vs. framework dependent deployments and their security/patching implications. A framework dependent deploy means a single Hosting Bundle update on the server patches all apps. A self contained deploy means patching the runtime requires redeploying each app. Both are valid; the choice depends on your operational model.

Next rung, L07: TLS, Certificates, SNI, and HTTPS the Right Way. Now that you can host ASP.NET Core correctly on IIS, the next question is: how do you terminate TLS at IIS and serve your app over trustworthy HTTPS, including across multiple sites sharing a single IP? L07 covers certificate binding, SNI, HTTP Strict Transport Security, and the OS level SChannel knobs that govern which TLS versions and ciphers are negotiated.


Part 11. Tls Certificates Sni And Https Hardening.

TLS, Certificates, SNI, and HTTPS the Right Way.
Trust is not automatic: a certificate is a signed claim about identity; IIS is just the lockbox that holds it and presents it, every other decision happens at the OS and network layers underneath.

Tier: Advanced Lesson handle: Bind a certificate to an HTTPS site using SNI so it coexists with another TLS site on the same IP, force HTTP to HTTPS redirect with HSTS, then validate the deployed configuration with an external TLS scanner and explain every finding; describe your zero downtime rotation procedure.

Intuition.

Imagine your server is a concierge desk at a large hotel. Every guest (browser) walks in and says "I need to speak with someone from room 443." The problem is that hundreds of guests arrive at the same front door, and each is looking for a different guest by name, api.example.com, shop.example.com, admin.example.com, but the door only has one number on it: port 443.

Before Server Name Indication (SNI) existed, the concierge had to pick one set of credentials (one certificate) to show every guest the moment they walked in, before the guest had even said their name. That forced operators to put every hostname in a single certificate (a Subject Alternative Name list) or give each site its own IP address.

SNI changed the game. Now, as soon as the guest walks in, before the TLS handshake completes, they whisper their destination name in plaintext. The concierge hears it, reaches into the right drawer, pulls out the matching certificate, and the handshake proceeds with the right identity. One IP, many sites, each with its own certificate.

Everything else in this lesson flows from that single idea: TLS is a handshake protocol that happens before HTTP, which means IIS must pick the certificate before it knows anything about the HTTP request. SNI is the mechanism that lets it pick correctly.

What's Actually Happening.

The handshake, layer by layer.

When a client connects to port 443, the sequence is:
TCP three way handshake, just bytes flowing; IIS's kernel mode driver (HTTP.sys) accepts the connection.
TLS ClientHello, the client advertises its supported TLS versions, cipher suites, and, crucially, the SNI extension (server name). This extension carries the hostname in plaintext. HTTP.sys reads it here, before any encryption has been established.
Certificate selection, HTTP.sys consults the binding table built from IIS's site bindings. It matches the SNI hostname to a binding and retrieves the associated certificate from the Windows certificate store.
TLS ServerHello + Certificate, HTTP.sys sends the selected certificate to the client and negotiates a cipher suite.
Key exchange and session keys, depending on the negotiated cipher suite (ECDHE, etc.), both sides derive symmetric session keys.
HTTP request/response, only now does the actual HTTP traffic flow, encrypted inside the TLS tunnel.

IIS itself is largely a passenger for steps 1, 5. The heavy lifting happens in HTTP.sys (kernel mode) and Schannel (the Windows TLS implementation in schannel.dll). This is why TLS protocol versions and cipher suites are not configured in IIS Manager, they are configured at the Windows/Schannel level, and every application that uses Schannel inherits those settings.

Certificate selection happens before any HTTP bytes exist, SNI is what makes that selection hostname aware.

The Windows certificate store.

Windows maintains a hierarchical store of certificates. The relevant locations for IIS server certificates are:
Local Machine Personal, this is where IIS looks. Your server certificate with its private key must live here.
Local Machine Trusted Root Certification Authorities, root CA certificates that the OS trusts when validating outbound connections or client certificates.
Local Machine Intermediate Certification Authorities, intermediate CA certificates used to complete the chain presented to clients.

When you import a certificate for IIS, you are importing it (with private key, typically from a file) into the Local Machine Personal store. The private key is protected by ACLs; the application pool identity that IIS runs as must have read access to it, which IIS Manager handles automatically when you bind a certificate through the UI.

IIS binding table and SNI flag.

In IIS, each site has one or more bindings defined by the tuple. For HTTPS with SNI, the binding looks like:

Crucially, when you set a hostname in an HTTPS binding, IIS Manager asks you whether to require SNI. When SNI is required, HTTP.sys will only select this certificate when the client sends a matching SNI extension. A client that does not send SNI at all will not match this binding (it falls back to the default, or gets an error). Modern browsers all send SNI; requiring it is safe for public facing sites today.

Under the hood, HTTP.sys registers each binding using. You can inspect the live binding table with:

Each entry shows the certificate hash, the application ID (IIS's GUID), and the SNI flag. This is the ground truth, what HTTP.sys will actually use, regardless of what IIS Manager displays. A single entry for an SNI binding looks like:

If reads false here for a binding you expect to share an IP with other sites, that binding will act as a fallback for any client that does not send SNI, check "Require Server Name Indication" in the binding dialog.

The certificate chain and trust.

A server certificate is almost never self signed. It is issued by an intermediate CA, which is signed by a root CA. The root CA is what the client's OS trusts. When IIS presents a certificate, it should present the full chain, leaf + all intermediates, so the client can validate the chain without having to fetch intermediates separately. Missing intermediates are one of the most common causes of "not trusted" errors that only appear in some clients (e.g., mobile browsers that do not cache intermediates).

IIS assembles the chain automatically by looking up intermediates in the Local Machine certificate stores. If your intermediate is not installed, the chain will be incomplete. Always install intermediate certificates in Local Machine Intermediate Certification Authorities, not in Personal.

Schannel: the OS level TLS knobs.

Protocol versions (TLS 1.0, 1.1, 1.2, 1.3) and cipher suites are controlled by Schannel, configured in the Windows Registry under:

and for cipher suite ordering:

Because this is OS wide, disabling TLS 1.0 in Schannel disables it for every application on the machine, IIS, SQL Server, WinRM, everything. This is intentional: it is a single authoritative policy point. Tools like IIS Crypto (a free GUI by Nartac Software) write these registry keys for you and let you apply a named policy (e.g., "Best Practices") rather than editing the registry by hand.

Do not treat specific recommendations in this lesson as gospel. The cipher suite landscape evolves continuously as weaknesses are discovered. Treat "what should I enable?" as a question you answer by consulting current guidance from:
Mozilla SSL Configuration Generator
SSL Labs / Qualys documentation
NIST SP 800 52 (US federal guidance)
Your organization's security policy

The architectural lesson is: know where the knob is and what it affects. Leave the specific values to current authoritative sources.

HSTS: making the redirect stick.

HTTP Strict Transport Security (HSTS) is an HTTP response header that instructs the browser to never send a plain HTTP request to this origin again for a specified duration. Once a browser has seen an HSTS header for shop.example.com with, it will internally redirect to before sending a network request, the HTTP redirect never even leaves the browser. This defeats SSL stripping attacks and eliminates the unencrypted first request that a traditional server side redirect leaves open.

HSTS with includeSubDomains extends the policy to all subdomains. preload signals that you consent to the domain being added to browser preload lists (built into the browser binary), which provides protection even on first visit, before any HSTS header has been seen. Preload is a serious, hard to reverse commitment, do not add it lightly.

Centralized Certificate Store for farms.

When you run a web farm (multiple IIS servers behind a load balancer), managing certificates on each node separately is error prone. IIS supports a Centralized Certificate Store (CCS), a UNC share from which all nodes load certificates. Certificates are named with the exact hostname they serve (e.g., shop.example.com.pfx) and all nodes read from the share, eliminating per node manual imports. CCS is configured at the server level in IIS Manager under "Centralized Certificates" in the feature view.

The Workflow (copy this).

This procedure binds two TLS sites to one IP using SNI, enforces HTTPS with HSTS, and validates the result. Do this on a test machine or staging environment first.

Prerequisites.
Two hostnames resolving to the same server IP: and.
Two certificates (or one SAN certificate covering both, but for SNI practice, use separate certificates) imported into Local Machine Personal.
Both sites already created in IIS (see L01, L02) on port 80.

Step 1: Import the certificates.

If you have files:

Verify both appear:

Note the thumbprint for each certificate, you will need them.

Step 2: Add HTTPS bindings with SNI in IIS Manager.

For site a:
Open IIS Manager. Select site a in the tree.
In the Actions pane, click Bindings. then Add.
Set:
Type: https
IP address: All Unassigned (or your specific IP)
Port: 443
Host name:
Check Require Server Name Indication
SSL certificate: select the site a certificate from the dropdown
Click OK.

For site b: repeat, entering and selecting the site b certificate.

Both sites now share port 443 on the same IP. HTTP.sys distinguishes them by SNI.

Step 3: Verify the binding table.

You should see two entries, one per hostname. If only one appears, the second binding did not register, check the IIS Manager UI for errors and ensure both certificates are in.

Step 4: Force HTTP to HTTPS with a redirect.

The cleanest way in IIS is a URL Rewrite rule at the site level (requires the URL Rewrite module from L08 territory, but it is almost always installed). Add to each site's web.config:

This redirects any plain HTTP request to the HTTPS equivalent using a 301. The server variable preserves the original hostname, so becomes.

Step 5: Add HSTS.

HSTS is a response header. In IIS, add it via a custom header on the HTTPS site. In web.config, inside:

Important: Only serve this header on HTTPS responses. The URL Rewrite rule above ensures that HTTP requests never reach the application, so this header will only be served after the redirect has already occurred, which is correct. Do not add this header to the HTTP (port 80) binding's response.

Start with a small (e.g., five minutes) until you are confident the HTTPS configuration is stable. Ramp up to a year  only when everything is working correctly. Do not add preload until you are sure the domain and all its subdomains will be HTTPS only permanently.

Step 6: Validate with an external TLS scanner.

Once DNS resolves and the site is reachable from the internet, run it through SSL Labs (Qualys):

Walk through the report:

The overall grade (A, A+, B.) is a quick sanity check, but read the individual findings. An "A" grade with TLS 1.0 still enabled for legacy clients is a different risk posture than an "A+" with only modern protocols. Decide consciously; do not chase the grade without understanding why.

For internal sites not reachable from the internet, use testssl.sh (a shell script) or SSLyze (Python) run from a machine that can reach the server.

Step 7: Harden protocol versions and cipher suites.

Use IIS Crypto or write the registry keys directly. The principle:
Disable: SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1 (check your legacy client matrix first)
Enable: TLS 1.2, TLS 1.3
Disable: RC4, DES, 3DES, export ciphers, NULL ciphers
Enable: AES GCM suites, ChaCha20 Poly1305, forward secret key exchange

Consult the Mozilla SSL Configuration Generator for a current recommended cipher suite list for "Modern" or "Intermediate" compatibility. The generator outputs configuration for multiple server types; for Windows/Schannel, use the Schannel output or the IIS Crypto equivalent policy.

After changing Schannel settings, you must restart the server or at minimum the HTTP service. These changes take effect at the OS level, not the IIS application level:

Produce the Artifact.

Below is the complete web.config snippet that handles the HTTPS redirect and HSTS header. Paste this into each site's web.config root block. This is the deliverable you produce once per site:

Checklist before calling this done:
Both sites have HTTPS bindings with "Require Server Name Indication" checked
lists both hostnames
Browsing redirects to (301)
Browser padlock shows no warnings; certificate chain is complete
SSL Labs report shows no critical findings
HSTS header is present in HTTPS responses (check with )
IIS Crypto or equivalent applied and server restarted
Expiry date logged; renewal reminder scheduled

Zero Downtime Certificate Rotation Procedure.

Certificates expire. The goal is to replace the certificate without any moment of downtime or certificate error for visitors.

The core principle.

IIS bindings reference a certificate by thumbprint. When you install a new certificate and update the binding to point to it, HTTP.sys swaps to the new certificate for new connections while in flight TLS sessions continue to completion. There is no need to stop IIS.

Step by step rotation.

1. Obtain the new certificate before the old one expires.
Work at least 30 days ahead. If you are using Let's Encrypt or another ACME provider with automation (e.g., ), this step is automated.

2. Import the new certificate into Local Machine Personal.

3. Update the IIS binding to use the new certificate.

In IIS Manager:
Open site a becomes Bindings becomes select the HTTPS/443 binding becomes Edit
Change the SSL certificate dropdown to the new certificate
Click OK

Or via PowerShell (requires the WebAdministration module):

4. Verify the swap.

Confirm the certificate hash matches your new thumbprint.

5. Test with a browser and SSL Labs before removing the old certificate.

Do not remove the old certificate until you have confirmed the new one is serving correctly. Old TLS sessions (if any are still alive from the previous negotiation) use the session's already negotiated keys, not the certificate, so this is safe.

6. Remove the old certificate from the store.

7. Update your expiry tracking system. Set a reminder for 60, 90 days before the new certificate expires.

Automation note.

For public facing sites, strongly consider an ACME client that automates this entire loop. (formerly ) integrates with IIS and handles Let's Encrypt issuance, binding updates, and scheduled renewal via Windows Task Scheduler, making manual rotation largely unnecessary for sites that qualify. For privately issued or EV certificates, the manual procedure above remains the standard approach.

Pitfalls.

"Certificate not trusted" on mobile but fine on desktop.

Cause: The intermediate CA certificate is missing from the chain you serve. Desktop browsers (especially Chrome on Windows) cache intermediates aggressively and fetch them via AIA (Authority Information Access) extension. Mobile browsers often do not.

Fix: Install all intermediate certificates in Local Machine Intermediate Certification Authorities. Run SSL Labs, it explicitly reports "Chain issues: Incomplete" if any intermediates are missing.

Two HTTPS sites on the same port, one shows the wrong certificate.

Cause: One binding does not have "Require Server Name Indication" checked, or you are testing with a tool or browser that does not send SNI.

Fix: Open IIS Manager becomes Bindings for the problematic site becomes Edit becomes confirm "Require Server Name Indication" is checked. In, look for entries with format (without an SNI hostname) versus format. An IP based binding acts as a catch all fallback.

HTTP redirect loop.

Cause: The HTTPS site also has the URL Rewrite HTTPS redirect rule, so HTTPS requests match the redirect rule and loop. Or the load balancer terminates TLS and forwards HTTP to IIS, making always appear as OFF.

Fix for load balancer termination: Change the rewrite condition to check the header instead:

Only do this if you fully trust the upstream proxy (it must be within your own infrastructure).

IIS Crypto changes had no effect.

Cause: The server was not fully restarted. Schannel reads its configuration at boot or when the HTTP service restarts, changes to the registry are not picked up live.

Fix: Run or restart the server entirely.

HSTS blocks access after certificate breaks.

Cause: A browser that received a year long HSTS header will refuse to make plain HTTP connections to the domain. If your certificate then becomes invalid (expired, wrong hostname, self signed), the browser will show a hard error with no "proceed anyway" option.

Fix prevention: Always test HTTPS thoroughly before setting a long. Use a short max age (300, 3600 seconds) during rollout. Only extend to a year when the configuration is stable and you have automated renewal in place.

Private key access denied after certificate import.

Cause: The application pool identity does not have read permission to the private key in the certificate store.

Fix: When binding a certificate through IIS Manager, it automatically grants the app pool identity read access to the private key. If you bind via netsh or PowerShell, grant access manually:

The simpler path: always bind through IIS Manager or use the WebAdministration module, which handles the ACL automatically.

Certificate works in browser but not in API to API calls.

Cause: Server to server calls often use the system's certificate validation, which requires the full chain to be trusted in the Local Machine Trusted Root store of the calling machine. The calling machine may not trust your CA.

Fix: Install the root CA certificate in the calling machine's Local Machine Trusted Root Certification Authorities store. For internal PKI, this is typically distributed via Group Policy.

Terms Used.

SNI (Server Name Indication)
A TLS extension where the client includes the target hostname in the ClientHello message, sent before encryption is established. Enables the server to select the correct certificate for the connection.

Schannel
Microsoft's implementation of TLS/SSL, implemented in schannel.dll. It is the OS level TLS engine that IIS.NET, SQL Server, and other Windows components use. Protocol versions and cipher suites are configured here, not in IIS.

HTTP.sys
The Windows kernel mode HTTP listener. It owns the socket, performs TLS negotiation using Schannel, and routes completed requests to the correct IIS application pool. The binding table that maps to a certificate lives in HTTP.sys.

Certificate store
A Windows OS facility for storing X.509 certificates and (optionally) private keys. IIS server certificates live in Local Machine Personal.

Certificate chain
The ordered sequence of certificates from the server's leaf certificate up through one or more intermediate CAs to a root CA trusted by the client. A broken or incomplete chain causes trust failures.

PFX / PKCSnumber 12
A binary file format that bundles a certificate together with its private key (and optionally the certificate chain) into a single password protected file. This is the standard import/export format for IIS server certificates.

Thumbprint
A SHA 1 (or SHA 256) hash of a certificate's DER encoded bytes, used as a unique identifier within the certificate store. IIS bindings reference certificates by thumbprint, not by name.

HSTS (HTTP Strict Transport Security)
An HTTP response header  that instructs browsers to use HTTPS exclusively for the specified duration. Prevents protocol downgrade attacks and unencrypted first requests.

HSTS preload
An opt in mechanism where a domain is hardcoded into browser binaries as HTTPS only. Provides first visit protection before any HSTS header has been seen. Managed at hstspreload.org. Hard to reverse once submitted.

Centralized Certificate Store (CCS)
An IIS server farm feature that stores PFX files on a network share, named by hostname. All nodes load certificates from the share, eliminating per node imports.

Forward secrecy (Perfect Forward Secrecy / PFS)
A property of key exchange algorithms (ECDHE, DHE) where each session uses a unique ephemeral key. Compromise of the server's long term private key does not allow decryption of previously recorded sessions.

AIA (Authority Information Access)
An X.509 certificate extension that contains a URL where the issuing CA's certificate can be downloaded. Browsers use this to fetch missing intermediates. Relying on AIA rather than serving the full chain is fragile.

IIS Crypto
A third party GUI tool (by Nartac Software) that writes Schannel registry keys to enable/disable protocol versions and cipher suites. Simplifies what would otherwise be tedious manual registry editing.

win acme
An open source Windows ACME client that automates Let's Encrypt certificate issuance and IIS binding updates, with scheduled renewal via Windows Task Scheduler.

SSL Labs / Qualys SSL Test
A widely used external service that performs a comprehensive TLS configuration analysis of a publicly reachable HTTPS endpoint and assigns a grade. The definitive external validation tool for public sites.

Going Deeper.

Immediate next steps:
Run testssl.sh or SSLyze against your staging site before it is public, these are scriptable and can be wired into a CI pipeline.
Read the Mozilla SSL Configuration Generator's explanation of "Modern" vs "Intermediate" compatibility levels. Understand the trade off: modern suites drop old clients; intermediate retains broader compatibility. Know which one applies to your audience.
If you are on a web farm, set up Centralized Certificate Store now, before you have a dozen nodes to update manually.
Explore for any site using publicly trusted certificates, automated renewal eliminates an entire category of production incident.

The Schannel registry path, open this in regedit after an IIS Crypto change and read what it wrote. Understanding the registry representation makes you independent of any GUI tool.

Client certificate authentication is a natural extension of everything in this lesson: instead of the server proving its identity to the client, the client proves its identity to the server using a certificate. IIS supports this via. It is the strongest form of authentication IIS can perform at the transport layer, and it is the conceptual bridge to L08, where you examine authentication and authorization in the HTTP pipeline, including Windows Authentication, Kerberos, and where the IIS edge ends and the application begins.

Next lesson becomes L08: Authentication, Authorization, and URL Rewrite, positioning authentication at the server edge, shaping URLs before they reach app code, and understanding the Kerberos double hop trap.


Part 12. Authentication Authorization And Url Rewrite.

Authentication, Authorization, and URL Rewrite.
Own the front door: Position identity verification and URL canonicalization at the server edge so your application receives clean, authenticated requests before it runs a single line of code.

Tier: Advanced Lesson handle: Configure Windows Authentication on an intranet app and confirm the authenticated principal flows to the app, then author a URL Rewrite ruleset that canonicalizes the host and path and redirects legacy URLs; explain when each request is redirected (client sees it) versus rewritten (transparent) and the Kerberos delegation pitfall.

Intuition.

Imagine a large office building with a security desk in the lobby and a receptionist who normalizes every visitor's name before printing their badge. Two things happen before any employee even sees the visitor: the guard checks their ID, and the receptionist corrects "Bob Smith" to "Robert Smith, Contractor" so everyone inside knows exactly who they're dealing with. Neither the guard nor the receptionist is part of any individual department, they're shared infrastructure that every department benefits from without knowing the details.

IIS authentication and URL Rewrite are exactly those two roles.

Authentication is the lobby guard. IIS intercepts the HTTP request before it reaches your application and challenges the client to prove who they are, via a browser negotiation, a certificate, or a plain username/password dialog. By the time the request crosses the threshold into your app, a verified identity is already attached.

URL Rewrite is the receptionist. Before passing the request deeper into the pipeline, it normalizes what it received: strips www. from the hostname, upgrades to, maps a legacy path to. The application never sees the raw, dirty URL, it sees the canonical form the rewrite rule dictated.

The authorization rules layer sits between those two: once IIS knows who the visitor is, it can decide whether they're even allowed on this floor before ever calling the elevator (your application).

When you own all three, authentication scheme, authorization rules, and URL shape, you push a massive amount of cross cutting logic out of your application code and into durable, version controllable IIS configuration.

What's actually happening.

The IIS authentication pipeline.

IIS ships with several authentication modules, each implemented as a native module in the pipeline (see L05). Only one module actually authenticates, the others either challenge, pass through, or deny. Each module is registered independently and can be enabled or disabled per site, per application, even per folder via web.config.

Anonymous Authentication
When enabled, any unauthenticated request that makes it through all other modules is accepted and runs under the anonymous user identity. By default this is IUSR, a built in local account with intentionally narrow permissions. This is distinct from the application pool identity (e.g., ), which is the process credential. The anonymous user is the request credential used for file system ACL checks when IIS reads static files. If you want anonymous file access to use the pool identity instead of IUSR, you enable "Connect as Application Pool Identity" on the anonymous authentication settings, a common requirement when your pool runs as a managed service account that owns the content directory.

Basic Authentication
The browser pops a plain username/password dialog. Credentials are sent base 64 encoded in the header, not encrypted, so Basic auth over plain HTTP is a serious mistake. Always pair Basic auth with TLS (L07). IIS validates the credentials against local or domain accounts via the Win32 LogonUser API. The resulting Windows identity is attached to the request. Basic auth works over any HTTP client, which makes it popular for APIs and legacy integration scenarios.

Windows Authentication (Negotiate / NTLM / Kerberos)
This is the intranet workhorse. The client and server negotiate a challenge response protocol through a series of / exchanges. No password ever crosses the wire in cleartext.

The Negotiate provider tries Kerberos first; if it fails (wrong SPN, not domain joined, etc.) it falls back to NTLM. NTLM is a challenge response protocol that works in workgroup and cross forest scenarios but does not support credential delegation. Kerberos uses tickets issued by the domain controller and does support delegation, which is both its power and its trap (see Pitfalls).

When Windows Authentication succeeds, IIS attaches a WindowsIdentity to the request. In ASP.NET Core (L06), that identity is surfaced via HttpContext.User when you configure the Windows auth middleware.

No password crosses the wire, the browser negotiates a token exchange transparently once it holds a domain session.

Client Certificate Mapping
Requires TLS with client certificates (L07). IIS reads the certificate from the TLS handshake and maps it to a Windows account, either via Active Directory (DS mapper) or a locally configured one to one / many to one mapping table. This is the most friction free form of machine to machine authentication: no password prompts, no browser interaction.

The authentication module order matters. IIS evaluates them in a fixed internal order, not the order you list them in configuration. Anonymous is always last, it is the catch all when nothing else claimed the request. Windows auth, Basic, and Digest run before Anonymous. You can enable multiple schemes simultaneously; some clients prefer one, some prefer another.

How the authenticated identity reaches your application.

For classic ASP.NET (MVC, Web Forms), IIS integrates directly: it sets Thread.CurrentPrincipal and HttpContext.Current.User before your code runs. You call User.Identity.Name and get the domain username.

For ASP.NET Core (the primary target audience of this guide), the ANCM (L06) is the bridge. In in process hosting, the Windows token is available to the CLR natively. In out of process hosting, the token is forwarded via the HTTP header, and the ASP.NET Core Windows Authentication middleware reads it. Either way, you need UseAuthentication in your middleware pipeline and the NegotiateAuthenticationHandler (or the IIS integration helper ) wired up for the identity to appear correctly.

IIS Authorization Rules.

Authorization Rules (the section in web.config or set via IIS Manager) are evaluated after authentication. They are a blunt instrument: allow or deny, by verb (GET, POST), by user, by role, by IP. They run inside the UrlAuthorizationModule.

The rules are evaluated top down; the first match wins. This particular snippet allows anyone in the group and denies everyone else, producing a or for unauthorized callers before the request touches your application code.

IP and Domain Restrictions is a separate feature (requires the "IP and Domain Restrictions" role service). It enforces rules based on the client's IP address or reverse DNS hostname, before authentication even runs. Useful for locking an admin endpoint to a known management subnet.

The URL Rewrite module.

URL Rewrite is a free, separately installed IIS module (download from the IIS.net extensions gallery; verify current availability there). Once installed, it adds sections to web.config and exposes rules in IIS Manager under each site.

A rule has three parts:
Match, A regex or wildcard pattern applied to the request URL (the path portion by default). Capturing groups become, etc.
Conditions, Optional additional checks: server variables (, ), request headers, query strings. Conditions can be combined with AND or OR logic.
Action, What to do when the match (and all conditions) succeed:
Redirect, Return a 301/302/307/308 to the client. The client makes a new request. The client sees the new URL in its address bar. Cacheable for 301/308; appropriate for canonical URL changes.
Rewrite, Silently substitute the URL that IIS continues processing internally. The client never knows; its address bar does not change. Appropriate for path normalization, reverse proxying, and routing legacy paths to new handlers.
Custom Response, Return a fixed status code (e.g., 403 Forbidden) without touching the application.
None, Stop rule processing (break out of a rule group).

Inbound rules operate on the incoming request URL, before any handler processes it. This is where you do redirects, rewrites, and routing.

Outbound rules operate on the response, specifically on response headers and body content. They let you rewrite Location headers (for proxied sites where the backend emits absolute URLs that leak internal hostnames) or patch hyperlinks in HTML. Outbound rewriting is expensive, it buffers the entire response body, and should be used sparingly.

Rewrite maps are lookup tables: a named dictionary of key value pairs you can reference inside rules with. Useful for maintaining a flat redirect table (old slug becomes new slug) without writing a separate rule per entry.

Server variables available in conditions.

URL Rewrite exposes the full IIS server variable set as condition inputs. The most commonly used:

The workflow (copy this).

Part A, Enable and test Windows Authentication.

1. Install the Windows Authentication role service.
In Server Manager. On a developer machine running IIS Express, Windows auth is available but you must enable it in the project's launchSettings.json and web.config, IIS Express has its own feature flags.

2. Disable Anonymous Authentication on the target application.
In IIS Manager, select your site or application node. Open Authentication. Set to Disabled. Set to Enabled. Leave all other providers disabled unless you have a specific reason.

Equivalently in web.config (or applicationHost.config if you want site level inheritance):

List Negotiate before NTLM so Kerberos is attempted first; NTLM is the fallback.

3. Configure your ASP.NET Core application to accept the Windows identity.
In Program.cs:

Add to a controller action (or use RequireAuthorization on an endpoint group). Without the attribute, ASP.NET Core won't even trigger the challenge, it will hand an anonymous request straight to your code.

4. Verify the principal flows through.
Add a temporary debug endpoint:

Navigate to in a browser on the same domain. You should see your domain username, and or. If you see null or anonymous, backtrack to step 3, the middleware chain is likely misconfigured.

5. Add an authorization rule.
Now that authentication works, restrict access to a specific AD group:

Apply. Users not in that group receive a 403; users not authenticated at all receive a 401 (which triggers the browser to re negotiate).

Part B, Author a URL Rewrite ruleset.

6. Install the URL Rewrite module.
Download from the IIS extensions page and run the installer. After installation, appears as a feature icon in IIS Manager at the server, site, and application levels. The module adds support to system.webServer in web.config.

7. Add the canonical host redirect.
Enforce a single canonical hostname. This example redirects www.example.com to example.com:

means: once this rule fires, skip all remaining rules for this request. Always set this on redirect rules; otherwise later rules evaluate the original URL on a request that is already being redirected, which causes confusing behavior.

8. Enforce HTTPS.
Redirect any plain HTTP request to the HTTPS equivalent:

Note: include in the redirect target so the rule works for any hostname the site answers to. If you hardcode example.com here and also have the www strip rule above, make sure the HTTPS rule runs after the www strip, order matters.

9. Rewrite a legacy path transparently.
The old site had. The new site expects. You want the old URL to keep working without a redirect (for internal tooling that can't be updated):

is the first capturing group from the condition match (the in the query string pattern). would be the first group from the URL match. Both are available simultaneously.

10. Verify ordering and test each rule.
In IIS Manager, open URL Rewrite select your ruleset use the Test Pattern button on each rule to verify the regex before deploying. Commit the web.config to source control and deploy. Test with to inspect the response headers without following redirects:

Produce the artifact.

A complete web.config block combining both authentication configuration and a URL rewrite ruleset for an intranet ASP.NET Core app:

What each numbered rule does, in plain English:

Pitfalls.

Pitfall 1: Anonymous Authentication left enabled alongside Windows Authentication.

Symptom: Your app works for everyone, even people not on the domain. is always true but is empty or null.

What happened: IIS processes authentication modules in order and lets Anonymous Authentication win for any request that doesn't already carry a Negotiate token, which on the first request is everyone. The browser only presents credentials when IIS responds with. With Anonymous enabled, IIS never sends that, so the browser never negotiates.

Fix: Disable Anonymous Authentication entirely in the Authentication feature for this application. The first request will receive a; the browser will negotiate; subsequent requests in the same session will carry the token automatically.

Pitfall 2: The Kerberos double hop problem.

Symptom: Windows Authentication works fine, User.Identity.Name is correct, but when your application tries to call a downstream resource (SQL Server, a file share, another web service) using the authenticated user's identity, it gets an. NTLM delegation works but Kerberos fails, or vice versa.

What happened: Kerberos tickets are issued by the domain controller for a specific target service. When the browser authenticates to IIS, the DC issues a ticket for the IIS SPN. When IIS tries to forward that identity to SQL Server, it needs a new ticket for the SQL SPN, but the original ticket cannot be re used for this second hop (the "double hop"). This is by design: Kerberos delegation requires explicit configuration.

Fix options:
Unconstrained delegation (avoid in production): Marks the IIS service account as "trusted for delegation to any service." Dangerous, a compromised IIS server can impersonate any user to any service.
Constrained delegation (KCD): In Active Directory, configure the IIS service account to be trusted for delegation only to specific SPNs (e.g., ). This is the recommended approach. Set on the service account via ADUC  or PowerShell.
Resource based constrained delegation (RBCD): Configured on the target resource (SQL Server's service account), not the IIS account. More flexible for cross domain or where you don't control the IIS account's AD attributes.
Avoid impersonation entirely: Use a dedicated service account (the app pool identity or a managed service account) to connect to SQL Server, and pass only the username (not the token) for audit/display purposes. This is the simplest and most common resolution for intranet apps.

Pitfall 3: Rewrite rules creating redirect loops.

Symptom: Browser reports ERR TOO MANY REDIRECTS. The network tab shows 301 becomes 301 becomes 301 becomes.

What happened: A rewrite rule's redirect target URL also matches the rule's own condition. Classic example: an HTTPS enforcement rule that does not check whether the current request is already HTTPS. Every request, including the HTTPS redirect target, triggers another redirect.

Fix: Always include a condition that excludes already compliant requests. For the HTTPS rule. For the www strip rule: check against the exact www. form, not a broader pattern. Use to see exactly what the first response is, then trace from there.

Pitfall 4: Redirect vs. Rewrite confusion breaking the application.

Symptom: A path the app expects to handle receives a redirect instead. The app sees a double request, or the POST body is lost because a 301 redirect downgrades POST to GET.

What happened: You used Redirect where you needed Rewrite, or you used (permanent, cacheable, POST to GET) where you needed (permanent, POST preserving).

Decision rule:
Use Rewrite when you want the substitution to be invisible. The application receives the rewritten URL; the client's address bar is unchanged. No round trip.
Use Redirect 301 when you want the client (and search engines) to permanently update their bookmarks and caches.
Use Redirect 302 for temporary redirects (e.g., maintenance page), not cached, not permanent.
Use Redirect 308 for permanent redirects that must preserve the HTTP method (e.g., a permanent redirect on a POST endpoint).

The decision tree behind Pitfall 4, pick the action by what the client and cache need to see, not by habit.

Pitfall 5: vs capture group confusion.

Symptom: The rewrite action substitutes the wrong value, the path segment appears where the query string value should be, or vice versa.

What happened: captures from the URL match pattern. captures from the most recently matched condition. If your rule has both a URL match and a condition with capture groups, you need to be deliberate about which or you reference in the action.

Fix: In rules that capture from a condition (e.g., extracting the id from a query string), use. In rules that capture from the URL match (e.g., extracting a path segment), use. Add both to a test URL in the IIS Manager Test Pattern dialog before deploying.

Pitfall 6: Anonymous user identity vs. pool identity for file access.

Symptom: Static files return even though Anonymous Authentication is enabled and there are no authorization rules blocking them.

What happened: IIS serves static files by impersonating the anonymous user (IUSR by default) and checking NTFS permissions. If IUSR does not have read access to the content directory, the request fails, even though the app pool identity (e.g., ) does.

Fix option A: Grant IUSR read permission on the content directory.

Fix option B: Change Anonymous Authentication to "Connect as Application Pool Identity" so IIS uses the pool account for file checks instead. This simplifies permission management, you only need to grant the pool account access, but it means anonymous file requests run with a more privileged identity, which is a security tradeoff to make deliberately.

Pitfall 7: Outbound rewrite buffering breaking streaming responses.

Symptom: An SSE (Server Sent Events) or chunked streaming endpoint stops streaming and delivers the entire response at once, defeating its purpose.

What happened: Outbound rewrite rules force IIS to buffer the entire response before scanning it for matches. Streaming and buffering are fundamentally incompatible.

Fix: Use preCondition attributes on outbound rules to exclude streaming responses. The built in IsHTML precondition limits outbound rules to responses. For streaming endpoints specifically, add a custom precondition that excludes content type, or disable outbound rules entirely for that application.

Terms used.

Anonymous Authentication
The IIS authentication mode that accepts any request and assigns it the anonymous user identity (IUSR by default). The catch all when no other authentication module claims the request.

Windows Authentication (Negotiate)
An IIS authentication scheme that performs a multi round challenge response negotiation using Kerberos or NTLM. No password crosses the wire. Produces a WindowsIdentity attached to the request.

NTLM
NT LAN Manager, a challenge response authentication protocol that works without a domain controller at call time. Does not support credential delegation (no double hop). Fallback when Kerberos is unavailable.

Kerberos
A ticket based authentication protocol backed by a domain controller. Supports constrained credential delegation. Requires a correctly registered Service Principal Name (SPN) on the IIS service account.

SPN (Service Principal Name)
A unique name registered in Active Directory for a service instance. Kerberos uses it to locate the correct key for ticket encryption. Incorrectly or missing SPNs cause Kerberos to fail silently and fall back to NTLM.

Double hop
The scenario where an authenticated identity needs to be forwarded from IIS to a second backend service (e.g., SQL Server). Requires Kerberos constrained delegation; NTLM cannot do it.

Constrained Delegation (KCD)
An Active Directory configuration allowing one service account to impersonate users, but only to a specific, pre approved list of target service SPNs.

Anonymous User (IUSR)
The Windows account IIS impersonates when handling requests under Anonymous Authentication. Used for NTFS file system access checks on static content. Distinct from the application pool identity.

Application Pool Identity
The Windows security principal the worker process (w3wp.exe) runs as. Determines the process's access to system resources. Can be used for anonymous file access when configured explicitly.

URL Rewrite
A separately installed IIS module that intercepts requests (and optionally responses) and applies regex based transformations to URLs before further processing.

Inbound Rule
A URL Rewrite rule applied to the incoming request URL, before any handler processes it.

Outbound Rule
A URL Rewrite rule applied to the response headers or body, after the handler generates a response. Requires response buffering.

Redirect (URL Rewrite action)
Sends an HTTP 3xx response to the client, causing the client to make a new request to the target URL. The client's address bar updates. Can be permanent (301/308) or temporary (302/307).

Rewrite (URL Rewrite action)
Silently substitutes the URL that IIS continues processing. The client never sees the substitution; its address bar remains unchanged. No additional network round trip.

A back reference to the Nth capturing group in the URL match pattern of a URL Rewrite rule.

A back reference to the Nth capturing group in the most recently matched condition within a URL Rewrite rule.

stopProcessing
A URL Rewrite rule attribute. When true, no subsequent rules in the ruleset are evaluated after this rule fires, regardless of whether the action was a redirect or a rewrite.

Rewrite Map
A named key value lookup table defined in the URL Rewrite configuration. Referenced inside rules to perform table driven substitutions without writing one rule per entry.

IP and Domain Restrictions
An IIS role service that allows or denies requests based on the client's IP address or reverse resolved hostname, evaluated before authentication.

Authorization Rules
IIS configuration (also a Web.config section) that allows or denies authenticated identities by username, role, or HTTP verb, evaluated after authentication.

Going deeper.

IIS documentation (Microsoft Learn): The authoritative reference for the, and configuration schemas. Always check here for current defaults and any changes introduced in newer Windows Server releases.

URL Rewrite module documentation (IIS.net): Covers the full server variable reference, rewrite map syntax, outbound rule preconditions, and the ARR (Application Request Routing) integration that extends URL Rewrite into a full reverse proxy and load balancing layer.

Kerberos and Active Directory delegation: Microsoft's Kerberos documentation (in the Windows Server identity articles) explains SPN registration (setspn), delegation types, and how to diagnose Kerberos failures with klist and network captures. For production deployments with delegation, this reading is non negotiable.

Claims based identity and OWIN/ASP.NET Core middleware: Once you're comfortable with IIS level Windows auth, study how ASP.NET Core's authentication middleware transforms the WindowsIdentity into a ClaimsPrincipal with role claims, and how you can augment those claims from your own data store (e.g., adding application roles beyond what AD groups provide).

Next rung, L09: Logging, Diagnostics, and Failed Request Tracing: Now that you can shape and authenticate requests at the edge, you need to be able to diagnose what happened when something goes wrong. L09 covers IIS access logs, HTTP substatus codes (the signal hidden inside every ), Failed Request Tracing (FREB), and where ASP.NET Core writes its own startup diagnostics, so you can move from guessing to evidence based debugging.


Part 13. Logging Diagnostics And Failed Request Tracing.

Logging, Diagnostics, and Failed Request Tracing.
Read the evidence, not the tea leaves: IIS gives you a complete paper trail from kernel to handler, learn to read it before you guess.

Tier: Expert Lesson handle: Reproduce a failing request, then use status/substatus codes plus a targeted Failed Request Tracing rule to pinpoint exactly which pipeline stage or module caused it; for an ASP.NET Core app, capture and read ANCM startup diagnostics; produce a written root cause from the evidence.

Intuition.

Think of IIS as an airport with multiple security checkpoints. A passenger (HTTP request) enters at the front door (HTTP.sys), gets a boarding pass (the connection is accepted), then passes through a sequence of gates, customs, security, boarding, before reaching their gate (your application code). If the passenger never arrives, you need to know which checkpoint turned them away, and why.

Without logging, you are standing at the departure gate saying "someone didn't board, but I don't know who or why." With IIS access logs you can say "a request arrived." With substatus codes you can say "it was rejected at gate 3." With Failed Request Tracing you can say "gate 3 is the URL Authorization module, and it rejected it because the user was not in the Managers role, at 14:03:22.417, after 12 ms of processing."

The entire diagnostic system is layered:
HTTP.sys captures the very first record of a connection, before IIS even sees it.
IIS W3C logs record what IIS decided about the request, status, substatus, time taken, bytes sent.
Event Log / ETW captures structured warnings and errors from IIS service components.
Failed Request Tracing (FReT) captures a full, timestamped trace of every module event for a specific failing request.
ANCM stdout / debug logs capture what the ASP.NET Core Module saw when your application process started (or failed to start).
Application logs (written by your code) capture what happened inside the process.

Each layer answers a different question. Experienced IIS operators develop an instinct for which layer to reach for first. This lesson teaches that instinct.

What's Actually Happening.

W3C Access Logs.

IIS writes one log line per completed request in the W3C Extended Log File Format. By default these files live at. Each site gets its own numbered subdirectory; the site ID appears in IIS Manager under the site's Advanced Settings.

Each log line is a space delimited record. The fields present depend on what you have enabled in the Logging feature page. The defaults cover the most common fields, date, time, client IP, method, URI stem, query string, status, substatus, win32 status, time taken, but for serious forensics you should also enable, which client software made the request, useful for tracing redirects, the Host header the client sent; critical on multi site servers, the authenticated Windows identity (empty for anonymous)
and, response and request body sizes for detecting truncated transfers
(as a custom field), the real client IP when a load balancer is in front

A W3C log header looks like this:

Every field after appears in the same positional order in every data line. Parse them left to right. is the HTTP status code; refines it; is the Windows error code that caused the response (0 means no OS error).

Log rotation is controlled by the "Log File Rollover" setting, by default IIS rolls to a new file daily (at midnight UTC). For high traffic servers, roll by size instead, or use both. Old log files are never automatically deleted by IIS; you need a scheduled task, a log management agent, or a retention policy enforced by your operations tooling.

Log buffering is on by default: IIS holds log entries in memory and flushes periodically. In a crash scenario you can lose the last few entries. You can disable buffering (at a performance cost) or flush manually with.

HTTP.sys Logging.

HTTP.sys operates below IIS. It is the kernel mode listener that accepts TCP connections and parses the HTTP protocol framing. HTTP.sys has its own logging facility (enabled separately via and ), but in practice the important signal from HTTP.sys surfaces as:
Event Log entries in the System event log under source HTTP, particularly useful for TLS handshake failures, connection resets, and malformed requests that IIS never processes.
Win32 status codes in the IIS log. A non zero value here means the OS saw an error delivering the response, for example, means the client disconnected before the response was fully sent (a common cosmetic error from aggressive connection pooling or load balancer health checks).

Do not confuse "HTTP.sys logging" with "IIS logging." They are separate subsystems. For most production forensics, IIS W3C logs plus the Event Log cover what you need. Raw HTTP.sys logging is mainly useful when debugging very low level connectivity issues.

Status and Substatus Codes.

The HTTP status code tells you the broad outcome. The IIS substatus code tells you which specific condition within that status applied. The substatus is IIS's addition, it does not appear on the wire to the client.

401.x, Authentication failures

403.x, Forbidden

500.x, Server errors

The 500.19 trap deserves special mention. It always means something is wrong with web.config. Common causes: a is locked at the server level and your app is trying to override it (fix: unlock the section in applicationHost.config or remove the override); a module referenced by name doesn't exist on this server; invalid XML. The detailed error page shown to local browsers will identify the offending element.

The 500.30, 500.38 family are all ANCM codes. If you see any of these, your ASP.NET Core app failed to start. The substatus tells you at which stage ANCM gave up. Turn to ANCM diagnostics immediately (covered below).

Failed Request Tracing (FReT).

FReT is IIS's most powerful built in diagnostic tool and is criminally underused. When enabled for a site and triggered by a matching rule, IIS writes an XML file for every matching request. That XML contains a timestamped event for every point in the IIS pipeline that the request touched: every module's begin/end events, the handler execution, authentication, authorization, response sending. Each event includes the elapsed time since request start.

FReT output is an XML file with an associated XSLT stylesheet. Opening the XML in Internet Explorer (or any XSLT capable viewer) renders a human readable timeline. Alternatively you can read the raw XML; the structure is straightforward. A single event in the looks like this:

That single is the smoking gun the workflow below asks you to find: it names the exact module (UrlAuthorizationModule), the exact status/substatus, and the millisecond it happened.

The trace file location is configured per site: by default. Each request that triggers the rule gets its own file, named.

FReT rules define what to capture. A rule has three parts:
URL pattern, which URLs to trace (e.g., for all, for a specific path)
Status code conditions, which response codes trigger saving the trace (e.g., )
Providers, which pipeline components to include in the trace (WWW Server, ASP.NET, ISAPI Extension, etc.)

Critically: FReT captures the trace for every matching request but only writes the file to disk if the status code condition is met. This means you can safely enable FReT with status code conditions on production servers with moderate traffic, the per request overhead is low, and you only pay the disk I/O cost for requests that actually fail.

For troubleshooting a specific issue, be precise:
To catch all server errors: status
To catch auth failures: status
To catch everything (use briefly): status

ETW and the Windows Event Log.

IIS emits structured events to the Windows Event Log under:
Application log, IIS service events, application pool recycling, crash/death notifications
System log, HTTP.sys events, TLS errors, network level issues
Microsoft IIS Configuration/Operational log, configuration read/write events (useful when debugging why a config change didn't take effect)

The most important Application log events for day to day operations:
5117, Worker process startup succeeded
5002, Worker process failure, application pool disabled (too many rapid crashes)
5021, Rapid fail protection triggered (the pool is disabled)

For ASP.NET Core specifically, ANCM writes to the Application log with source IIS AspNetCore Module. These events appear before the app even returns a status code. Check here first when a site returns a 500.3x.

ETW (Event Tracing for Windows) provides a more detailed real time feed. Tools like logman, PerfView, or wevtutil can subscribe to IIS ETW providers. This level of tracing is mainly needed for performance profiling or diagnosing intermittent failures that are hard to reproduce. For most diagnostics, the Event Log is sufficient.

ANCM Diagnostics for ASP.NET Core.

When an ASP.NET Core application fails to start, IIS returns a 500.3x page and ANCM writes to the Windows Application Event Log. But you can also enable two additional diagnostic modes that provide far richer information:

1. ANCM stdout log

Set and stdoutLogFile in your web.config:

When enabled, ANCM redirects the process's stdout to a log file. The filename gets a timestamp and process ID appended automatically (e.g., stdout 20240315 140322 1234.log). You will see the full startup output of your application, including any unhandled exceptions thrown before the server is listening.

Critical: the directory must exist before the app starts, and the application pool identity must have write permission to it. ANCM will not create the directory. If the directory is missing, the startup log silently fails and you get no output.

2. ANCM Enhanced Diagnostic Logs

Newer versions of ANCM support a debugLevel attribute that causes ANCM itself to write a detailed log about what it is doing during startup, finding the process path, launching the process, waiting for the port handshake, and so on. The attribute values range from TRACE (most verbose) down to ERROR. The log file path is specified in debugFile:

This log tells you what ANCM did, separate from what your application did. It is the right tool when you see a 500.37 (startup timeout) and you are not sure if the process even launched.

Disable both logs in production once you have the information you need. stdout capture has I/O overhead and fills disk if the app crashes in a loop. ANCM debug logs are verbose and not intended for continuous operation.

Correlating IIS Logs with Application Logs.

IIS logs and application logs are separate streams. To correlate them you need a shared identifier. IIS provides two mechanisms:

1. The header (custom logging), Your application can emit a correlation ID in a response header (e.g., ), and you configure IIS to log that custom response header. In the Logging feature page, use "Select Fields" and add a custom field pointing to the response header. Now every IIS log line carries the same ID your application logged internally.

2. and timestamp matching, In a pinch, you can correlate by timestamp. IIS logs are UTC by default; make sure your application logs are also UTC, or account for the offset. The field tells you the total request duration, so if your app logged an error at timestamp T, the IIS log entry will have a timestamp between T minus duration and T.

For ASP.NET Core specifically, the framework generates an ActivityId / trace ID that flows through the request. If you configure structured logging (Serilog, NLog, etc.) to include the trace ID, and configure IIS to capture as a custom field, you get a clean one to one join.

The Workflow (Copy This).

This procedure assumes you have a failing request you can reproduce on demand.

Step 1: Read the IIS log first
Open IIS Manager, click the site, note its ID from the right panel (or from the site's path in the Connections tree).
Navigate to.
Open the most recent log file. The files are sorted by date in the filename.
Find the failing request line. Look at and. Write them down.
Look at. A large value (several seconds) suggests the app is running but slow or hanging. A small value (under 100 ms) suggests IIS rejected the request before it reached the app.
Look at. A non zero value means the OS threw an error, look up the Windows error code (e.g., = ERROR NETNAME DELETED = client disconnected).

Step 2: Check the Event Log
Open Event Viewer. Navigate to Windows Logs Application.
Filter by source, ASP.NET, or.
Find events timestamped near your failing request. App pool crashes, recycling events, and ANCM startup failures all surface here.
Note any Event IDs and their descriptions.

Step 3: Enable Failed Request Tracing
In IIS Manager, click the site.
Open Failed Request Tracing Rules (under IIS section).
In the right panel, click Edit Site Tracing and check "Enable" to turn on tracing for this site. Set a maximum number of trace files (e.g., 50) to prevent disk exhaustion.
Click Add to add a rule:
URL: (or narrow it to the specific path, e.g., )
Status codes: enter the codes you saw in Step 1 (e.g., or )
Providers: select all (WWW Server, ASPNET, ISAPI Extension, CGI)
For WWW Server, expand and check all verbosity areas: Authentication, Security, Filter, StaticFile, CGI, Compression, Cache, RequestNotifications, Module, FastCGI, WebSocket, Rewrite, RequestRouting
Click OK and Finish.

Step 4: Reproduce the failing request

Make exactly the same request that fails. Use curl, Postman, or your browser, whatever matches the original failure scenario. If you are testing auth, make sure to use the same credentials or absence of credentials.

Step 5: Open the FReT output
Navigate to.
Find the most recently created file.
Open it in a browser (Internet Explorer or Edge in IE mode renders the XSLT stylesheet automatically, giving you a formatted timeline). Alternatively, open the raw XML and look for the section.
Read top to bottom:
The REQUEST section at the top shows the full URL, method, and headers IIS received.
The RESPONSE section shows what IIS sent back.
The EVENT list shows every pipeline event in order, with millisecond offsets from request start.
Look for MODULE SET RESPONSE ERROR STATUS events, these are the smoking gun. They show which module set the error status code, and why.
Look for AUTH START/AUTH END, AUTHORIZE REQUEST, EXECUTE REQUEST HANDLER events to understand which stage the request reached before being rejected.

Step 6: For ASP.NET Core, check ANCM diagnostics

If the substatus is in the 500.3x range:
Temporarily edit web.config to enable stdout logging:
Create the logs directory manually:
Grant the app pool identity write access:
Reproduce the failure.
Read the stdout log file (newest timestamp in the filename).
Disable stdout logging immediately after: set and save.

Step 7: Write your root cause statement

Before touching anything, write one paragraph:
"At time, a METHOD request to URL returned status. substatus ( description ). The FReT trace shows the request reached the ModuleName module at elapsed ms, which set the error status because specific reason from the event detail. The application/event log confirms corroborating evidence. The root cause is X. The fix is Y."

This practice forces you to be precise before you start changing things, and gives you a record of what you found.

Produce the Artifact.

Below is a diagnostic worksheet. Fill it in for any IIS failure before making changes.

Worked Example: Debugging a 500.19.

Scenario: You deploy a new ASP.NET Core app that uses URL Rewrite rules in web.config. The site returns 500.19 immediately.

Step 1, IIS log. The tiny time taken confirms IIS rejected the request before it reached the app.

Step 2, Event Log: No ANCM events. This is not an app startup failure.

Step 3/4/5, FReT not needed yet: 500.19 always means web.config itself couldn't be parsed or a section is locked. Open IIS Manager, click the site, and open the Configuration Editor. Or, on the server, browse to the failing URL directly, IIS shows a detailed 500.19 error page locally that identifies the offending section and the config file path.

Root cause: The section requires the URL Rewrite module to be installed. The server does not have it. The section is declared in web.config but IIS doesn't recognize it, so it treats it as an unknown locked section.

Fix: Install URL Rewrite Module from the IIS team's download page. Recycle the app pool. The 500.19 resolves.

Worked Example: Debugging a 500.30 (ANCM In Process Start Failure).

Scenario: A newly deployed ASP.NET Core app returns 500.30.

Step 1, IIS log. Five seconds, ANCM waited for the app to start and gave up.

Step 2, Event Log: Application log contains an IIS AspNetCore Module event: "Application '/LM/W3SVC/2/ROOT' with physical root 'C: inetpub apps myapp ' failed to load clr and managed application. CLR worker thread exited without completing."

Step 3, Enable stdout log: Edit web.config, create directory, grant permissions.

Step 4, Reproduce: GET /

Step 5, Read stdout log: The file contains:

Root cause: The publish output is missing a dependency. Likely a project reference was not included in the publish profile, or a native library was not copied because RuntimeIdentifier was not set in the publish command.

Fix: Republish with (or appropriate RID), verify the output directory contains SomeLibrary.dll.

Pitfalls.

Pitfall 1: Reading local error pages instead of logs

IIS shows a detailed error page when you browse from the server itself, but a generic "500 Internal Server Error" to remote clients (by default). New operators get confused because the experience differs by location. Disable only temporarily in development, never in production. Use FReT instead; it captures detail without exposing it to clients.

Fix: Use FReT for remote reproducible failures. Use web.config detailed errors only in local dev environments.

Pitfall 2: forgetting that FReT writes files indefinitely

If you set FReT to capture all requests ( status codes) on a busy server and forget to remove the rule, you will fill the disk. IIS has a maximum file count setting, but the default is high enough that a busy server can exhaust the limit, and disk space, overnight.

Fix: Always set a conservative max file count (50, 100) when enabling FReT. Remove rules immediately after capturing the trace you need. Consider setting a reminder or using a monitoring alert on disk space on the log volume.

Pitfall 3: stdout log directory doesn't exist

You enable ANCM stdout logging, reproduce the failure, and find no stdout log file. The directory you specified in stdoutLogFile doesn't exist.

Fix: Create the directory manually before enabling stdout logging. ANCM will not create it. Also confirm the app pool identity has write access, use icacls to check.

Pitfall 4: misreading time taken as application time

in the IIS log is the total time from when IIS received the first byte of the request to when it finished sending the last byte of the response. It is not the same as your application's execution time. It includes time in queue (if worker threads are saturated), module processing time, and response sending time.

Fix: If you need to distinguish IIS overhead from application overhead, use FReT's per event timestamps. Compare the elapsed time at EXECUTE REQUEST HANDLER begin vs. end, that interval is your application's processing time.

Pitfall 5: searching the wrong log file

IIS creates one log directory per site. If you have multiple sites and look at the wrong directory, you will not find your request. On servers with many sites this is a common source of confusion.

Fix: Always confirm the site ID in IIS Manager before looking for log files. The site ID is shown in the Advanced Settings dialog or in the Connections tree under the site name.

Pitfall 6: UTC vs. local time mismatch

IIS logs in UTC by default. Your event viewer shows local time. Your application logs may show local time. If you try to correlate across sources without accounting for the timezone offset, you will look at the wrong window.

Fix: Either configure all sources to log UTC, or keep a sticky note of your server's UTC offset on the investigation machine. The IIS Logging feature page has a "Use local time for file naming and rollover" option, keep this off (UTC) and just do the offset math.

Pitfall 7: Leaving ANCM debug logging enabled

The setting writes a verbose log for every request detail ANCM processes. It is extremely useful for startup failures but generates significant I/O and log volume if left on.

Fix: Remove or comment out the block in web.config as soon as you have captured the data you need. Treat it the same way you treat a debugger breakpoint, temporary by definition.

Pitfall 8: Assuming the substatus is complete

A means the authenticated user lacks NTFS permission on the physical file. But which user? Anonymous requests run as IUSR; Windows authenticated requests run as the domain user; the worker process identity doesn't matter for file ACL checks (the impersonation token is used). Getting the user identity wrong leads to granting permissions to the wrong account.

Fix: Check in the IIS log. If it shows a dash, the request was anonymous, the NTFS permission needs to allow IUSR (or Everyone). If it shows a domain account, that account needs the NTFS permission.

Terms Used.

W3C Extended Log Format, The standard text based log format used by IIS, where each line represents one request and fields are space separated and declared in a header.

sc status, The server to client HTTP status code (e.g., 200, 404, 500). The "sc " prefix means "server to client."

sc substatus, IIS's refinement of the HTTP status code. Not transmitted to the client; only appears in IIS logs and error pages. Pinpoints the specific condition within a status family.

sc win32 status, The Windows OS error code associated with the response. Zero means no OS error. Non zero values (like 64 for client disconnect) indicate OS level problems.

time taken, Total elapsed milliseconds from first request byte received to last response byte sent.

HTTP.sys, The kernel mode HTTP listener that sits below IIS. Accepts TCP connections, parses HTTP framing, and hands off parsed requests to IIS worker processes.

Failed Request Tracing (FReT), IIS's built in per request diagnostic trace system. Captures a timestamped event log for every pipeline stage a request passes through, written as XML.

ANCM (ASP.NET Core Module), The native IIS module that hosts ASP.NET Core applications. Manages process lifecycle for both in process and out of process hosting models.

500.3x, The family of ANCM specific substatus codes, each indicating a different stage at which the ASP.NET Core hosting model failed to start.

stdout log, The file to which ANCM redirects the application process's standard output stream when in web.config. Contains application startup output including unhandled startup exceptions.

ETW (Event Tracing for Windows), A high performance OS level event tracing system. IIS publishes events to ETW providers; these can be captured in real time using tools like PerfView or logman.

Log rollover, The policy that controls when IIS closes the current log file and opens a new one. Can be time based (daily, weekly) or size based.

FReT rule, A configuration object on a site that specifies which URLs, which response status codes, and which pipeline providers to include in a Failed Request Trace.

MODULE SET RESPONSE ERROR STATUS, The FReT event name that indicates a module set an error response code. Finding this event in a trace tells you exactly which module and why.

Application pool identity, The Windows user account under which the worker process runs. Relevant to NTFS permissions (401.3), network access, and resource access.

XSLT stylesheet, The XML transformation file bundled with FReT output that renders the raw XML into a human readable HTML timeline when opened in a browser.

Going Deeper.

Continue with the IIS pipeline internals: Read the official IIS documentation on Request Processing in IIS, specifically the module event lifecycle (RQ BEGIN REQUEST through RQ END REQUEST). Understanding the exact sequence of native and managed events helps you predict where in the FReT output to look for any given class of failure.

Structured logging at scale: FReT and W3C logs are file based. On a server farm, centralizing logs into a system like Elasticsearch + Kibana, Azure Monitor, or Splunk lets you correlate failures across nodes, set alerts on substatus code patterns, and run queries across millions of requests. The field names map directly, and your custom correlation ID field become your primary query dimensions.

Performance counters and Health Monitoring: IIS exposes performance counters (, W3SVC W3WP) that you can monitor with PerfMon or export to your metrics system. These provide the throughput and queue depth signals that complement the per request evidence from logs and FReT.

Next, L10, Performance, Hardening, and Production Architecture: You now know how to diagnose failures from evidence. The final lesson applies that knowledge to prevention, building a hardened, reproducible, high throughput IIS configuration that you can deploy to a farm and defend to an auditor. The two skills are complementary: you cannot harden what you cannot observe, and observability without a secure baseline gives you nothing clean to measure against.


Part 14. Performance Hardening And Production Architecture.

Performance, Hardening, and Production Architecture.
Own the whole stack: Take a working IIS deployment and turn it into a defensible, reproducible production baseline, cached, compressed, rate limited, stripped of attack surface, and deployable to a second node without touching a GUI.

Tier: Master Lesson handle: Take a working app and produce a documented production baseline: enable appropriate caching/compression, set request filtering and rate limits, strip unused modules and identifying headers, enforce least privilege pool identity, and capture the entire configuration as text that can be redeployed identically to a second node in a farm; defend each choice as performance, availability, or security.

Intuition.

Imagine a restaurant that seats a hundred diners. If the kitchen prepares one plate at a time, burns the lights on unused stations all night, broadcasts its menu prices over a loudspeaker, and keeps no written recipes, the chef is the only person who can reproduce any dish, and one fire inspector can shut the whole thing down. You would never run a restaurant that way. Yet most IIS deployments shipped straight from Visual Studio's "Publish" wizard look exactly like that.

Production IIS architecture is the written recipe book. It means:
Caching and compression, serve food that is already plated where possible; compress everything that fits in a smaller box before it leaves the kitchen.
Pool sizing and web gardens, add cooks proportional to the work, not randomly; know when more cooks cause collisions rather than speed.
Request filtering and rate limits, a door policy: check tickets before anyone reaches the kitchen at all.
Attack surface reduction, turn off the stations that are not in use, remove the sign that says what oven brand you use, run every cook under the minimum clearance needed for their job.
Shared configuration and farms, the written recipe book that lets a second kitchen open tomorrow morning and serve the same menu.

Each choice is not a checkbox exercise. Every knob you touch should be motivated by one of three words: performance, availability, or security. If you cannot say which one, you should not touch the knob.

What's Actually Happening.

HTTP.sys and the Kernel Mode Cache.

Before a request even reaches a worker process, it passes through HTTP.sys, the kernel mode driver that owns every TCP socket bound to HTTP on Windows. HTTP.sys maintains its own response cache. When a cacheable response is stored there, subsequent identical requests are answered entirely in kernel mode: no context switch to user space, no IIS pipeline, no application code. The throughput improvement for heavily repeated static content is substantial.

The output cache that lives in the IIS pipeline (user mode) sits above HTTP.sys. It caches the result of executing a handler, useful for dynamic content that is stable for a short window, such as a page generated from a database that refreshes every thirty seconds.

Understanding which layer caches means understanding which layer you configure. Static file caching for large binaries should target HTTP.sys (kernel cache). Short lived API responses should target the output cache. Dynamic content that must never be stale should bypass both.

Compression: Static vs. Dynamic.

IIS runs two distinct compression schemes:
Static compression runs once per file and stores the compressed copy. Subsequent requests for the same file serve the cached compressed copy directly from the file system. CPU cost is paid once; bandwidth savings are permanent.
Dynamic compression runs on every response for dynamic content. It trades CPU per request for bandwidth. The trade off is favorable on a CPU underloaded server sending large payloads to bandwidth constrained clients; it is unfavorable on a CPU saturated server under high concurrency.

Both use the gzip and deflate modules (gzip.dll, deflate.dll) and can also support Brotli (br) if the relevant extension is installed and the client advertises it. The compression level is a dial from 0 (no compression) to 9 (maximum), higher means more CPU for marginally better compression. A moderate level (around 4, 6) is almost always the right production default; verify against your workload.

Application Pool Sizing and Web Gardens.

A single process application pool has one worker process (W3WP.exe). IIS can also run a web garden: multiple worker processes for the same pool, each handling a portion of requests. This sounds like free concurrency, but the economics are more complicated:
In process ASP.NET Core (the common modern case) is incompatible with web gardens because the.NET host lives inside the single W3WP process; you cannot split it across multiple W3WPs while maintaining coherent state.
Out of process ASP.NET Core uses W3WP only as a reverse proxy to the Kestrel process. A web garden here means multiple proxies to the same Kestrel, which adds overhead without benefit.
Classic ASP / ASP.NET Framework web gardens can distribute CPU bound request processing across cores, but shared in memory state (sessions, caches) breaks unless externalized.

The correct lever for modern.NET is almost always: one pool, one worker process, adequate CPU cores, and Kestrel managing its own thread pool. Reserve web gardens for legacy apps with a specific, measured need.

Recycling (covered in L3) is the scheduled restart of the worker process. In production, predictable recycling times matter: a 2 AM recycle on a server with West Coast users can hit peak load. Overlap recycle (the default "overlapped recycle" behavior, where a new worker starts before the old one stops) reduces perceived downtime. If your app has a warm up cost, loading caches, JIT compilation, configure Application Initialization so IIS pre warms the new worker before routing traffic to it.

Request Filtering and Dynamic IP Restriction.

Request Filtering  is enforced before the request reaches any handler. It is the cheapest possible check, no application code runs. It can block:
Requests with verbs your app does not use (block TRACE, OPTIONS globally if you do not need them)
URLs exceeding a maximum length (defense against buffer overflow scanning)
Double encoded sequences (common in path traversal attacks)
Specific file extensions (block, )
Requests with payloads above a maximum content length (defense against large body DoS)
HTTP/1.0 requests if your app does not support them

Dynamic IP Restriction (dynamicIpSecurity) watches request rates per source IP and temporarily blocks addresses that exceed thresholds. It is not a replacement for a proper WAF, but it is built into IIS, costs nothing extra, and stops the most obvious enumeration and brute force patterns at the server edge before a WAF is available.

Attack Surface Reduction.

IIS ships with many modules enabled by default. Each module that is loaded represents:
Code running in the request pipeline, a potential vulnerability surface.
A visible fingerprint, response headers that reveal what server you are.

The minimal set for a modern ASP.NET Core app behind ARR is far smaller than the default installation. Modules you almost certainly do not need on an app node: WebDAV, CGI, ISAPI Extensions (unless specifically required), SSI (Server Side Includes), and several authentication modules your app does not use.

Server header suppression, IIS emits a header by default. This tells an attacker exactly what to look for in the CVE database. Removing it does not make the server invisible, but it removes the free billboard.

X Powered By, set by ASP.NET itself and typically removed in the customHeaders section.

X AspNet Version, same removal treatment.

These removals are security through obscurity applied at a layer where it is nearly free and worth doing as part of a baseline.

Least Privilege Pool Identity.

Each application pool runs as a Windows identity. The options, in decreasing privilege:
LocalSystem, essentially Administrator; never use this.
NetworkService, shared identity across pools; credentials bleed between sites if one is compromised.
LocalService, similar problems.
ApplicationPoolIdentity (the default since IIS 7.5), a virtual account synthesized per pool, named. It has no rights beyond what is explicitly granted. This is the right default.
Custom managed service account or local account, if the app needs a specific network identity for Kerberos delegation or database Windows auth, use a dedicated managed service account (gMSA) with only the permissions the app needs.

The principle: the pool identity should have read access to the site's content folder, write access only to folders the app explicitly writes to (logs, uploads), and no other rights. If the app is compromised, blast radius is bounded by what that identity can reach.

Shared Configuration and Web Farms.

A web farm is multiple IIS servers behind a load balancer serving the same application. To keep them identical:

Shared Configuration exports the IIS config (applicationHost.config, schema files) to a UNC share. Every node in the farm points its IIS installation at that share. A change on one node propagates to all. The encryption keys for secure sections (passwords in connection strings, etc.) must also be exported and installed on each node.

Application Request Routing (ARR) is the IIS module that turns an IIS server into a reverse proxy and load balancer. A dedicated ARR node (or NLB pair) receives incoming traffic and distributes it across the app nodes. ARR provides:
Health probing (remove a node from rotation when it stops responding)
Session affinity (pin a client to a node if the app needs it, but prefer stateless apps)
Server farm management via a GUI or PowerShell

For a simple two node farm, ARR on a separate IIS instance fronting two app nodes is a common and inexpensive starting point. For larger deployments, a dedicated hardware or software load balancer (Windows NLB, Azure Load Balancer, nginx, HAProxy) is more appropriate.

Content replication, shared config handles IIS configuration, but application binaries and static assets must also be identical on all nodes. Options: a UNC share for the site root (simple but creates a dependency), DFSR (Distributed File System Replication) for active active replication, or a CI/CD pipeline that deploys to each node.

Configuration as Text.

Everything described above lives in XML files, the machine level IIS config
web.config in each site or app root, application level overrides and app specific settings

The distributed configuration model (L5) means that a well structured deployment can capture all site specific settings in web.config, committing that file to source control alongside the application code. Machine level settings (pool definitions, site bindings, module registration) are captured by exporting applicationHost.config, or better, scripted with PowerShell using the WebAdministration or IISAdministration modules so the configuration is expressed as imperative steps that are repeatable and reviewable.

A production deployment script should be able to take a bare Windows Server with IIS installed and reproduce the entire server configuration, pools, bindings, modules, security settings, compression, caching, without a human touching the GUI.

The Workflow (Copy This).

The following procedure assumes you have a working IIS site hosting an ASP.NET Core application. Work through each phase in order; each phase can be verified independently before moving to the next.

Phase 1, Audit your starting point
Open IIS Manager. In the Connections pane, select your server node.
Open Modules. Note every module listed. Cross reference against the modules your application actually uses (see the "attack surface" table in the next section).
Open Server Certificates and verify you have a valid, non expired TLS certificate.
Open your site's Bindings and confirm only HTTPS (443) is listed, or that HTTP (80) redirects to HTTPS.
At a PowerShell prompt, run to capture the full module list as text. Save this output, it is your before state.

Phase 2, Enable compression
In IIS Manager, select the server node and open Compression.
Check Enable static content compression. Set the compression level to a moderate value (verify current guidance for your IIS version). Set a minimum file size threshold, do not compress small files (the overhead exceeds the savings).
Check Enable dynamic content compression only if your app sends large, compressible dynamic responses (HTML, JSON) and your server is not CPU saturated. Leave unchecked if in doubt; measure before enabling.
Confirm gzip and deflate modules are listed in the Modules pane. If you want Brotli, install and register the relevant extension.

Phase 3, Configure output caching
Select your site in IIS Manager and open Output Caching.
Add rules for static assets (, etc.) with a kernel mode cache entry and an appropriate duration.
For dynamic responses that are stable for a short period, add rules with the output cache (user mode) and a short duration plus the appropriate cache vary headers.
For anything that must not be cached (authenticated responses, anti forgery tokens), ensure your application sets and that no IIS cache rule overrides it.

Phase 4, Set request limits and filtering
Select your site, open Request Filtering.
On the HTTP Verbs tab, add an Allow list if your app uses only specific verbs (GET, POST, PUT, DELETE). Deny TRACE unconditionally.
On the Request Limits tab, set maxAllowedContentLength to the largest legitimate payload your app accepts (e.g., the max upload size). Set maxUrl and maxQueryString to values slightly above your app's largest legitimate values.
On the File Name Extensions tab, add Deny entries for, (if not served directly), and any other extensions that should never be served.
Check Allow double escaping: No and Allow high bit characters only if your app requires them.
Open Dynamic IP Restrictions (if the feature is installed). Enable Deny based on the number of concurrent requests and Deny based on the number of requests over time. Set thresholds appropriate to your expected traffic, start conservatively and raise them if legitimate traffic triggers blocks. Enable Proxy mode only if ARR or another proxy sits in front.

Phase 5, Harden headers and modules
In your site's web.config, add the following to:
Remove the Server header at the site level using (IIS 10 and later; verify your version supports this attribute).
In IIS Manager at the server level, open Modules. Remove any module your application does not use. Candidates for removal on a pure ASP.NET Core node:
WebDAVModule
CgiModule
IsapiModule / IsapiFilterModule (unless you have a specific ISAPI dependency)
ServerSideIncludeModule
Authentication modules not in use (e.g., WindowsAuthenticationModule if you use anonymous only, or vice versa)
After removing modules, test your application thoroughly, some modules have subtle side effects when present or absent.

Phase 6, Enforce least privilege pool identity
In IIS Manager, open Application Pools, select your pool, and open Advanced Settings.
Confirm Identity is set to ApplicationPoolIdentity (the default). If your app requires network resources or a specific Windows identity for database auth, configure a dedicated gMSA here instead.
Open Windows Explorer, navigate to your site's content root (e.g., ).
Right click, Properties, Security tab. Grant the identity Read & Execute on the content root.
If the application writes logs to a subfolder (e.g., ), grant Modify on that folder only. Do not grant Modify on the entire site root.
If the application writes to a separate temp or upload directory, grant Modify there. Nowhere else.
Verify by checking icacls output, confirm the AppPool identity appears with only the rights you intended.

Phase 7, Capture configuration as text
At a PowerShell prompt (elevated):
Commit applicationHost.config to a private repository (it contains sensitive paths and potentially hashed credentials, never a public repo). The encryption key export should be stored in a secrets vault, not source control.
Ensure your web.config is already in source control alongside your application code.
Write a PowerShell deployment script that:
Creates the application pool with the correct settings
Creates the site with the correct bindings
Sets the pool identity
Applies the request filtering and compression settings
Sets the correct file system ACLs

A minimal skeleton of that script is the artifact produced in the next section.

Phase 8, Verify the baseline
Use and inspect the response headers. Confirm: no Server header, no, present.
Request a static asset (CSS/JS) and confirm the header and appropriate header appear.
Send a request with a disallowed verb (TRACE) and confirm a 405 response is returned before reaching the application.
Request a blocked extension  and confirm a 404 or 403 is returned.
Run a brief load test (e.g., with wrk or Azure Load Testing) and observe CPU and memory under your target request rate. Adjust dynamic compression and pool settings based on measurements.
Review the IIS logs (L9) for any unexpected 4xx or 5xx responses generated by your new filtering rules.

Produce the Artifact.

This is the deployment script skeleton. Fill in the capitalized placeholders for your environment. Keep this in source control; it is the authoritative description of your server's intended state.

And the companion web.config security headers section (merge into your application's web.config):

Pitfalls.

Pitfall 1, Enabling dynamic compression on a CPU bound server

Dynamic compression trades CPU for bandwidth. On a server already running at high CPU utilization, turning it on makes response times worse, not better. Always measure CPU before and after enabling dynamic compression under representative load. If CPU headroom is thin, disable it or restrict it to specific MIME types.

Fix: Use the element in httpCompression to limit dynamic compression to only the MIME types that benefit most (typically, ) and exclude types that are already compressed (, ).

Pitfall 2, Web garden with in process ASP.NET Core

Setting maxWorkerProcesses greater than 1 on a pool hosting an in process ASP.NET Core app silently breaks the app. IIS will start multiple W3WP processes, but only one will actually host the Kestrel server. Requests routed to the others will fail with 502 or 503.

Fix: Always keep for in process ANCM. If you need horizontal scale, add nodes to a farm, do not add processes to a single pool.

Pitfall 3, Request filtering blocking legitimate traffic after deployment

Adding maxAllowedContentLength or extension blocks without knowing your app's actual request patterns will block real users. A common example: setting maxAllowedContentLength to 1 MB and then discovering your app allows profile photo uploads up to 5 MB.

Fix: Before setting limits, examine your IIS logs (L9) for the actual range of and values. Set your limits to a comfortable margin above the observed maximum, not an arbitrary round number.

Pitfall 4, Removing modules that have silent dependencies

The Windows Authentication module is an obvious candidate to remove if your app uses anonymous auth. But if your app uses Integrated Windows Authentication for even one endpoint (an admin health check, a legacy page), removing the module causes a silent 401 on that endpoint.

Fix: Audit module dependencies by reading the app's web.config for and blocks, and by running a full integration test suite after removing each module. Remove one module at a time, test, then proceed.

Pitfall 5, Shared configuration with mismatched encryption keys

When you set up shared configuration and export it to a UNC share, the encryption key used for and secure config sections must be identical on every node. If a node re generates its key (e.g., after a re image), it can no longer decrypt the shared config and silently fails to apply any changes.

Fix: After adding each new node to a shared config farm, verify it is reading the config by making a benign change (e.g., toggling a log field) and confirming the change appears on the new node. Treat the encryption key export as critical infrastructure, store it in a secrets vault with the same rigor as a TLS private key.

Pitfall 6, Capturing applicationHost.config without redacting secrets

applicationHost.config in its raw form may contain hashed or encrypted credentials (pool identity passwords, virtual directory credentials). Committing it to a shared or public repository exposes those secrets.

Fix: Use IIS's Export Configuration wizard or aspnet regiis to produce a version of the config with secure sections encrypted under the exported key. Store that key in a vault. Alternatively, replace hardcoded credentials with references to environment variables or Windows Credential Manager and document the substitution in your deployment script.

Pitfall 7, Ignoring the removeServerHeader IIS version requirement

The removeServerHeader attribute on requestFiltering was introduced in IIS 10. On older IIS versions, setting it has no effect, and may silently fail without error. Administrators who deploy the same web.config to a mixed version fleet get inconsistent header suppression.

Fix: Check your IIS version first. On older versions, use an HttpModule or URLScan (legacy) to strip the server header, or use ARR at the edge to rewrite it. Verify the header suppression is working with against each node individually after deployment.

Pitfall 8, Applying the hardening baseline without regression testing

A hardening sweep that removes modules, tightens request limits, and locks down the file system in a single deployment is a recipe for a multi cause outage when something breaks. Every change you made is a potential cause, and you have removed your ability to isolate which one.

Fix: Apply changes in phases (as the workflow above does) and run a smoke test after each phase. Keep the phases small enough that any regression points clearly to its cause. Use IIS's Failed Request Tracing (L9) to diagnose any unexpected 4xx or 5xx responses before declaring a phase complete.

Terms Used.

HTTP.sys
The Windows kernel mode driver that owns HTTP and HTTPS endpoints on the machine. It processes incoming TCP connections before any user mode IIS code runs, and it maintains a kernel mode response cache for eligible responses.

Static compression
IIS compression that runs once per static file and caches the compressed result. CPU cost is paid at first request; all subsequent requests are served from the compressed cache.

Dynamic compression
IIS compression applied per response to dynamically generated content. CPU cost is paid on every request. Best suited to large, compressible responses on CPU underloaded servers.

Output cache
A user mode IIS cache that stores the result of executing a handler pipeline (including application code). Configured by extension, URL pattern, or vary headers. Distinct from the kernel mode HTTP.sys cache.

Web garden
An application pool configuration with more than one worker process. Each process handles a portion of requests independently. Incompatible with in process ASP.NET Core hosting.

Application Initialization
An IIS feature that sends warm up requests to a new worker process before it receives production traffic, eliminating cold start latency for users who happen to arrive after a recycle.

Request Filtering
An IIS module  that enforces rules on incoming requests, verb allowlists, extension blocklists, URL and payload length limits, before any handler executes.

Dynamic IP Restriction
An IIS module that monitors request rates per source IP address and temporarily blocks IPs that exceed configured thresholds. A lightweight, built in defense against enumeration and brute force attacks.

ApplicationPoolIdentity
A virtual Windows account synthesized per application pool, named. It has no inherent privileges beyond what is explicitly granted, making it the preferred least privilege pool identity.

gMSA (Group Managed Service Account)
A Windows managed service account that supports automatic password rotation and can be used as a pool identity for apps that need a specific network identity (e.g., for Kerberos delegation or database Windows authentication).

Shared Configuration
An IIS feature that exports applicationHost.config to a UNC path and configures all nodes in a farm to read from that path. Changes made on one node propagate to all nodes automatically.

Application Request Routing (ARR)
An IIS module that turns an IIS instance into a reverse proxy and load balancer. Used to distribute incoming requests across a web farm, with health probing and optional session affinity.

removeServerHeader
An attribute on the requestFiltering element (IIS 10+) that suppresses the response header, removing the free billboard that identifies the server software to potential attackers.

icacls
A Windows command line tool for inspecting and setting file system access control lists. The canonical way to verify that an AppPool identity has exactly the rights intended on the content and log directories.

Going Deeper.

You have now touched every layer of IIS from kernel mode cache to farm level configuration. The natural next frontier depends on what you are shipping:
Windows NLB and ARR in depth, Microsoft's documentation on ARR Server Farms covers health probes, server weighting, and disk based caching in the ARR proxy layer, which adds a third caching tier above what IIS does per node.
IIS and Azure, If your farm eventually needs to scale beyond what a fixed server count can provide, Azure App Service is IIS in a managed wrapper. Understanding what App Service exposes (and hides) from the concepts in this guide is the bridge from on premises IIS to cloud hosting.
Web Application Firewall, Dynamic IP Restriction is a first line. A real WAF (Azure WAF, AWS WAF, Cloudflare, or a hardware appliance) sits in front of ARR and handles OWASP rule sets, bot management, and geographic filtering at a depth that IIS cannot match alone.
Observability at scale, At multiple nodes, per file IIS logs become unwieldy. The next step is centralizing logs to a SIEM or log aggregator (Elastic, Splunk, Azure Monitor), parsing the W3C format, and building dashboards that surface the substatus codes and time taken distributions you learned to read in L9.
Infrastructure as Code, The PowerShell script in this lesson is a manual IIS baseline. The production evolution is Desired State Configuration (DSC) with the xWebAdministration or WebAdministrationDsc modules, which turn the same intents into idempotent, drift detecting resources that a configuration management system (Chef, Ansible, Azure Automation State Configuration) can enforce continuously.

You have reached the end of the IIS guide. The arc from L1's first hosted site to this production baseline is exactly the arc from "IIS as a magic Publish target" to "IIS as a deliberate, auditable, reproducible infrastructure decision." The reader who has worked all ten rungs can look at any IIS server, read its configuration as text, explain every active choice, and harden or farm it from first principles.


Part 15. Debug.

IIS: Debugging at Staff Level.
How IIS fails, the order you look in the first fifteen minutes, and how to corner the bugs that waste everyone else's afternoon.

Debugging IIS well is a layer discipline. A request crosses four boundaries, the kernel (HTTP.sys), the worker process (w3wp.exe), the module pipeline inside it, and the app code at the end, and every one of those boundaries fails in its own characteristic way. The engineers who flail are the ones who guess a layer and dig; the ones who are fast localize the layer first and only then dig. This playbook is about doing that reliably. It leans on the instruments in./tools.md and assumes the object model and pipeline vocabulary from./concepts.md.

How this layer fails.

IIS failures cluster into a handful of families. Naming the family is most of the diagnosis, because each family lives at a specific layer and each has a specific first tool.
Config resolution failures. The hierarchical config (applicationHost.config becomes per app web.config) resolved to something you didn't intend. A locked section overridden in a child web.config yields. A malformed web.config, one stray tag, takes the whole app down, not one page, because config is parsed before any request runs. Inheritance means a setting three levels up silently governs a child you're staring at.
Identity and permission failures. The worker runs as one identity (the pool identity), anonymous requests read files as another (IUSR / the anonymous user), and the app may impersonate the caller for downstream access. A file "IIS can't read" is nearly always IIS reading it as an identity you didn't account for. Kerberos/delegation failures are this family wearing a network costume.
Binding and routing failures. The request reached the wrong site, or no site. Overlapping bindings, a missing or wrong host header, a kernel URL reservation that doesn't match the user mode binding, or a TLS binding pointing at a vanished cert. Symptom: the wrong app answers, or nothing does, while the GUI insists all is well.
Lifecycle / recycling failures. The pool recycled, idle timed out, crash looped, or overlapped recycled at a bad moment. Symptoms: periodic latency spikes (cold starts after idle), vanished in memory state (a recycle you didn't attribute), or a pool that won't stay up. The rhythm is the tell, regular intervals mean policy, irregular means crashes.
Pipeline / module ordering failures. A module ran in the wrong order, a native/managed module mismatch, a handler mapping selected the wrong code for a path/verb, or a third party module swallowed or mangled the request. Symptom: correct looking config, wrong behavior, and no application log because the app code never got clean control.
TLS / Schannel failures. Handshake fails, cert not trusted, protocol/cipher mismatch. This family splits across three places, the cert store, the kernel SSL binding, and the Schannel registry, and the error messages are famously misleading.
Capacity / contention failures. Queues grow, threads starve, memory climbs. The app "is slow" but the box isn't hot. This is the family most often misread as a code bug when it's a concurrency or downstream dependency bug, and vice versa.

The triage sequence.

The first fifteen minutes are about localizing the layer, cheapest and most decisive checks first. Resist the urge to open the application code until the evidence sends you there.

First, did the request even reach a worker? This is the top of the funnel and it eliminates whole families instantly. Look for a live worker ( or the Worker Processes view) and check the access log for any line matching the request. A with no worker and a stopped/crash looping pool is a lifecycle problem, you're done narrowing, go to the event log for the stop reason. A request that produced no log line at all never completed through IIS: suspect the kernel (HTTP.sys queue, URL reservation) or a binding that routed it nowhere. Why first: it's one command and it cuts the search space in half, above the worker vs. below it.

Second, read the status and substatus together. The substatus is the highest information, lowest cost field you have. (directory listing), (logon type), (config), (ASP.NET Core startup) each name a different layer. Why second: it costs one glance at a log you already pulled and it routes the rest of your investigation, a sends you to config, a to identity, a to ANCM startup diagnostics. Getting the family right here saves you from digging in the wrong layer.

Third, check what changed. Config drift, a deploy, a cert that expired on a calendar boundary, a recycle schedule. Diff the current config against your text baseline (you staged one, see./tools.md); check cert expiry; check the deploy log. Why third: an enormous fraction of IIS incidents are "nothing changed" that turn out to be a change nobody logged, and finding the delta is faster than reasoning forward from symptoms. But it comes after substatus because you want to know which layer you're looking for a change in.

Only then, go deep in the identified layer. FRET for the pipeline, ProcMon for identity/file access, perfmon for capacity, the cert store plus netsh pair for TLS. By now you're pointing a scalpel at a known layer instead of exploring.

Localizing the fault.

The core skill is cutting the search space in half with each move. IIS gives you natural cut points because it is layered.

Cut by layer (the primary bisection). Every request passes kernel becomes worker becomes pipeline becomes app. Establish presence at each boundary: a log line proves it reached the worker; a FRET trace proves it entered the pipeline and shows how far it got; an application log proves it reached your code. The first boundary with no evidence is where the fault is at or before. This one axis resolves most incidents, you're not guessing which of four layers, you're binary searching them.

Cut by scope (whole app vs. one request). Does everything under the app fail, or one URL? Total failure points at config parse, pool/identity, or binding, things that gate the whole app before any request runs. A single URL failing points at a handler mapping, a specific file's permissions, or that route's code. This instantly tells you whether to look at app wide config or request specific plumbing.

Cut by isolation (move the variable). Create a minimal reproduction inside IIS's own model: a bare static file in the same app tests whether the site/pool/identity plumbing works independent of app code, if the static file serves and the app doesn't, the plumbing is fine and the app or its pipeline is the problem. A new pool with a known good identity tests whether the identity is the variable. Copying the binding to a fresh site tests whether the binding config is poisoned. Each isolates one layer by holding the others constant.

Cut by identity. When it smells like permissions, don't reason about ACLs, observe them. ProcMon filtered to the worker PID and Result is not SUCCESS shows you the exact path and the exact identity that got denied. That collapses "which of three identities and which of ten paths" into a single observed fact.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a way to corner it.

The phantom recycle (state vanishes for no reason). In memory caches, sessions, or singletons periodically evaporate and users get logged out or see cold caches, but there's no crash and no error. The cause is a recycle you didn't attribute: a scheduled recycle, a memory limit recycle, an idle timeout, or an overlapped recycle triggered by a web.config touch. How to corner it: stop reasoning about your code and correlate the state loss timestamps against the pool's recycle schedule, its memory limit events in the Application log, and its idle timeout setting. If the loss aligns with any of them, it's policy, not a bug, the fix is externalizing state or changing the recycle config. The tell that it's this class: the loss is periodic or coincides with quiet traffic (idle timeout) rather than with any user action.

The impersonation/double hop Kerberos failure (works locally, 401 to the backend). The app authenticates the user fine, then tries to reach a second service (SQL, a file share) as that user and gets denied, but only when the app and the backend are on different machines. This is the classic double hop: NTLM can't delegate, and Kerberos only delegates with constrained delegation configured in Active Directory, which IIS alone cannot grant. How to corner it: confirm the auth actually landed as Kerberos (not NTLM fallback) and that the failure appears only across the machine boundary, a single hop test succeeding while double hop fails is the fingerprint. Then it's an AD delegation and SPN problem, not an IIS config problem, and you escalate to whoever owns AD. Recognizing the shape stops you from endlessly re checking IIS settings that were never the cause.

The kernel/user mode binding disagreement (the GUI lies). Everything in IIS Manager looks correct, the binding is right there, and yet HTTPS won't serve or the wrong cert is presented. The kernel (HTTP.sys SSL bindings, URL reservations) has drifted out of sync with user mode config, often a cert was deleted or re imported with a new thumbprint while the kernel binding still references the old hash. How to corner it: and to see the kernel's truth, and compare it to the user mode binding. The disagreement is the bug. This is unfindable from inetmgr because inetmgr only shows you the user mode half.

The config inheritance surprise (a setting from three levels up). An app behaves in a way its own web.config doesn't explain, a header you didn't set, a module that's active, a limit you didn't impose. The value is inherited from applicationHost.config or a parent app, or blocked by a locked section you can't see from the child. How to corner it: use Configuration Editor in IIS Manager, which shows which file each effective value comes from, or diff the resolved output against the child's own web.config. The gap between "effective config" and "this app's config" is the inherited surprise. Reasoning about the child file alone will never reveal it.

The prod only heisenbug that dies at startup (ASP.NET Core, 500.30/500.31). The Core app runs perfectly under the debugger and dies the instant IIS hosts it, often before Kestrel is healthy, leaving no application log at all. The cause is usually environment: a missing runtime/hosting bundle version, a config value read at boot that only exists in dev, a file the pool identity can't read, or an in process/out of process mismatch. How to corner it: this is exactly what ANCM startup diagnostics exist for, the ANCM stdout log and enhanced diagnostics capture the boot failure the app couldn't log itself, and the Application event log carries the ANCM startup event. The move is to enable those (temporarily) and read the actual boot exception instead of theorizing. Nine times in ten it names a missing dependency or an unreadable file.

False trails.

Some IIS symptoms reliably point people at the wrong layer. Knowing them keeps you from confidently debugging the wrong thing.
"It's a 404, the route is broken." A with or substatus pointing at a missing file is a physical path / permissions story, not a routing story. Read the substatus before you touch route config, the file genuinely isn't where IIS looked, or the identity can't see it.
"The certificate is expired / wrong." A TLS handshake failure sends everyone to check cert dates. But an in date, correct cert whose private key the pool identity can't read, or a Schannel protocol mismatch, produces the same broken padlock. Check key ACLs and protocol negotiation before concluding the cert itself is the problem.
"The app is slow, we need a bigger box." A growing request queue with idle CPU is not a capacity problem, scaling out adds workers that will also block on the same downstream dependency or lock. perfmon's queue vs CPU shape tells you whether more hardware helps or just costs money.
"The 503 means the app crashed." A often means the pool is stopped or the HTTP.sys queue is full, the app may never have run at all. Confirm a worker exists before you go reading application stack traces that don't exist.
"It only happens sometimes, must be a race in the code." Intermittent failures that land on a clock, every N hours, or after quiet periods, are usually recycles and idle timeouts, not code races. Check the lifecycle policy before you go hunting for a threading bug.
"The GUI shows it's configured correctly." IIS Manager shows merged, user mode config. It cannot show kernel state, and it hides which file a value came from. "The GUI looks right" is not evidence the kernel agrees or that inheritance isn't overriding you.

When to stop debugging.

Root cause is a goal, not a duty. A staff engineer knows the moment when continuing to root cause is costing availability that stabilizing would restore, and stabilizes first.

Mitigate first triggers. Stop root causing and stabilize when: the app is down or degraded for users and you have a known safe reversion; the failure started right after a deploy or config change and you can roll that change back; or you're more than a few minutes in with no layer localized and the blast radius is growing. The reflex "I almost have it" is exactly when a long investigation costs the most uptime.

What stabilizing looks like here. Roll back to the last known good config snapshot (you kept one as text, that's what it's for). Recycle or restart the pool to clear a wedged worker or exhausted queue and buy a working window. Fail over to a healthy farm node and pull the sick one out of rotation. Disable the specific site or feature that's failing rather than letting it drag the whole worker down. Each of these restores service without requiring you to understand the fault yet.

Preserve evidence while you stabilize, this is the discipline that separates staff from senior. A recycle or rollback destroys the live state that holds your answer, so capture before you clear:
Take a memory dump of the wedged w3wp before recycling it, the call stacks that reveal the hang live only in that process, and a restart erases them forever.
Copy the current W3C logs and any FRET traces off the box before rotation or cleanup overwrites them.
Snapshot the current config  before you roll back, so you can diff the broken state against the good one afterward and actually learn the cause.
Note the exact timestamps of the incident window so you can align the preserved logs, event log entries, and perfmon baseline later.

Then stabilize, restore service, and root cause from the captured evidence on your own schedule, not with the site down and everyone watching. The mark of doing this well: users are served again within minutes, and you still have everything you need to find the real answer.

See also.
Tools, the instrument panel for this domain
Concepts ladder, the object model, pipeline, and config system
Dictionary, every IIS term defined
L09: Logging, diagnostics, and Failed Request Tracing
L03: Application pools, identity, and recycling
L07: TLS, certificates, SNI, and HTTPS hardening


Part 16. Tools.

IIS: Tools.
The staff engineer's instrument panel for IIS, what each instrument answers, how you actually use it under fire, and what to wire up before the incident finds you.

IIS is not one system you observe through one window. It is a stack: HTTP.sys in the kernel, the w3wp.exe worker in user mode, the module pipeline inside that worker, and a tree of XML config that governs all of it. Every tool in this panel looks at a different layer. The staff move is knowing which window shows the layer where your problem actually lives, so you do not spend twenty minutes reading access logs for a failure that never reached user mode. If any of the object model or pipeline terms below feel loose, keep./concepts.md and./dictionary.md open beside this.

The toolbox at a glance.

Core tools, deeply.

IIS Manager (inetmgr).

What it is. The MMC snap in that renders the whole object model, sites, applications, pools, bindings, and the per feature config panes, as a clickable tree.

How a staff engineer actually uses it. Not primarily for making changes. You open inetmgr to orient, to read the shape of a box you did not build in the first ninety seconds: how many pools, which pipeline mode and identity each runs, which sites share an IP, which apps are nested. The single most valuable button in the whole GUI is Configuration Editor: it lets you navigate to any config section (say ) and, crucially, shows you which config file a given value is coming from and generates the equivalent appcmd/PowerShell for the change you are about to make. That is how you learn where a setting truly lives instead of guessing.

One power move. Use the Worker Processes view (visible when you select the server node) to see live w3wp processes, then double click one to see its currently executing requests, the URL, the pipeline state, and the elapsed time of every request in flight right now. That is a real time hang detector built into the GUI.

Blind spot. It shows you the merged, effective config and the user mode world. It cannot show you what HTTP.sys in the kernel believes, and it happily displays a binding that the kernel will refuse to serve. When the GUI says "this is configured" but the request never arrives, the GUI is the wrong window, go to netsh.

appcmd.exe.

What it is. The command line front end to the same config model the GUI edits, living at. It reads and writes the exact XML files.

How a staff engineer actually uses it. As the truth serum for config. The GUI merges and hides; shows you the resolved configuration section as text you can pipe, diff, and paste into a ticket. Two commands earn their keep in incidents: tells you which pools have a live worker and its PID (a pool with no worker is your 503 story starting to write itself), and dumps every request executing across all workers with its age, the fastest possible "what is stuck?" from a terminal, no GUI round trip.

One power move. Capture a full config snapshot as text before and after any change ( scoped to the app, plus the site/pool definitions) and diff them. Now your change has a reviewable delta, and if it breaks something you know exactly what moved. This is how you make IIS config behave like code even on a box with no automation.

Blind spot. It operates on config and process state, not on request content or timing detail. It will tell you a handler mapping exists; it will not tell you that the handler threw at ExecuteRequestHandler. For that you need FRET.

PowerShell (WebAdministration / IISAdministration modules).

What it is. The drive and cmdlets that expose sites, pools, apps, and bindings as objects you can script. IISAdministration is the newer, more direct wrapper over the config API; WebAdministration is the older one you will still find everywhere.

How a staff engineer actually uses it. For anything that must happen the same way twice, provisioning a new node, applying a hardening baseline, rotating a cert across a farm. The staff instinct is: if you did it by hand in inetmgr, you will do it slightly differently on the next box and spend a Friday finding out why node 2 behaves differently from node 1. You write it once, check it in, and run it everywhere.

One power move. Keep a small script that reads the live config off a reference node and asserts it against a checked in baseline, a drift detector. Run it on a schedule and you find the manual 3 a.m. change someone made before it becomes an incident.

Blind spot. Two cmdlet families with overlapping, subtly different semantics is itself a hazard, mixing WebAdministration and IISAdministration in one script produces confusing state. It also cannot reach the kernel/Schannel layer; TLS protocol enablement lives in the registry, not in these modules.

W3C access logs.

What it is. One line per request text logs IIS writes to disk, one file per site per rollover period, with configurable fields: client IP, method, URI stem and query, status, substatus, and bytes.

How a staff engineer actually uses it. As the first evidence pull, and with three fields most people ignore. turns a generic into a specific root cause, is directory listing denied, is a malformed/locked web.config. is the underlying Windows error code and often names the real failure (e.g., a for file not found behind a ). is your latency histogram hiding in plain sight, grep and sort it and the slow endpoints announce themselves. The move is to add, and to the logged fields before you need them, then use LogParser (or any SQL over text tool) to aggregate.

One power move. Parse into a percentile distribution per URI stem. A p50 that is fine with a p99 that is catastrophic tells you it is a tail problem, contention or an external dependency, not a uniformly slow endpoint, and that redirects your entire investigation.

Blind spot. The log records what completed through IIS. A request that HTTP.sys rejected or queued and dropped may leave nothing here, which is exactly why a "no logs at all" symptom points you down to the kernel, not up to the app.

Failed Request Tracing (FRET).

What it is. IIS's deep trace mechanism. You define a rule, match on a status range, a URL pattern, or a threshold, and IIS writes a full XML trace of every pipeline event for matching requests: which module ran at each stage, timing between stages, and any error detail each module emitted.

How a staff engineer actually uses it. As the scalpel for failures that leave no application log, auth rejections, config time 500s, module ordering problems, and slow requests. The underused mode is the time taken trigger: set a rule to trace any request over some threshold and IIS captures the full pipeline breakdown of your slow requests automatically, showing you exactly which stage ate the milliseconds. That converts "the site is sometimes slow" into "the AuthenticateRequest stage is spending 4 seconds," which is a solvable problem.

One power move. Scope the rule tightly, one URL, one status, or a narrow time band, so you get a handful of rich traces instead of a flood. A FRET rule left wide open on a busy site generates gigabytes and becomes its own incident. Precision is the skill.

Blind spot. FRET sees the pipeline inside the worker. If the request never reached the worker (kernel reject, pool not started, HTTP.sys queue full), FRET has nothing to trace. Absence of a FRET trace for a "failing" request is itself a signal: the failure is below the pipeline.

What it is. The command line window into HTTP.sys, the kernel mode listener. dumps the live kernel view of every registered URL, the request queues, and connections. lists which accounts are allowed to reserve which URL prefixes. lists the certificate to endpoint bindings the kernel holds.

How a staff engineer actually uses it. As the answer to "the GUI says it is configured but nothing serves." IIS Manager edits user mode config; the kernel is a separate world with its own reservations and SSL bindings that can drift out of sync. When a binding refuses to work, tells you whether the kernel even knows about that URL, and tells you whether a cert is actually bound to that IP:port at the kernel, the layer where TLS is truly wired.

One power move. When TLS "won't bind" or a site silently fails HTTPS, reveals the bound cert hash and the application ID and store, letting you catch a binding pointing at a thumbprint whose cert was deleted, or bound in the wrong store. That is a failure no user mode tool will show you clearly.

Blind spot. It speaks kernel truth but knows nothing about your application, your handler mappings, or why the app throws once the request is safely delivered. It is the bottom of the stack, not the top.

Event Viewer / ETW.

What it is. The Windows event log. IIS adjacent components write here: WAS and the World Wide Web Publishing Service log pool start/stop/crash events; the Application log captures unhandled worker exceptions and.NET runtime errors; and the ASP.NET Core Module (ANCM) writes startup failure events here when a hosted app dies before it can log anything itself.

How a staff engineer actually uses it. As the crash and cold start ledger. When a pool won't stay up or a worker recycles under a crash, the System/Application logs carry the faulting module name and the exception, the thing the access log can't tell you because the request never completed. For ASP.NET Core specifically, an app that 500.30/500.31s at startup logs the reason to the Application log via ANCM, which is frequently the only place the true cause (a missing dependency, a bad config value read at boot) appears.

One power move. When you see rhythmic recycles, correlate the Application log crash timestamps against the pool's configured recycle schedule and against a memory limit event. If crashes align with a memory ceiling you set, it is not a crash, it is your own recycle policy, and the fix is config, not code.

Blind spot. It is coarse. It tells you a worker died and often what faulted, but rarely the request level path that got it there. Pair it with FRET (for the pipeline) or a memory dump (for the call stack).

Performance Monitor (perfmon).

What it is. The Windows counter system. IIS exposes counter sets, Web Service, W3SVC W3WP, ASP.NET / ASP.NET Core, and HTTP Service Request Queues, plus process, CPU, memory, and.NET CLR counters.

How a staff engineer actually uses it. To decide whether a slowdown is capacity or code. The counters that matter most are the request queue lengths (both the HTTP.sys queue and the ASP.NET queue) and current connections / current requests against CPU. A rising queue with idle CPU means requests are blocked waiting on something, a downstream dependency, a lock, thread starvation, not that the box is out of horsepower. That single distinction changes whether you scale out or go hunting for a blocking call.

One power move. Capture a counter set to a data collector log continuously (a lightweight always on baseline) so that when latency spikes you can look backward at the minutes before, not just forward from the moment you noticed. The shape of the queue right as it started climbing is the tell.

Blind spot. Counters describe symptoms at aggregate, they tell you a queue grew, not which request or which line of code grew it. They point you at the layer; they don't name the culprit.

Sysinternals (Process Explorer, Process Monitor).

What it is. Free deep inspection tools. Process Explorer shows a live process's threads, handles, loaded DLLs, and stacks. Process Monitor (ProcMon) captures every file system, registry, and process/thread operation with its result code.

How a staff engineer actually uses it. As the last resort that actually works. When IIS insists it "can't find" or "can't access" a file that plainly exists with plainly correct permissions, you run ProcMon, filter to the w3wp PID, and watch the exact path it tries and the exact result, and almost always discover it is looking somewhere you didn't expect (a wrong physical path, a probing path, an impersonated identity hitting a share it can't reach) or getting under an identity you didn't realize it was using. Process Explorer's thread stacks catch native hangs where the managed tools show nothing.

One power move. In ProcMon, filter on Result is not SUCCESS for the worker PID. The noise collapses and every failed file/registry access the worker just attempted is laid out in order, the fastest route to "IIS is running as an identity that can't read its own content."

Blind spot. It shows OS level operations, not application intent. It tells you the worker got reading a key; it doesn't tell you which feature needed that key. You supply the interpretation.

Certificate store +.

What it is. certlm.msc is the Local Machine certificate store where IIS server certs live (typically under Personal). is the kernel side view of which cert is bound to which endpoint.

How a staff engineer actually uses it. As a two window check, because TLS lives in two places at once. The store tells you whether the cert exists, whether its full chain is present (the missing intermediate problem is the number one "not trusted" cause), whether it is expired, and, critically, whether its private key is present and readable by the pool identity. The netsh side tells you what the kernel actually bound. A trust or handshake failure is almost always a disagreement between these two windows.

One power move. After importing a renewed cert, verify the pool identity has read access to the private key (not just the cert) before flipping the binding. The classic zero downtime rotation failure is a perfectly valid new cert whose private key the worker can't read, the handshake dies with a misleading error, and you were looking at the cert dates the whole time.

Blind spot. Neither window knows what protocol versions or cipher suites are negotiable, that is Schannel, configured in the registry, inherited by IIS. A cert can be flawless and the connection still fail because the client and Schannel share no acceptable protocol. Treat specific protocol/cipher guidance as time sensitive and verify current recommendations (see Rung 7 in./concepts.md).

Choosing under pressure.

"The site returns 503 / Service Unavailable." Go to process state first, not logs. (or the Worker Processes view), is there a worker at all? No worker usually means the pool is stopped or crash looping on start: check the Application/System event log for the stop reason. A worker present but 503 ing points at the HTTP.sys queue being full or the pool disabled. Access logs come after you know whether a worker exists.

"It works on HTTP but HTTPS fails or shows 'not trusted'." Two windows, in order: certlm.msc to confirm the cert's chain, expiry, and readable private key; then to confirm what the kernel actually bound to that IP:port. If both look right and it still fails, suspect Schannel protocol/cipher mismatch, the layer neither IIS tool controls.

"Requests are slow, intermittently." perfmon first to classify: rising request queue with idle CPU = blocked/contended, not capacity. Then a FRET rule with a time taken trigger to capture the pipeline breakdown of the slow requests and name the stage eating the time. Don't start in the access log; there tells you which endpoint is slow but not why.

"A request fails with a 4xx/5xx and the app logged nothing." Read the substatus in the access log to narrow the family ( vs, vs ), then set a tightly scoped FRET rule on that exact status and URL to see which module or pipeline stage produced it. If FRET captures nothing, the failure is below the pipeline, go to netsh and the event log.

Setup that pays rent.

The incident is not the time to add logging. Everything below is cheap to wire up on a calm afternoon and decisive at 3 a.m.
Log the diagnostic fields now. The default W3C field set is thin. Add, and to every site's logging before an incident, otherwise your forensic evidence is missing the three fields that actually localize a fault, and you cannot retroactively enrich logs you already wrote.
Pre stage FRET, keep it disarmed. Define the tracing provider areas you care about and know the exact scoped rule you'd enable, so during an incident you arm a rule rather than learn the feature. A tight rule (one URL, one status or a time band) is the difference between three useful traces and a gigabyte of noise that fills the disk mid incident.
Keep an always on perfmon baseline. A lightweight data collector capturing queue lengths, current requests, CPU, worker memory, and.NET CLR counters means that when latency spikes you can look at the minutes before it started. Without it you only ever see the aftermath.
Snapshot config as text, on a schedule. Export the full config ( scopes, plus site/pool/binding definitions) into source control so you always have a known good baseline to diff against and a drift detector to catch the undocumented manual change. This is what makes "what changed?" answerable.
Turn on ANCM stdout / enhanced diagnostics for ASP.NET Core hosts, deliberately, and remember to turn stdout back off. A boot failing Core app tells you nothing unless ANCM diagnostics are capturing startup. Wire the path and know the toggle before the deploy that fails, but treat persistent stdout logging as temporary, it grows unbounded and is a diagnostic aid, not a steady state log.
Verify cert private key ACLs at import, not at cutover. Bake "grant the pool identity read on the private key" into your rotation runbook so the zero downtime rotation is actually zero downtime.
Have Sysinternals on the box (or ready to drop). ProcMon and Process Explorer are the tools you reach for exactly when you're already in trouble; a box without them means downloading tools during an incident.

For the debugging playbook that puts these instruments to work, the failure taxonomy, the triage order, and the classic nightmare bugs, see./debug.md.


Part 17. Dictionary.

IIS, Internet Information Services: Exhaustive Dictionary.
Terms are alphabetically sorted. Each entry is defined plainly in 1, 3 sentences. Where a concrete example aids understanding one is included. Version specific limits and exact defaults vary by Windows/IIS release, verify current values against Microsoft documentation.

A.

ANCM stdout Log
The file where ASP.NET Core Module writes the hosted process's standard output stream before the application is fully started. Useful for diagnosing startup crashes that occur before the application's own logging infrastructure is initialized. Enable it via and stdoutLogFile in web.config; disable in production once the issue is resolved because it can grow without bound.

Anonymous Authentication
An IIS authentication provider that allows any client to access a resource without supplying credentials. IIS serves the request under a configured anonymous user account (classically IUSR). It is enabled by default and is typically combined with application level authorization to control access.

appcmd
The command line administration tool shipped with IIS. It can create, query, update, and delete sites, applications, application pools, and configuration sections without opening IIS Manager. Example.

Application
A unit within a Site that maps a URL path prefix to a physical directory and runs inside a designated Application Pool. A site can contain multiple applications; for example, and can be separate applications with separate pools and separate process identities.

Application Pool
An isolated container that groups one or more applications and runs them inside one or more Worker Processes. Pools enforce process boundaries so that a crash or runaway in one pool does not affect applications in another pool. Key settings include the.NET CLR version (or No Managed Code), the identity, and the recycling schedule.

ApplicationPoolIdentity
A built in virtual account automatically created for each application pool, named. It runs with minimal Windows privileges and requires no password management. Granting file system permissions to is the recommended least privilege approach for most deployments.

Application Request Routing (ARR)
An IIS extension that provides HTTP level load balancing, health monitoring, and reverse proxy capabilities across a server farm. ARR inspects requests and forwards them to back end servers using rules, affinity cookies, or weighted algorithms. It is commonly paired with URL Rewrite to create the proxy forwarding rules.

applicationHost.config
The master IIS configuration file, stored at. It defines the global server defaults, all sites, application pools, and which configuration sections can be delegated to lower level web.config files. Direct edits take effect immediately but bypass the safety checks of IIS Manager; always back up before editing manually.

Authorization Rules
IIS level access control entries configured in that allow or deny access to URL paths based on Windows user or role membership, independent of application code. Rules are evaluated top to bottom; the first match wins. Example: deny anonymous users and allow only the Admins role for.

B.

Basic Authentication
An HTTP authentication scheme where the browser sends credentials as a Base64 encoded Authorization header. IIS validates the credentials against Windows accounts. Because Base64 is trivially reversible, Basic Authentication must always be used over HTTPS to be secure.

Binding
A combination of protocol, IP address, port, and optional host header that tells IIS which incoming TCP connections a site should answer. A single site can have multiple bindings (e.g., HTTP on port 80 and HTTPS on port 443). Two sites cannot share the same binding tuple unless SNI is used to differentiate by hostname.

C.

Centralized Certificate Store (CCS)
An IIS feature that lets you store SSL/TLS certificates in a single file system folder shared across multiple servers, with IIS automatically selecting the correct certificate by matching the hostname to the certificate file name. This simplifies certificate management in web farm scenarios because certificates do not need to be imported into each server's certificate store individually.

Certificate Rotation
The process of replacing an expiring or compromised TLS certificate with a new one without downtime. In IIS this involves importing the new certificate into the Windows Certificate Store (or placing it in the Centralized Certificate Store), then updating the HTTPS binding to reference the new thumbprint. In farm setups, rotation must be coordinated across all nodes.

Certificate Store
The Windows system repository (managed by the CryptoAPI / CNG layer) where X.509 certificates and their private keys are stored. IIS HTTPS bindings reference certificates in the (My) store by thumbprint. The store is used rather than the current user store so that the certificate is accessible to IIS service processes.

Cipher Suite
A named algorithm bundle that defines the key exchange, authentication, encryption, and MAC algorithms used in a TLS handshake (e.g., TLS AES 256 GCM SHA384). Windows exposes cipher suite ordering through Group Policy, the registry, or the IIS Crypto tool. Weak cipher suites (RC4, 3DES, export grade) should be disabled; the preferred set changes as cryptographic research evolves, consult current Microsoft guidance.

Client Certificate Mapping
An IIS authentication mode where the client presents an X.509 certificate during the TLS handshake and IIS maps that certificate to a Windows account or an arbitrary identity. IIS supports both Active Directory Certificate Mapping (one to one and many to one via AD) and IIS Certificate Mapping (rules stored in applicationHost.config).

Configuration Inheritance
The mechanism by which IIS merges configuration from multiple levels, applicationHost.config becomes optional web.config files at the site root becomes web.config files in sub directories, with lower level files overriding or extending higher level settings. This lets individual applications customize behavior without touching the global config, as long as the relevant sections are unlocked for delegation.

D.

Dynamic Compression
An IIS feature that compresses HTTP response bodies on the fly using gzip or Brotli for content that cannot be pre compressed (e.g., dynamically generated HTML or API responses). It trades CPU cycles for reduced bandwidth. Static file compression caches the compressed output; dynamic compression does not.

Dynamic IP Restriction
An IIS security feature that automatically blocks or challenges IP addresses that exceed a configurable threshold for concurrent requests or request rate. It defends against basic denial of service and credential stuffing attacks without requiring a separate WAF.

F.

Failed Request Tracing (FRT / FREB)
An IIS diagnostic feature that records a detailed event trace for any request that matches configured criteria (status code, time taken, event severity). The trace is written as an XML file that can be opened in a browser as a formatted waterfall view showing every IIS pipeline event, its duration, and any error details. It is invaluable for diagnosing 500 errors, slow requests, and authentication failures.

Feature Delegation
The IIS configuration system's mechanism for deciding which web.config settings site owners or application developers are permitted to override. Each in applicationHost.config carries a delegation state: Locked (cannot be overridden), or (child can override). Administrators control delegation globally or per site.

Forwarded Headers
HTTP headers (, ) that a reverse proxy (ARR, nginx, Azure Front Door) injects to carry the original client IP, scheme, and host to the back end server. ASP.NET Core's UseForwardedHeaders middleware reads these headers and updates HttpContext so that the application sees the real client context rather than the proxy's address.

H.

Handler Mapping
A rule that maps a URL pattern or file extension to a specific handler, either a managed HttpHandler, a FastCGI program, a CGI script, or the static file handler. Example: mapped to the FastCGI handler pointing at. Handlers are evaluated after modules run; the first matching handler wins.

Host Header
The HTTP/1.1 request header that contains the domain name the client intended to reach. IIS uses the host header to route a request to the correct site when multiple sites share the same IP address and port. A binding with a blank host header value acts as a wildcard, catching requests that match no other binding.

Hosting Bundle
The Windows installer package published by Microsoft that installs both the.NET Runtime and the ASP.NET Core Module (ANCM) in a single step. It is the correct installer to run on an IIS server that will host ASP.NET Core applications. Installing only the.NET SDK or Runtime without the hosting bundle will not register ANCM.

HSTS (HTTP Strict Transport Security)
A browser security policy, declared via the response header, that instructs browsers to connect only over HTTPS for a specified duration. IIS can add this header via the HTTP Response Headers feature or URL Rewrite. Including includeSubDomains and submitting to the HSTS preload list provides the strongest protection.

HTTP.sys
The Windows kernel mode HTTP listener (http.sys driver) that sits below IIS and handles raw TCP connections, TLS offload, HTTP parsing, and kernel mode output caching. All HTTP traffic destined for IIS passes through HTTP.sys, which is why URL registrations for non IIS listeners (e.g., WCF self hosted services or Kestrel with direct port binding) also require HTTP.sys URL ACLs via.

HTTP Status and Substatus Codes
IIS extends standard HTTP status codes with a second numeric field (substatus) that narrows the cause of an error. For example, is "File not found," while is "File extension denied" by request filtering. The full table of IIS status/substatus codes is in Microsoft documentation and is essential reading for diagnosing issues from logs.

I.

IIS (Internet Information Services)
Microsoft's web server platform built into Windows Server (and optionally Windows client editions). IIS hosts websites, web applications, and web services, providing HTTP/HTTPS termination, authentication, authorization, static file serving, and a pipeline for managed (.NET) and native request processing modules. It is configured primarily through applicationHost.config and per application web.config files.

IIS Manager (inetmgr)
The graphical MMC snap in for administering IIS, launched by running inetmgr or searching "Internet Information Services (IIS) Manager." It provides a tree view of the server, sites, and applications, and exposes all major configuration features as icon driven panels. Changes made in IIS Manager are written to applicationHost.config or the relevant web.config.

Idle Timeout
An Application Pool setting that shuts down the worker process after it has had no requests for a configured period (default is typically 20 minutes, but verify current defaults). When the next request arrives, IIS spins up a new worker process, causing a "cold start" delay. Setting idle timeout to disables shutdown; setting it alongside an AlwaysRunning start mode keeps the process alive permanently.

In Process Hosting
An ASP.NET Core hosting model where the application runs inside the IIS worker process (w3wp.exe) via the ASP.NET Core Module. The module calls into the CoreCLR hosted in the same process, eliminating the loopback network hop to Kestrel. This is the default and higher throughput model for ASP.NET Core on IIS.

Inbound Rule (URL Rewrite)
A URL Rewrite rule that inspects the incoming request URL (and optionally headers or server variables) and can rewrite, redirect, or stop the request before it reaches the application. Inbound rules are the most common type, used for canonical redirects, path normalization, and reverse proxy forwarding.

Integrated Pipeline
The IIS 7+ architecture that merges the IIS native request pipeline with the ASP.NET managed pipeline into a single unified pipeline. All requests, including static files, pass through all registered managed modules. This contrasts with the legacy "Classic" pipeline mode (IIS 6 compatibility), where managed code only processed requests explicitly mapped to ASP.NET.

K.

Kerberos / NTLM / Negotiate
Windows Authentication challenge response protocols used when the IIS Windows Authentication provider is enabled. Negotiate is the IIS default provider and tries Kerberos first, falling back to NTLM if Kerberos is unavailable. Kerberos requires a properly configured Service Principal Name (SPN) and is preferred because it supports mutual authentication and delegation. NTLM is a challenge response scheme that works without a domain controller on the request path but does not support true delegation.

Kerberos Double Hop
The situation where a client authenticates to IIS with Kerberos and the IIS application then needs to make an authenticated call to a second back end service (e.g., SQL Server) using the client's identity. A second "hop" of Kerberos delegation requires either Unconstrained Delegation (broad and risky) or Constrained Delegation (resource based or service based, configured in Active Directory). Without proper delegation, the back end service sees the IIS machine account, not the original user.

Kernel Mode Caching
An HTTP.sys feature that stores responses for cacheable URLs directly in kernel memory, allowing subsequent identical requests to be served without ever entering user mode IIS or application code. This provides the highest possible throughput for static or output cached content. Responses that set cookies, require authentication, or vary by query string may be ineligible.

Kestrel
The cross platform, in process HTTP server built into ASP.NET Core. When hosting ASP.NET Core on IIS in Out of Process mode, Kestrel listens on a localhost port and IIS acts as a reverse proxy in front of it. Kestrel is not a full featured edge server; it relies on IIS (or another reverse proxy) for TLS termination, request filtering, and process lifecycle management in production.

L.

Least Privilege Hardening
The practice of running IIS components with the minimum Windows permissions required and nothing more. Concrete steps include: using ApplicationPoolIdentity instead of NetworkService or LocalSystem; granting read only NTFS permissions on content directories; disabling directory browsing; removing unused modules; enabling request filtering to block dangerous extensions; and using a dedicated low privilege service account when the pool needs network access.

M.

Managed Module
An IIS pipeline module written in.NET (implementing IHttpModule) that runs in the Integrated Pipeline. Managed modules have access to the full ASP.NET request lifecycle events and can read and modify requests and responses. Examples include FormsAuthentication, OutputCache, and custom logging modules.

Module
A pluggable component registered in the IIS pipeline that handles a specific cross cutting concern, authentication, compression, URL rewriting, logging, etc. Modules are invoked at designated pipeline events for every request. IIS ships with a large set of built in modules; third parties and developers can add custom ones.

N.

Native Module
An IIS pipeline module implemented as an unmanaged C/C++ DLL that registers with IIS through the native (IHttpModule) C++ API. Native modules run with higher performance than managed modules because there is no CLR overhead. Examples include StaticFileModule, HttpCacheModule, and UrlRewriteModule.

No Managed Code
An Application Pool CLR version setting that tells IIS not to load the CLR into the worker process at all. Use this for application pools that host only native module content, PHP applications, or ASP.NET Core (which manages its own runtime). Loading an unnecessary CLR wastes memory and startup time.

O.

Out of Process Hosting
An ASP.NET Core hosting model where the application runs in a separate dotnet.exe process alongside but outside w3wp.exe. The ASP.NET Core Module acts as a process manager and reverse proxy, forwarding HTTP requests over a loopback connection to Kestrel. This model is more isolated (a crash does not bring down the IIS worker process) but has slightly higher latency due to the loopback hop.

Outbound Rule (URL Rewrite)
A URL Rewrite rule that inspects and optionally modifies the HTTP response, typically the response body or Location header, before IIS sends it to the client. Outbound rules are less common and more expensive (they may require response buffering) but are useful for link fixup behind a reverse proxy or for injecting response headers.

Output Caching
An IIS feature that stores the full HTTP response for a URL in memory (user mode) or kernel memory so that subsequent requests for the same URL are served from cache without invoking application code. Cache entries can be keyed by URL, query string, headers, or other variables, and can be configured with expiry times or cache control dependencies.

Overlapped Recycle
An Application Pool recycling mode where IIS starts a new worker process and waits for it to begin accepting requests before sending the termination signal to the old one. This provides near zero downtime recycling. Without overlapped recycle, there is a brief gap where no worker process is running.

P.

Pool Recycling
The periodic or event triggered replacement of an Application Pool's worker process with a fresh instance. Recycling clears in process state, releases memory leaks, and resets handles. Triggers include a schedule (time of day or elapsed time), memory threshold (private bytes or virtual memory), request count, or specific failure conditions. Overlapped Recycle minimizes downtime during scheduled recycles.

R.

Redirect vs Rewrite
Two distinct URL Rewrite actions. A redirect sends an HTTP 301/302/307/308 response to the client, causing the browser to issue a new request to the target URL, the client sees the new URL in the address bar. A rewrite silently changes the URL that IIS uses internally to process the request, the client never knows the original URL changed. Redirects are for canonical URL enforcement; rewrites are for path mapping and reverse proxy forwarding.

Request Filtering
An IIS security module that blocks requests based on configurable rules before they reach application code: maximum URL length, maximum query string length, disallowed file extensions, disallowed HTTP verbs, disallowed URL sequences (e.g., ), and maximum request entity size. It is IIS's first line of defense against malformed or malicious HTTP requests and replaces the legacy URLScan ISAPI filter.

Reverse Proxy
A server that accepts client requests and forwards them to one or more back end servers, then returns the back end response to the client. IIS acts as a reverse proxy using ARR and URL Rewrite, commonly to front ASP.NET Core (Kestrel), Node.js, or other HTTP servers running on localhost. The reverse proxy terminates TLS, enforces request filtering, and can load balance across multiple back end instances.

S.

Schannel
The Windows Security Support Provider (SSP) that implements TLS/SSL. IIS relies on Schannel for all HTTPS handshakes, certificate management, and cipher negotiation, IIS itself does not implement TLS. Cipher suite and protocol (TLS 1.2, TLS 1.3) configuration is done at the Schannel layer via registry keys or Group Policy, and applies to all Windows processes using Schannel, not just IIS.

Section Locking
A configuration system enforcement mechanism that prevents child web.config files from overriding a particular configuration section. Sections can be locked globally  or per location block. Locking is used by server administrators to enforce security policies (e.g., preventing applications from disabling authentication) that application developers cannot circumvent.

Server Certificate
The X.509 certificate bound to an HTTPS site binding that IIS presents to clients during the TLS handshake to prove the server's identity. The certificate must be trusted by the client (directly or via a chain to a trusted root CA), must match the hostname being requested, and must not be expired. IIS stores a reference to the certificate by thumbprint in the HTTPS binding configuration.

Server Name Indication (SNI)
A TLS extension that allows the client to send the requested hostname during the TLS handshake, before the server selects a certificate. This allows a single IP address and port to serve HTTPS for many different hostnames, each with its own certificate. IIS supports SNI on supported Windows Server versions, consult current docs for the minimum version.

Site
The top level IIS container that groups one or more Applications and is associated with one or more Bindings. A site represents a logical website (e.g., www.example.com). IIS can host many sites on the same server, differentiated by their bindings.

system.webServer
The XML configuration section group in both applicationHost.config and web.config that contains all IIS specific settings, modules, handlers, URL rewrite rules, request filtering, security, compression, etc. It is distinct from the system.web section group, which contains legacy ASP.NET Classic settings.

T.

TLS / HTTPS Binding
An IIS site binding that uses the https protocol, associating an IP address (or wildcard), port 443 (or a custom port), an optional hostname (for SNI), and a certificate thumbprint. IIS registers this binding with HTTP.sys, which handles the TLS handshake using Schannel. The certificate referenced must exist in the Local Machine certificate store at the time of binding creation.

U.

URL Rewrite
An IIS extension module (downloadable from Microsoft) that evaluates incoming request URLs and server variables against regex or wildcard patterns and can rewrite the URL, issue redirects, set response headers, or abort the request. It is a prerequisite for ARR based reverse proxying and is the primary tool for implementing canonical redirects, trailing slash rules, and extensionless URL routing in IIS.

V.

Virtual Directory
A named alias within an Application that maps a URL path segment to a physical directory on disk (or a UNC path on a file server). Unlike an Application, a Virtual Directory does not have its own Application Pool, it shares the pool of its parent Application. Example: aliased to within the root application.

W.

W3C Logging
The default IIS logging format (named after the W3C Extended Log File Format) that writes one text line per HTTP request to a log file. Each line records fields such as date, time, client IP, method, URI stem, URI query, status code, substatus, bytes sent/received, and time taken. Log files rotate daily by default and are stored under. These logs are the primary source for traffic analysis, forensics, and billing.

Web Farm / Shared Configuration
A deployment topology where multiple IIS servers serve the same site behind a load balancer. Shared Configuration is an IIS feature that points all servers at a single applicationHost.config stored on a file share, ensuring configuration is identical across nodes. Certificates, machine keys, and ASP.NET Data Protection keys must also be shared or synchronized for sessions and auth tokens to work across nodes.

Web Garden
An Application Pool configuration where multiple worker processes (w3wp.exe instances) handle requests for the same pool simultaneously. The Maximum Worker Processes setting (default 1) controls this. Web gardens increase CPU utilization on multi core machines but complicate in memory state (sessions, caches) because requests may land on different processes; avoid in memory session state and prefer distributed caches in web garden deployments.

web.config
An XML configuration file placed in an application's physical directory that can override or extend IIS and ASP.NET settings for that application and its subdirectories. For ASP.NET Core, web.config is the minimal file that configures ANCM (the aspNetCore handler) and stdout logging. For classic ASP.NET, it also configures system.web settings such as authentication mode, session state, and compilation options.

Windows Authentication
An IIS authentication provider that uses Kerberos or NTLM to authenticate Windows domain or local machine accounts without requiring the user to enter credentials (in Intranet browser scenarios the browser passes credentials automatically). It is suited for internal corporate applications where all users have Windows identities. It does not work across the internet without VPN because NTLM requires network access to a domain controller, and Kerberos requires proper SPN and delegation setup.

Worker Process (w3wp.exe)
The user mode executable (w3wp.exe) that hosts one or more IIS applications and executes the IIS request pipeline. Each Application Pool has at least one worker process. The process runs under the pool's configured identity and is restarted by IIS's Windows Process Activation Service (WAS) upon crash or scheduled recycle. In In Process ASP.NET Core hosting, the.NET runtime and application code run directly inside w3wp.exe.

Last updated: 2026 06 13. Verify version specific limits, defaults, and registry paths against the current Microsoft IIS documentation at learn.microsoft.com/iis.
