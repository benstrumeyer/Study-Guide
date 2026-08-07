# IIS — Internet Information Services: The Complete Mini-Course

IIS (Internet Information Services) is Microsoft's web server, built into Windows Server (and available on desktop Windows). It sits between the network and your application code: accepting HTTP/HTTPS connections, enforcing policy, and handing requests to the right handler. Learning IIS well means understanding three things at once: **the object model** (sites, applications, application pools), **the request pipeline** (the ordered chain of modules and handlers every request passes through), and **the configuration system** (hierarchical XML files that control both). By the end of Level 10 you will be able to take a bare Windows Server, install IIS, host both static content and ASP.NET Core apps, secure them with proper TLS and authentication, diagnose any failure from log evidence, and harden and reproduce the whole configuration as version-controlled text across a farm of servers.

The ten levels build strictly on each other — each assumes everything before it. Levels 1–2 give you the object model. Levels 3–4 give you process isolation and request routing. Level 5 gives you the configuration system itself. Level 6 hosts modern .NET. Levels 7–8 secure the edge. Level 9 gives you the diagnostic toolkit. Level 10 assembles everything into a defensible production baseline.

**How to use this lesson:** Read it top to bottom once for the arc, then use it as a spoken-Q&A reference — ask to go deeper on any concept, request a walkthrough of any XML snippet, or ask "what would you check first" for any failure scenario. Every concept in the source concept map is covered here; nothing is dropped, only compressed.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Install IIS, understand the request path from browser to file, know Site/Application/Pool |
| 2 | Beginner | Navigate the containment tree; Application vs. Virtual Directory |
| 3 | Novice | Application Pools: worker processes, identity, recycling |
| 4 | Novice | Bindings, host headers, HTTP.sys, the integrated pipeline |
| 5 | Intermediate | Distributed configuration: applicationHost.config, web.config, locking, appcmd |
| 6 | Intermediate | Hosting ASP.NET Core: ANCM, in-process vs. out-of-process |
| 7 | Advanced | TLS, certificates, SNI, HSTS, Schannel, zero-downtime rotation |
| 8 | Advanced | Authentication, authorization, URL Rewrite |
| 9 | Expert | Logging, status/substatus codes, Failed Request Tracing, ANCM diagnostics |
| 10 | Master | Caching, compression, hardening, web farms, configuration as code |

---

## Level 1 — What IIS Actually Is, and Your First Hosted Site

**Capability:** Install the IIS role/feature, create a site bound to a port, serve static files, and narrate the full request path from browser to file.

**Concept cluster:** the role of a web server; IIS as a Windows feature/role; IIS Manager (inetmgr); the three core objects — Site, Application, Application Pool; physical-path-to-URL mapping; HTTP vs HTTPS at a glance.

### Teaching

Think of IIS as a concierge, not a room. The concierge (IIS) does not live in the room (your files) and does not care what's in it — its entire job is to accept an arrival (an HTTP request), match it against a registry (its configuration), and route it to the right place. Every part of that job is a named, inspectable, configurable object.

IIS is not a third-party download — it ships as a Windows Feature (client editions) or Windows Server Role. Enabling it installs several distinct pieces with distinct jobs, and understanding the separation matters enormously for diagnosis later:

- **HTTP.sys** — a kernel-mode driver that owns the TCP ports and accepts raw HTTP connections. It runs in the kernel, which is why IIS survives application crashes without the port disappearing.
- **WAS (Windows Activation Service)** — reads the IIS configuration and manages the worker-process lifecycle: starting one when a request arrives for a pool that isn't running, killing idle ones.
- **W3SVC (World Wide Web Publishing Service)** — coordinates with HTTP.sys to route requests to the right worker process.
- **w3wp.exe** — the worker process itself, one per application pool by default. Your application code runs here.
- **inetmgr.exe** — the GUI. It is just a front-end that reads and writes XML configuration files; nothing it does is magic.

When someone says "IIS crashed," they almost always mean a `w3wp.exe` crashed — not HTTP.sys, not WAS. HTTP.sys almost never crashes because it does very little; w3wp.exe crashes because application code does things that kill processes (stack overflows, unhandled exceptions, OOM). This layering is intentional: your app dying should never take down the OS's ability to answer HTTP requests at all.

**The three objects you live in:**
- **Site** — the front door. Bound to one or more IP/port/hostname combinations. Always contains at least one application (the mandatory root application at `/`).
- **Application** — a logical unit of code or files mapped to a URL prefix, running in one Application Pool.
- **Application Pool** — the actual worker process. This is where memory, identity, and isolation decisions live.

**The full path a request takes**, for a static HTML response:
1. Browser resolves hostname → IP (DNS/hosts file).
2. Browser opens TCP connection.
3. HTTP.sys completes the TCP handshake at kernel level — no user-mode code has run yet.
4. HTTP.sys parses headers, matches Host header + port against its URL reservation table (populated from `applicationHost.config` by WAS at startup).
5. HTTP.sys queues the request in the target pool's kernel-mode request queue.
6. `w3wp.exe` for that pool dequeues it (WAS launches the worker first if none is running).
7. The worker runs the request through the integrated pipeline (auth, authorization, URL rewrite, handler selection, etc.).
8. The static-file handler maps the URL path onto a physical file path and streams it back.
9. The response returns through the pipeline, then HTTP.sys, to the browser.

The critical insight: steps 1–3 happen entirely in the kernel; steps 6–9 happen in a user-mode process that can die without affecting the kernel's ability to accept the next connection. That's what makes IIS production-grade rather than a toy.

Configuration lives in XML. The master file is `applicationHost.config` at `%SystemRoot%\System32\inetsrv\config\`. Every site, application, pool, binding, and module registration lives there. Child applications get their own `web.config` files that extend or override selected parent settings (full depth in Level 5). Every click in IIS Manager is a write to this file — you can read and edit it directly.

When something goes wrong, the answer is almost always in one of the three core objects: wrong binding on the site, wrong physical path on the application, or a pool identity that can't read the files. Knowing the three objects tells you where to look first.

**Prove it:** Install the IIS role/feature, create one new site bound to a port, point it at a folder of static files, browse to it from another machine on the network, and narrate out loud the exact path the request took from browser to file.

---

## Level 2 — Sites, Applications, Virtual Directories, and the Containment Tree

**Capability:** Navigate the full containment hierarchy, distinguish an Application from a Virtual Directory, configure default documents, reason about nested applications.

**Concept cluster:** hierarchy server → sites → applications → virtual directories; Application (own root, own pool) vs. Virtual Directory (path alias only); URL-segment-to-tree mapping; default documents; multiple apps under one site; nesting behavior changes.

### Teaching

IIS's object model is a strict tree, stored in `applicationHost.config`:

```
Server → Sites → Site → Application ("/" mandatory) → Virtual Directory ("/" mandatory)
                       → Application ("/app2")        → Virtual Directory ("/")
                       → Virtual Directory ("/shared") — attached to root Application, not a new app
```

Every site must have a root application at `/`. Every application must have a root virtual directory at `/`. Both are created automatically with the site; you create additional ones deliberately.

**An Application is a true isolation boundary.** It has: (1) its own application pool — a crash in one app's pool does not touch another's; (2) its own configuration root — its `web.config` at its physical root is authoritative for its subtree; (3) its own in-process state — session, MemoryCache, static variables are scoped to its worker process and cannot be shared across pools; (4) its own recycle lifecycle — recycling one pool never touches another.

**A Virtual Directory is nothing more than a name-to-physical-path alias.** It has no pool, no process, no configuration boundary. It is a child of an Application (never a sibling of a Site), meaning its full URL path is the parent application's path plus its own alias. Requests to it are handled by the owning application's worker process and pool identity — even if the physical folder lives outside the site root entirely, or on a UNC share.

**How a request walks the tree** for `GET /app2/reports/q1.html`: IIS matches the site by binding, then walks applications for the *longest matching path prefix* — `/app2` wins over `/`. It strips `/app2`, is left with `/reports/q1.html`, checks for a matching virtual directory inside `/app2` (finds none, uses the root vdir), and looks up `reports\q1.html` under that application's physical root. For `GET /shared/logo.png` where `/shared` is a virtual directory on the *root* application: the longest matching *application* path is still `/` (because `/shared` is not an application path), then IIS finds the `/shared` virtual directory inside the root application and maps `logo.png` there — served under the **root pool's identity**, not some separate one.

This is why a virtual directory *looks* identical to a nested application in the URL bar but behaves completely differently underneath: same-looking path, different isolation, different config scope, different security context.

**Default documents** are a filename list IIS tries when a request targets a bare directory path (`/` or `/subfolder/`) — `index.html`, `default.html`, etc. This is configured per-Application (`<defaultDocument>` in web.config); a virtual directory inherits its owning application's list and cannot override it independently (unless promoted to an application).

A common beginner trap is putting real code at a Virtual Directory instead of an Application — since there's no pool selector on that dialog, the code silently inherits the parent app's pool, bitness, and CLR settings, which is rarely what you want. The fix in IIS Manager is literally called **Convert to Application** — it wraps the `<virtualDirectory>` element into a new `<application>` element with its own pool assignment.

Also note: applications can nest by URL depth (`/api`, `/api/v2`) but they are *siblings* in the config tree regardless — there is no automatic parent-child inheritance between them just because their paths nest. `/api/v2`'s `web.config` does not inherit anything special from `/api`'s just because the URL looks nested.

**Prove it:** Build one site with a root app plus a child application at `/app2` in a different pool, and a virtual directory at `/shared` pointing outside the site root; demonstrate all three respond correctly and explain precisely why `/app2` and `/shared` behave differently.

---

## Level 3 — Application Pools: Worker Processes, Identity, and Recycling

**Capability:** Create and configure Application Pools, choose identities deliberately, configure idle timeout and recycling, and explain exactly what state each event destroys.

**Concept cluster:** w3wp.exe and the pool backing it; pool isolation as fault/security boundary; pool identity (ApplicationPoolIdentity vs built-in vs custom domain accounts); idle timeout and on-demand start; recycling triggers and overlapped-recycle behavior; the cost of recycles to in-memory state.

### Teaching

Every Application Pool maps to one (by default) `w3wp.exe` worker process. This is your **primary fault isolation unit**: separate memory space, separate handles, separate security token per pool. A memory leak or crash in App A's pool cannot touch App B's pool — IIS simply respawns the crashed worker. This is the strongest isolation short of separate machines.

**Pool identity** is the Windows security principal the worker process runs under, and it governs: what files/folders the process can read or write (NTFS ACLs), whether it can open named pipes/registry keys/network resources, whether it can authenticate to SQL Server with Windows auth, and whether it can delegate credentials further (Kerberos delegation — Level 8).

Four identity options, in order of what you should actually use:
- **ApplicationPoolIdentity** (the correct default) — a synthetic virtual account auto-created per pool, `IIS AppPool\<PoolName>`. No password to manage, least privilege by construction. You grant NTFS rights to it by name even though it doesn't appear in Local Users and Groups (you must search the local machine, not the domain, in the object picker — or use `icacls` directly, which always works).
- **NetworkService / LocalService** — legacy, rarely correct today.
- **LocalSystem** — full admin power; almost never appropriate. If you're elevating to LocalSystem to fix an "access denied," that's a signal your NTFS permissions are wrong, not that you need more privilege.
- **Custom domain account** — needed when the app must authenticate to a remote resource (SQL Server via Windows auth, a file share, an SMTP relay needing Kerberos). Give it only what it needs. Group Managed Service Accounts (gMSAs) are the modern best practice here — auto-rotating passwords, no manual credential toil.

A very common beginner mistake: granting NTFS rights to `IUSR` (the anonymous *request* identity) instead of the pool identity (the *process* identity). They are different accounts controlling different things — IUSR governs the inbound anonymous request's file-access check; the pool identity governs what the worker process itself can touch. Grant rights to `IIS AppPool\<PoolName>`.

**Idle timeout** (default ~20 minutes, verify current default) shuts down the worker after no requests for that long — freeing RAM on low-traffic servers at the cost of a cold-start delay on the next request (CLR load, app startup, cache warm-up all paid again). Mitigate via idle timeout = 0, `Start Mode = AlwaysRunning`, or the `applicationInitialization` feature which pre-warms a fresh worker with configured warm-up URLs before routing real traffic to it.

**Recycling** replaces the current worker with a fresh one — IIS's pragmatic answer to gradual leaks and state corruption rather than requiring every app to be perfectly leak-free. Triggers: regular time interval (default ~1740 minutes / 29 hours), specific times of day (more predictable — schedule for 3 AM, not whenever the server happened to boot), virtual/private memory thresholds, request count, or any configuration change (which always triggers an automatic recycle).

**Overlapped recycling** (default, and the behavior to actually understand): IIS starts the new worker, waits for it to signal readiness, routes new requests there, lets the old worker drain in-flight requests, then terminates it once drained (or after an overlap timeout). From the outside this is nearly invisible — no dropped requests, just a brief window with two workers alive.

**What a recycle destroys**, and this is the lesson most developers learn the hard way: in-process session state, in-process cache (MemoryCache, static dictionaries), background threads/`IHostedService` instances, open connections (they drain and reopen), and any static field state. Anything that survives must be externalized — Redis, a distributed cache, a database. If your app has expensive warm-up (loading an ML model, pre-populating a cache, JIT/Razor compilation), that cost repeats on every recycle unless you address it with Application Initialization.

**Prove it:** Create a dedicated pool, set its identity to a custom account, grant that account NTFS rights to the content folder, configure idle timeout and a recycle condition, then observe w3wp start, stop on idle, and recycle — and articulate what each event does to running requests and cached state.

---

## Level 4 — Bindings, Host Headers, and How a Request Is Routed

**Capability:** Define bindings as tuples, explain name-based virtual hosting, describe HTTP.sys's kernel-mode routing, and trace a request through the integrated pipeline naming which module/handler serves which kind of content.

**Concept cluster:** binding tuples (protocol, IP, port, host header); name-based virtual hosting; HTTP.sys kernel-mode termination and dispatch; the integrated pipeline as ordered events; modules vs. handlers; managed vs. native modules.

### Teaching

A **binding** is the four-tuple `(protocol, IP address, port, host header)` telling IIS which incoming connections belong to which site. No two active sites can share an identical tuple — but two sites *can* share the same IP and port as long as their host headers differ. That's the entire mechanism behind **name-based virtual hosting**: dozens of sites on one IP.

**HTTP.sys** is the real listener, not IIS. It's a Windows kernel-mode driver that: accepts TCP connections at registered IP:port pairs; reads the raw HTTP request line and headers including `Host:`; matches the parsed host against its internal routing table (the **URL namespace**, populated from bindings); queues the request to the correct pool's kernel-mode queue; and hands off to `w3wp.exe` once dequeued. Because this runs in the kernel, HTTP.sys can handle enormous connection volume without user-mode context switches per packet — and it also does kernel-mode response caching and keep-alive handling that benefits every site for free.

**Binding match priority**, most to least specific: (1) exact IP + exact port + exact host header, (2) `*` + exact port + exact host header, (3) exact IP + exact port + no host header (a per-IP wildcard), (4) `*` + exact port + no host header (a catch-all). If nothing matches, HTTP.sys returns **400 Bad Request** before the request even reaches IIS — the site never knows the request existed. This is a critical diagnostic distinction: a 400 on arrival means "no binding matched, check DNS/bindings"; a 404 means "binding matched fine, the resource wasn't found." An unassigned host-header binding (e.g., a leftover "Default Web Site" with a blank host name) becomes a catch-all that can silently swallow requests meant for named sites — always give every site in a multi-site setup an explicit host header, or disable the Default Web Site.

**The integrated pipeline** (IIS 7+) merges native and managed request processing into one unified ordered sequence — this replaced the old "Classic" mode where managed code only ran for requests explicitly mapped to ASP.NET, and you'll essentially never see Classic mode on a modern stack. The named stages, in order: BeginRequest → AuthenticateRequest → PostAuthenticateRequest → AuthorizeRequest → PostAuthorizeRequest → ResolveRequestCache (output cache short-circuits here if hit) → PostResolveRequestCache (URL Rewrite runs here) → MapRequestHandler (handler selection) → PostMapRequestHandler → AcquireRequestState → PreExecuteRequestHandler → **ExecuteRequestHandler** (the handler actually runs) → ReleaseRequestState → UpdateRequestCache → LogRequest → EndRequest. This order is fixed and non-configurable — you design around it, not against it. Even when a stage short-circuits (like an output-cache hit), cleanup stages (14–17) still run.

**Modules vs. handlers — the precise distinction:** a **module** subscribes to one or more pipeline events and does cross-cutting work (authentication, compression, logging, URL rewriting); many modules run per request; a module almost never writes the response body. A **handler** is selected exactly once, at MapRequestHandler, and is the single thing responsible for producing the response body. Static files get the **StaticFileModule/Handler**; ASP.NET Core requests get the **AspNetCoreModuleV2** handler (Level 6); the **Default Document Module** is a module (not a handler) that rewrites bare `/` to `/index.html` *before* handler selection, which is why the static file handler ends up serving your default page without ever seeing a bare `/`. Modules can be **native** (unmanaged C++, e.g. `StaticFileModule`, `UrlRewriteModule` — no CLR overhead) or **managed** (.NET, implementing `IHttpModule`, requiring the Integrated pipeline mode).

**Prove it:** Host two distinct sites on the same IP and port distinguished only by host header, verify each resolves correctly (including via `curl -H "Host: ..."`), then list the pipeline stages a request passes through and name which module/handler serves a static file versus a managed request.

---

## Level 5 — Modules, Handlers, and the Distributed Configuration Model

**Capability:** Work fluently with the config hierarchy, add/remove modules and handler mappings via `web.config` alone, understand locking and delegation, and verify configuration deltas with `appcmd`.

**Concept cluster:** applicationHost.config vs. per-app web.config and inheritance/locking; `<system.webServer>`; handler mapping selection; adding/removing/ordering modules; feature delegation (read-only vs. read/write); appcmd and configuration as diffable text.

### Teaching

IIS configuration is a strict hierarchy — think of it as a building lease. `applicationHost.config` (server root, at `%windir%\System32\inetsrv\config\`) is the owner's lease: it defines every site, pool, global module/handler registration, and — crucially — the delegation rules governing what tenants may change. Per-application `web.config` files are the tenant's interior decoration: customizable, but only within rooms the owner unlocked.

```
applicationHost.config (server root)
  └── (site root) web.config
        └── (app path) web.config
              └── (subdirectory) web.config
```

Each level **inherits** from its parent and may **override or extend**, subject to **locking**. The merge is section-by-section (a named block like `<system.webServer>/<handlers>`), not line-by-line. Collections inside a section (the handler list, the module list) default to `inheritInChildApplications="true"` — a child starts with the full parent list and can add to it. Whether it can *remove* a parent entry depends on whether that specific entry carries `lockItem="true"`.

**Locking mechanics:** every section has an `overrideModeDefault` (`Allow` or `Deny`) set in the schema (`%windir%\System32\inetsrv\config\schema\IIS_schema.xml`). A server admin can override this per-location with a `<location path="..." overrideMode="Deny">` block. This is **feature delegation** — the mechanism behind "you can't change that": the admin decides which sections app owners can touch (`Read/Write`) versus which are reserved (`Locked`/`Read Only`). Violate it and you get **HTTP 500.19** — a configuration error, with the detailed local error page naming the exact offending section and file.

**Modules vs. handlers, precisely, at the config level:** modules implement `IHttpModule` and hook pipeline events, running for *every* request that passes through their registered stage regardless of URL. Handlers are matched by a specific path-glob + verb combination at `MapRequestHandler`, and IIS scans the merged handler list top-to-bottom, picking the *first* match — so **order matters**, and a narrow pattern (like `*.report`) is safer than a broad one competing with existing entries.

The `<system.webServer>` section (in both applicationHost.config and web.config) is where nearly everything IIS-specific lives: `<modules>`, `<handlers>`, `<defaultDocument>`, `<staticContent>`, `<security>`, `<httpErrors>`, `<rewrite>`.

**`appcmd.exe`** (`%windir%\System32\inetsrv\appcmd.exe`) reads and writes the same config files the GUI touches, and — critically — `appcmd list config <path> /section:<name>` shows the **merged effective configuration**, i.e. what IIS will actually use at runtime, including everything inherited. This makes it more trustworthy than reading a single `web.config` in isolation when debugging routing.

**Practical example of adding a handler and removing a module**, entirely in `web.config`:

```xml
<system.webServer>
  <modules>
    <remove name="WebDAVModule" />
  </modules>
  <handlers>
    <add name="ReportHandler" path="*.report" verb="GET,HEAD"
         type="MyApp.ReportHandler, MyApp"
         resourceType="Unspecified" requireAccess="Script" />
  </handlers>
</system.webServer>
```

`resourceType="Unspecified"` means IIS does not pre-check that a file exists on disk before invoking the handler — necessary for programmatically generated routes. The `<remove>` only works if the target entry isn't `lockItem="true"` in `applicationHost.config`; if it is, you cannot remove it from an app-level config, full stop — that's the point of locking. `<clear />` wipes an entire inherited collection; it's occasionally necessary (ASP.NET Core's generated web.config uses it for handlers) but if used carelessly on `<modules>` you silently strip authentication, request filtering, and compression with no startup error — the site just behaves wrong.

**Prove it:** Using only `web.config` (no GUI), register a handler mapping and add/remove a module for one application, then demonstrate via `appcmd` before/after snapshots that the change is exactly the config delta you expected; explain how a locked section at the server level would have blocked it.

---

## Level 6 — Hosting ASP.NET Core: ANCM, In-Process vs. Out-of-Process

**Capability:** Publish an ASP.NET Core app, host it both in-process and out-of-process, confirm which process is actually serving requests, and reason about the tradeoffs.

**Concept cluster:** why ASP.NET Core doesn't run in the classic managed pipeline; ANCM as the native shim; in-process (Kestrel hosted inside w3wp) vs. out-of-process (IIS reverse-proxies to separate Kestrel); No Managed Code pool setting; Hosting Bundle; publish output and web.config wiring; forwarded headers and reverse-proxy concerns.

### Teaching

Classic ASP.NET loaded `aspnet_isapi.dll`, an ISAPI filter that bootstrapped the CLR directly into `w3wp.exe`; managed HttpModules/HttpHandlers ran in that same process with deep hooks into IIS internals (`System.Web`) — which is exactly why it could never be made cross-platform. ASP.NET Core deliberately severed that coupling: it runs on **Kestrel**, its own cross-platform HTTP server, and can run anywhere — Docker, Linux systemd, a console app. IIS is just one possible deployment surface, requiring a native shim to bridge the two different protocols at the boundary: the **ASP.NET Core Module (ANCM)**, a native Win32 DLL (`aspnetcorev2.dll`) installed by the **.NET Hosting Bundle** (distinct from the SDK — SDK alone will not register ANCM, and hosting without the bundle produces a 500.0 error).

Think of ANCM as an electrical adapter with two distinct modes:

**In-process hosting** (default since .NET Core 3.x): ANCM starts the .NET runtime *inside* `w3wp.exe` itself, using the **IISHttpServer** transport in place of Kestrel — so there is no network hop at all between IIS and your app. One process; maximum throughput. The Application Pool must be set to **No Managed Code**, meaning IIS itself does not try to load the legacy v2/v4 CLR (ANCM manages the modern runtime independently — letting both try would conflict).

**Out-of-process hosting:** ANCM launches a separate `dotnet.exe` process with Kestrel listening on an automatically-assigned loopback port, and forwards every request there, relaying the response back. Two processes; `w3wp.exe` is a thin forwarding shell. More isolation (a crash in your app kills only `dotnet.exe`, not the IIS worker) at the cost of a small latency hop. Pool is still No Managed Code.

The published `web.config` (generated by `dotnet publish`, not hand-authored) does the wiring:

```xml
<system.webServer>
  <handlers>
    <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
  </handlers>
  <aspNetCore processPath="dotnet" arguments=".\MyApp.dll"
              stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout"
              hostingModel="inprocess" />
</system.webServer>
```

`hostingModel` is the single attribute switching between the two models. `processPath` is `dotnet` for framework-dependent deploys, or the app's own `.exe` for self-contained ones. `inheritInChildApplications="false"` (wrapped in the `<location>` element) is essential boilerplate — without it, ANCM's handler cascades into nested child applications and breaks them with unrelated 500 errors.

**Forwarded headers:** in out-of-process mode (and in any topology where IIS truly proxies), the request Kestrel sees has IIS's loopback address as the client IP — not the real caller's. IIS carries the real values in `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`. Your app must call `app.UseForwardedHeaders(...)` early in the pipeline (before auth, before anything reading `Request.Scheme` or the remote IP) to recover them. In-process mode is less exposed to this because `HttpContext` is populated directly from native IIS request data — but it's still relevant if any further proxy sits upstream.

Publish output (`dotnet publish -c Release -o ...`) contains your app DLL and dependencies, the generated `web.config`, the exe (for self-contained/Windows-targeted builds), `appsettings.json`, and static content. Framework-dependent deploys rely on the runtime already being present via the Hosting Bundle; self-contained deploys bundle their own runtime.

**Prove it:** Publish one ASP.NET Core app and host it both in-process and out-of-process; confirm which process is actually serving requests in each mode (e.g. return the current process name/ID from the app); set the pool to No Managed Code; explain the performance/process-model/isolation tradeoffs you'd weigh when choosing.

---

## Level 7 — TLS, Certificates, SNI, and HTTPS the Right Way

**Capability:** Bind certificates with SNI so multiple TLS sites share one IP, enforce HTTPS with HSTS, validate the deployment externally, and execute zero-downtime certificate rotation.

**Concept cluster:** server certificates and the certificate store; HTTPS bindings and SNI; the certificate chain, trust, and common failures; Centralized Certificate Store for farms; HSTS and HTTP→HTTPS redirect; Schannel-controlled protocol/cipher configuration; certificate rotation without downtime. *(Exact protocol/cipher recommendations are time-sensitive — verify current guidance.)*

### Teaching

The handshake, layer by layer: (1) TCP handshake, accepted by HTTP.sys in kernel mode; (2) the client's TLS **ClientHello** carries the **SNI extension** — the target hostname, sent in plaintext, *before* encryption is established; (3) HTTP.sys reads SNI and matches it against the binding table to select a certificate; (4) HTTP.sys returns the certificate and negotiates a cipher suite; (5) key exchange derives session keys; (6) only now does encrypted HTTP traffic flow. IIS itself is a passenger for steps 1–5 — the heavy lifting is **HTTP.sys** (kernel mode) and **Schannel** (`schannel.dll`, Windows's TLS engine).

Before SNI existed, a server had to pick *one* certificate to present before knowing which hostname the client wanted — forcing either a single multi-SAN certificate or one IP per site. SNI solves this: the client whispers its destination name first, so the server can pick the right certificate per site, all on one IP.

**Certificate store locations:** server certificates with private keys live in **Local Machine \ Personal** (`Cert:\LocalMachine\My`) — this is where IIS looks. Intermediate CA certificates belong in **Local Machine \ Intermediate Certification Authorities**; root CAs the OS trusts live in **Local Machine \ Trusted Root Certification Authorities**. IIS assembles the full chain (leaf + intermediates) automatically from these stores when presenting to clients — if an intermediate isn't installed there, the chain served is incomplete. This is the single most common cause of "not trusted" errors that appear on some clients (mobile browsers especially) but not others (desktop browsers cache/fetch intermediates via AIA more aggressively).

**HTTPS binding tuple:** `{protocol: https, IP, port: 443, hostname}`. Checking **"Require Server Name Indication"** on the binding means HTTP.sys will only select this certificate when the client's SNI matches — safe for public sites today since all modern browsers send SNI. The live ground truth of what HTTP.sys will actually do is `netsh http show sslcert` — inspect this directly when something doesn't match IIS Manager's display.

**Schannel is the OS-level TLS knob**, not IIS. Protocol versions (TLS 1.0/1.1/1.2/1.3) and cipher suites are set in the registry (`HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL` and the cipher-suite-ordering policy path), and because it's OS-wide, disabling TLS 1.0 there disables it for *every* Windows process using Schannel — IIS, SQL Server, WinRM, everything. Tools like **IIS Crypto** write these keys for you via named policies rather than manual registry editing. **Changes require a service or server restart** to take effect — Schannel reads its config at boot / HTTP-service-restart, not live. Treat the specific ciphers/protocols to enable as something you verify against current authoritative sources (Mozilla SSL Config Generator, SSL Labs, NIST SP 800-52) rather than a fixed list — the safe set shifts as weaknesses are discovered.

**HSTS** (`Strict-Transport-Security` response header) tells the browser to never send plain HTTP to this origin again for `max-age` seconds — the browser rewrites `http://` to `https://` internally, before any network request leaves the client, defeating SSL-stripping and the exposed first-request problem a server-side redirect alone leaves open. Start with a short `max-age` (minutes) until confident, then ramp to a year; `includeSubDomains` extends the policy; `preload` (submission to browser-baked lists) is a serious, hard-to-reverse commitment — don't add it lightly, since a subsequently broken certificate becomes a hard, un-bypassable browser error for every visitor.

**Centralized Certificate Store (CCS)** solves per-node certificate management for farms: a UNC share holding PFX files named by hostname, which every node reads automatically instead of requiring per-node manual imports.

**Zero-downtime rotation procedure:** import the new cert into Local Machine\Personal → update the site's HTTPS binding to reference the new thumbprint → verify via `netsh http show sslcert` and a browser/SSL Labs check → *then* remove the old certificate. Order matters: bindings reference certificates by thumbprint, and HTTP.sys swaps to the new one for new connections while any already-negotiated TLS sessions continue on their already-derived keys — no need to stop IIS at all. Automate this loop where possible with an ACME client like `win-acme` for publicly-trusted certs.

**Prove it:** Bind a certificate to an HTTPS site using SNI so it coexists with another TLS site on the same IP, force HTTP→HTTPS redirect with HSTS, validate with an external TLS scanner and explain every finding, and describe your zero-downtime rotation procedure.

---

## Level 8 — Authentication, Authorization, and URL Rewrite

**Capability:** Configure and combine IIS authentication schemes, understand identity flow into the app, write authorization rules, and build a URL Rewrite ruleset distinguishing redirects from rewrites.

**Concept cluster:** authentication schemes (Anonymous, Basic, Windows/NTLM/Kerberos/Negotiate, client certificate mapping) and interaction with app-level auth; anonymous user identity vs. pool identity; authorization rules and IP/domain restrictions; URL Rewrite — inbound rules, regex, conditions, redirect vs. rewrite; outbound rewriting; canonical-host/HTTPS-enforcement/ARR reverse-proxy patterns.

### Teaching

Picture a lobby guard (authentication) and a receptionist who normalizes visitor names (URL Rewrite) — both are shared infrastructure sitting in front of every department (your app), doing cross-cutting work your code never has to.

**Authentication modules**, evaluated in a fixed internal order (not the order you list them), with **Anonymous always last** as the catch-all:

- **Anonymous Authentication** — any unauthenticated request is accepted under the anonymous identity, `IUSR` by default. If you need anonymous file reads to use the pool identity instead (e.g., pool runs as a managed account that owns the content), enable "Connect as Application Pool Identity."
- **Basic Authentication** — credentials sent Base64-encoded in the `Authorization` header — *trivially reversible*, so it must always ride over HTTPS.
- **Windows Authentication (Negotiate)** — the intranet workhorse. `Negotiate` tries **Kerberos** first (ticket-based, requires a correctly-registered SPN, supports delegation), falling back to **NTLM** (challenge-response, works without a domain controller on the request path, but *cannot* delegate credentials). List `Negotiate` before `NTLM` in config so Kerberos is attempted first.
- **Client Certificate Mapping** — the client's TLS certificate (Level 7) maps to a Windows account via AD or a local mapping table — the most friction-free machine-to-machine auth, no password prompts at all.

**How identity reaches the app:** classic ASP.NET sets `Thread.CurrentPrincipal`/`HttpContext.Current.User` directly. For ASP.NET Core, ANCM is the bridge — in-process, the Windows token is natively available to the CLR; out-of-process, it's forwarded via the `MS-ASPNETCORE-WINAUTHTOKEN` header. Either way you need `UseAuthentication()`/`UseAuthorization()` wired up and an `[Authorize]` attribute — without it, ASP.NET Core never even triggers the auth challenge and hands anonymous requests straight to your code. **A very common bug**: leaving Anonymous enabled alongside Windows Auth — IIS then never sends the `401` that would make the browser negotiate credentials, so every request is silently anonymous even though `IsAuthenticated` reads `true`.

**Authorization Rules** (`<authorization>`) run *after* authentication and are a blunt allow/deny instrument by user, role, verb, or IP — evaluated top-down, first match wins. **IP and Domain Restrictions** is a separate feature enforcing rules by client IP/reverse-DNS *before* authentication even runs — good for locking an admin endpoint to a management subnet.

**URL Rewrite** (a separately-installed module) evaluates every request against regex/wildcard patterns with three parts: **Match** (pattern against the URL, capturing groups → `{R:1}`, `{R:2}`), **Conditions** (server variables like `{HTTP_HOST}`, `{HTTPS}`, `{QUERY_STRING}` — captures → `{C:1}`, `{C:2}`), and **Action**. The action is the crux of the whole lesson:

- **Redirect** — sends the client an HTTP 3xx; the client makes a brand-new request; the address bar visibly changes. Use 301/308 (permanent) for canonical URL enforcement, 302/307 for temporary. **308 preserves the HTTP method** (important for POST endpoints — a 301 downgrades POST to GET on redirect, silently losing the body).
- **Rewrite** — silently substitutes the URL IIS continues processing internally; the client never knows; no extra round trip. Use for path normalization, legacy-URL mapping, and reverse-proxy forwarding.

Always set `stopProcessing="true"` on rules that fire a redirect or rewrite, otherwise later rules re-evaluate the *original* URL against a request that's already being redirected — confusing, and a common source of **redirect loops** (the classic bug: an HTTPS-enforcement rule without a condition excluding already-HTTPS requests fires on its own redirect target forever). **Outbound rules** operate on the *response* (headers/body) rather than the request — useful for fixing up absolute URLs a proxied backend emits, but they force full response buffering, so never use them on streaming endpoints (SSE, chunked transfer) — exclude those via a `preCondition`.

**The Kerberos double-hop trap:** your app authenticates the user fine via Windows Auth, but when it tries to call a *second* backend (SQL Server, another service) using that identity, it fails. The DC issues a Kerberos ticket scoped to the IIS SPN; forwarding that identity to a second hop requires a fresh ticket for the second service's SPN, which by design cannot be reused — IIS alone cannot grant this. Fix via **Constrained Delegation (KCD)** configured in AD (recommended — scoped to specific target SPNs), Resource-Based Constrained Delegation (configured on the *target* side), or — simplest and most common — avoid impersonation entirely and connect to the backend as a dedicated service account, passing only the username for display/audit.

**Prove it:** Configure Windows Authentication on an intranet app and confirm the authenticated principal flows to the app (e.g., a `/whoami` endpoint), then author a URL Rewrite ruleset that canonicalizes the host and path and redirects legacy URLs; explain precisely when a request is redirected versus rewritten, and the Kerberos delegation pitfall.

---

## Level 9 — Logging, Diagnostics, and Failed Request Tracing

**Capability:** Read W3C logs and substatus codes diagnostically, write targeted Failed Request Tracing rules, capture ANCM startup diagnostics, and produce an evidence-based root cause.

**Concept cluster:** W3C access logs (fields, rotation, forensics); HTTP.sys logging vs. IIS logging; status/substatus code families; Failed Request Tracing (FRET/FREB) rules; ETW/Event Log signals; ANCM stdout and diagnostic logs; correlating IIS and application logs.

### Teaching

Think of IIS as an airport with sequential checkpoints. Without logging you only know "someone didn't board." Each diagnostic layer answers a progressively sharper question: **W3C access logs** say a request arrived and what happened to it; **status/substatus codes** say roughly which gate rejected it; **Failed Request Tracing** says exactly which module, at what millisecond offset, and why; **ANCM stdout/debug logs** say what the ASP.NET Core process itself saw at startup; **application logs** say what happened inside your code.

**W3C access logs** write one line per completed request under `%SystemDrive%\inetpub\logs\LogFiles\W3SVC<site-id>\`, one directory per site — a very common mistake is grepping the wrong site's directory on a multi-site server. Beyond the defaults (date, time, client IP, method, URI stem/query, status, substatus, time-taken), enable `cs(User-Agent)`, `cs(Referer)`, `cs(Host)` (critical on multi-site servers), `cs-username`, and body-size fields for real forensics. Logs default to **UTC** — a frequent correlation bug is comparing them against local-time Event Viewer entries or app logs without accounting for the offset. Logging is buffered by default (flush manually with `netsh http flush logbuffer` if you need to guarantee capture before a crash). Rotation is time- or size-based; IIS never deletes old logs itself — that's on you.

**Status vs. substatus:** the substatus is IIS's own addition and is never sent to the client — it only appears in logs and local error pages. Key families to have memorized:

- **401.x** (auth failure): 401.1 credentials rejected; 401.2 logon type/negotiation failed; 401.3 NTFS ACL denies the *authenticated* user (check `cs-username` — an anonymous request denied here means grant `IUSR`, not some other account); 401.4/401.5 rejected by a filter/ISAPI app.
- **403.x** (forbidden): 403.4 SSL required; 403.6 IP rejected; 403.14 directory listing denied; 403.18 wrong app pool.
- **500.x** (server error): 500.19 is the config-error trap — always means `web.config` is malformed or references a locked/unrecognized section (e.g., a `<rewrite>` section when the URL Rewrite module isn't installed at all — IIS then treats the whole section as unknown and locked). **500.30–500.38 are the ANCM family** — each pinpoints a distinct ASP.NET Core startup failure stage (500.30 in-process start failure, 500.33 handler load failure, 500.37 startup timeout, 500.38 app DLL not found, etc.) — seeing any of these means go straight to ANCM diagnostics.

**Failed Request Tracing (FRET/FREB)** is IIS's most powerful and most underused tool. A rule defines a URL pattern, a status-code condition, and which pipeline providers to capture. Crucially, FRET evaluates every matching request but only *writes* the trace file if the status condition is met — so you can safely leave a `500` rule enabled on production with negligible overhead, since only actual failures cost disk I/O. The output is a timestamped XML trace of every pipeline event the request touched; look specifically for the `MODULE_SET_RESPONSE_ERROR_STATUS` event — it names the exact module that set the error and why. Always cap the max file count (50–100) to avoid silently filling the disk if you forget to disable a broad rule.

**ANCM diagnostics** for ASP.NET Core startup failures: enable `stdoutLogEnabled="true"` with a `stdoutLogFile` path — but the `logs\` directory must already exist and the pool identity must have write access, since **ANCM will not create the directory itself** and silently produces nothing if it's missing. For deeper insight into what ANCM itself did (not your app), the `debugLevel`/`debugFile` handlerSettings attributes write a verbose trace of process-launch and port-handshake steps — invaluable for a 500.37 timeout where you're not even sure the process launched. **Always disable both after capturing what you need** — they cost meaningful I/O and can fill disks in a crash loop.

**Correlating logs across layers** requires a shared identifier — a custom correlation-ID response header your app emits, logged as a custom IIS field, or (loosely) timestamp matching accounting for the `time-taken` window and UTC offset.

**The diagnostic discipline**: read the IIS log first (status/substatus/time-taken tell you if IIS rejected it before the app ran, or the app hung), then the Event Log (pool crashes, ANCM startup events), then enable FRET only if still unclear, then ANCM stdout if 500.3x. Write a one-paragraph root-cause statement *before* changing anything: "At [time], a [method] request to [URL] returned [status.substatus]. FRET shows [module] set the error at [elapsed ms] because [reason]. Root cause: [X]. Fix: [Y]."

**Prove it:** Reproduce a failing request, use status/substatus plus a targeted FRET rule to pinpoint exactly which pipeline stage or module caused it; for an ASP.NET Core app, capture and read ANCM startup diagnostics; produce a written root-cause from the evidence.

---

## Level 10 — Performance, Hardening, and Production Architecture

**Capability:** Tune caching/compression, right-size pools, layer DoS defenses, harden attack surface, and deploy a reproducible, source-controlled configuration to a web farm.

**Concept cluster:** output and kernel (HTTP.sys) caching, static vs. dynamic compression, connection/keep-alive tuning; pool sizing, web gardens, when concurrency helps or hurts; request limits, timeouts, Dynamic IP Restriction/request filtering as DoS defenses; attack-surface reduction (unused modules, server-header suppression, least-privilege identities, locked config); web farms with shared configuration and ARR; a defensible, source-controlled hardening baseline. *(Keep specific limits/thresholds qualitative — verify against current docs and your workload.)*

### Teaching

Every knob in this level should be justifiable in exactly one word: **performance**, **availability**, or **security**. If you can't say which, don't touch it.

**Caching has two layers you must keep straight.** HTTP.sys **kernel-mode caching** serves eligible responses entirely from kernel space, bypassing `w3wp.exe` entirely — substantial throughput gains for static/rarely-changing content, but eligibility rules exclude authenticated responses and (by default) requests with query strings. The **output cache** (user-mode, inside the IIS pipeline) caches the *result of executing a handler* — appropriate for dynamic content stable for a short window (a DB-backed page refreshing every 30 seconds). Target the right layer: large static binaries → kernel cache; short-lived dynamic API responses → output cache; anything that must never be stale → bypass both and set `Cache-Control: no-store` in the app.

**Compression** comes in two flavors with opposite cost profiles. **Static compression** runs once per file and caches the compressed copy — CPU cost paid once, savings permanent. **Dynamic compression** re-compresses on every response — a CPU-for-bandwidth trade that is *favorable* on CPU-underloaded servers sending large payloads, and actively *harmful* on CPU-saturated servers under load (a classic hardening pitfall: enabling dynamic compression blind, without measuring CPU headroom first, makes response times worse not better). Limit dynamic compression to MIME types that actually benefit (`application/json`, `text/html`) and exclude already-compressed types (`image/*`, `video/*`).

**Pool sizing and web gardens:** a **web garden** (`maxWorkerProcesses > 1`) runs multiple worker processes for one pool. This is **incompatible with in-process ASP.NET Core hosting** — IIS will start multiple `w3wp.exe` instances but only one actually hosts Kestrel/IISHttpServer, so requests routed to the others fail with 502/503, silently. Out-of-process web gardens just create multiple redundant proxies to the same Kestrel — overhead with no benefit. The correct lever for modern .NET is almost always: **one pool, one worker process**, adequate cores, Kestrel/async managing its own concurrency. If you need horizontal scale, add farm nodes, not processes within a pool.

**Request Filtering and Dynamic IP Restriction** are the cheapest possible defenses because they run *before* any handler executes — no application code runs at all. Request Filtering blocks unneeded verbs (deny TRACE), oversized URLs/query strings/bodies, disallowed extensions (`.config`, `.cs`, `.bak`, `.sql`, `.log`), and dangerous sequences. Set limits from *observed* traffic (check `cs-bytes`/`cs-uri-stem` in your logs first) rather than round numbers — a classic post-deploy outage is capping `maxAllowedContentLength` at 1MB and then discovering legitimate 5MB profile-photo uploads. **Dynamic IP Restriction** watches per-IP request rates and temporarily blocks abusive sources — not a WAF replacement, but built-in and free, stopping the crudest enumeration/brute-force patterns at the edge.

**Attack-surface reduction:** every loaded module is both executable code in the pipeline (a vulnerability surface) and, via response headers, a fingerprint. Remove modules you don't use — WebDAV, CGI, ISAPI extensions, Server Side Includes, unused auth providers — but do this **one at a time with regression testing between each removal**, since a module can have a silent dependency (e.g., Windows Auth used by just one admin health-check endpoint) that breaks invisibly if pulled without checking. Suppress the `Server: Microsoft-IIS/x.x` header (`removeServerHeader`, IIS 10+ only — verify version support before relying on it), and `X-Powered-By`/`X-AspNet-Version` — free removals of an attacker's free billboard.

**Least-privilege pool identity**, ranked worst to best: `LocalSystem` (never), `NetworkService`/`LocalService` (rarely correct, shared blast radius across pools), `ApplicationPoolIdentity` (the correct default — no inherent rights beyond what's explicitly granted), or a dedicated gMSA when genuine network-identity needs exist (Kerberos delegation, Windows-auth SQL). Grant read-only on content, write *only* on the specific subfolders the app writes to (logs, uploads) — never modify rights on the whole site root.

**Web farms and shared configuration:** **Shared Configuration** exports `applicationHost.config` to a UNC share that every farm node reads, so a change on one node propagates everywhere — but the encryption key for secure config sections must be identical across all nodes, or a re-imaged node silently fails to decrypt shared config and drifts. **Application Request Routing (ARR)** turns an IIS instance into a reverse proxy/load balancer with health probing and optional session affinity (prefer stateless apps over affinity where possible). Content itself (binaries, static assets) must also stay identical across nodes — via a UNC share, DFSR replication, or a CI/CD deploy pipeline; shared config alone does not solve this.

**Configuration as text, the end goal of this entire ladder:** everything above lives in XML — `applicationHost.config` at the machine level, `web.config` per application. A production deployment should be captured as a repeatable PowerShell script (using `WebAdministration`/`IISAdministration` modules) that can take a bare Windows Server with IIS installed and reproduce pools, bindings, modules, security settings, compression, and caching with zero manual GUI steps — checked into source control, redeployable identically to a second node. Never commit raw `applicationHost.config` to a shared/public repo unredacted — it can contain hashed/encrypted credentials; use the config export wizard's encryption and store the key in a secrets vault.

**Prove it:** Take a working app and produce a documented production baseline: enable appropriate caching/compression, set request-filtering and rate limits, strip unused modules and identifying headers, enforce least-privilege pool identity, and capture the entire configuration as text redeployable identically to a second farm node — defending each choice as performance, availability, or security.

---

## Glossary

**ANCM (ASP.NET Core Module)** — Native IIS module (`aspnetcorev2.dll`) bridging IIS's pipeline to an ASP.NET Core app. Installed via the Hosting Bundle.

**ANCM stdout Log** — File where ANCM writes the hosted process's stdout before the app is fully started; the fastest way to see unhandled startup exceptions.

**Anonymous Authentication** — Accepts unauthenticated requests under the anonymous user identity (`IUSR` by default). Enabled by default.

**appcmd** — CLI admin tool at `%windir%\system32\inetsrv\appcmd.exe`; reads/writes the same config as the GUI and reports merged effective config.

**Application** — Unit within a Site mapping a URL path prefix to a physical directory, running in one designated Application Pool. Has its own config root.

**Application Pool** — Isolated container running one or more applications inside one or more Worker Processes; the primary fault/security isolation unit.

**ApplicationPoolIdentity** — Auto-created virtual account per pool (`IIS AppPool\<PoolName>`), minimal privilege, no password to manage. The correct default.

**Application Request Routing (ARR)** — IIS extension providing HTTP load balancing, health monitoring, and reverse-proxy across a farm; typically paired with URL Rewrite.

**applicationHost.config** — Master IIS config file at `%windir%\system32\inetsrv\config\`. Defines all sites, pools, and delegation rules.

**Authorization Rules** — `<authorization>` access-control entries allowing/denying by user/role, evaluated top-to-bottom, first match wins.

**Basic Authentication** — Base64-encoded credentials in the `Authorization` header; must be paired with HTTPS.

**Binding** — `(protocol, IP, port, host header)` tuple telling IIS which incoming connections belong to a site.

**Centralized Certificate Store (CCS)** — Shared UNC folder of certificates for farms; IIS matches hostname to filename automatically.

**Certificate Rotation** — Replacing an expiring/compromised cert without downtime: import new → rebind by thumbprint → verify → remove old.

**Certificate Store** — Windows repository for X.509 certs; IIS references **Local Machine\Personal** by thumbprint.

**Cipher Suite** — Named TLS algorithm bundle; ordering/enablement controlled at the Schannel/OS level, not in IIS.

**Client Certificate Mapping** — Client presents an X.509 cert in the TLS handshake; IIS maps it to a Windows account.

**Configuration Inheritance** — Settings merge from applicationHost.config down through site/app/subdirectory web.config, child overriding parent unless locked.

**Dynamic Compression** — Per-request response compression for non-precompressible content; CPU cost per request.

**Dynamic IP Restriction** — Auto-blocks/challenges IPs exceeding configured request-rate thresholds.

**Failed Request Tracing (FRT/FREB)** — Records a full XML pipeline event trace for requests matching configured criteria (status, time, severity).

**Feature Delegation** — Mechanism deciding which web.config sections app owners may override (`Locked`/`Read Only`/`Read/Write`).

**Forwarded Headers** — `X-Forwarded-For`/`-Proto`/`-Host`, carrying real client IP/scheme/host through a reverse proxy; consumed via `UseForwardedHeaders()`.

**Handler Mapping** — Rule mapping a URL pattern/extension to a specific handler (managed, FastCGI, CGI, static file).

**Host Header** — The `Host:` request header; used by HTTP.sys to route among sites sharing an IP/port.

**Hosting Bundle** — Installer providing both .NET Runtime and ANCM in one step; required for IIS hosting (SDK alone is insufficient).

**HSTS** — `Strict-Transport-Security` header instructing browsers to use HTTPS exclusively for a duration.

**HTTP.sys** — Kernel-mode HTTP listener handling raw connections, TLS offload, HTTP parsing, and kernel-mode caching beneath IIS.

**HTTP Status and Substatus Codes** — IIS's secondary numeric field narrowing the cause of a status (e.g., 404.7 = extension denied by request filtering).

**IIS (Internet Information Services)** — Microsoft's built-in Windows web server platform.

**IIS Manager (inetmgr)** — GUI MMC snap-in for administering IIS; writes to applicationHost.config/web.config.

**Idle Timeout** — Pool setting shutting down the worker after N minutes of no requests (default ~20); causes cold-start on next request.

**In-Process Hosting** — ASP.NET Core hosting model where the app runs inside `w3wp.exe` via ANCM/IISHttpServer; no loopback hop.

**Inbound Rule (URL Rewrite)** — Rule inspecting the incoming request URL/headers/variables; can rewrite, redirect, or stop the request.

**Integrated Pipeline** — IIS 7+ architecture merging native and managed request processing into one unified ordered pipeline.

**Kerberos / NTLM / Negotiate** — Windows auth protocols; Negotiate tries Kerberos (ticket-based, supports delegation, needs SPN) first, falls back to NTLM (no delegation).

**Kerberos Double-Hop** — The scenario where a second authenticated hop needs delegation; requires explicit Constrained/Resource-Based Delegation config.

**Kernel-Mode Caching** — HTTP.sys feature storing eligible responses in kernel memory, served without entering user-mode IIS.

**Kestrel** — Cross-platform in-process HTTP server built into ASP.NET Core; replaced by IISHttpServer in in-process hosting.

**Least-Privilege Hardening** — Running IIS components with minimum needed Windows permissions: ApplicationPoolIdentity, read-only content ACLs, no unused modules.

**Managed Module** — .NET module (`IHttpModule`) running in the Integrated Pipeline with full ASP.NET lifecycle access.

**Module** — Pluggable pipeline component handling a cross-cutting concern for every request in scope.

**Native Module** — Unmanaged C/C++ pipeline module; higher performance, no CLR overhead.

**No Managed Code** — Pool CLR setting telling IIS not to load any CLR; required for ASP.NET Core pools (ANCM manages its own runtime).

**Out-of-Process Hosting** — ASP.NET Core model where the app runs in a separate `dotnet.exe`, with ANCM reverse-proxying to it over loopback.

**Outbound Rule (URL Rewrite)** — Rule modifying the HTTP response (body/`Location` header); requires buffering, incompatible with streaming.

**Output Caching** — IIS feature storing a full handler-generated response (user-mode or kernel) keyed by URL/query/headers/vary.

**Overlapped Recycle** — Default recycle mode: new worker starts and is ready before the old one is terminated, for near-zero-downtime recycling.

**Pool Recycling** — Periodic/triggered replacement of a pool's worker process; clears in-memory state, resets handles/leaks.

**Redirect vs Rewrite** — Redirect sends a 3xx to the client (address bar changes, new request); Rewrite silently substitutes the URL IIS processes internally (transparent).

**Request Filtering** — Blocks malformed/oversized/disallowed requests before any handler runs (URL length, verbs, extensions, body size).

**Reverse Proxy** — A server (IIS via ARR/URL Rewrite) forwarding client requests to back-end servers and relaying responses.

**Schannel** — Windows TLS implementation; all HTTPS handshakes and cipher/protocol negotiation happen here, governed OS-wide, not per-IIS-site.

**Section Locking** — `allowOverride="false"` (or schema default `Deny`) preventing child web.config from overriding a section; produces 500.19 if violated.

**Server Certificate** — X.509 cert bound to an HTTPS binding, presented during the TLS handshake; referenced by thumbprint.

**Server Name Indication (SNI)** — TLS extension carrying the target hostname in plaintext during ClientHello, enabling per-hostname certificate selection on one IP.

**Site** — Top-level IIS container grouping Applications, associated with one or more Bindings.

**system.webServer** — XML section group (in both config files) holding all IIS-specific settings: modules, handlers, rewrite, security, compression.

**TLS / HTTPS Binding** — A binding using `https`, associating IP/port/hostname with a certificate thumbprint, registered with HTTP.sys.

**URL Rewrite** — Extension module evaluating request URLs/variables against patterns to rewrite, redirect, set headers, or abort.

**Virtual Directory** — Name-to-physical-path alias within an Application; no own pool, no own config boundary.

**W3C Logging** — Default IIS access log format: one line per request with fields like status, substatus, time-taken, bytes.

**Web Farm / Shared Configuration** — Multiple IIS servers behind a load balancer sharing one applicationHost.config via a UNC path.

**Web Garden** — Pool configuration with multiple worker processes for the same pool; breaks in-process ASP.NET Core and in-memory state assumptions.

**web.config** — Per-application XML file overriding/extending inherited IIS (and, for classic ASP.NET, `system.web`) configuration.

**Windows Authentication** — Kerberos/NTLM-based auth using Windows domain/local accounts without a credential prompt on intranet clients.

**Worker Process (w3wp.exe)** — User-mode executable hosting one or more applications for a pool and executing the IIS pipeline; runs under the pool identity.

---

*Verify version-specific defaults, exact limits, registry paths, and current cipher/protocol recommendations against up-to-date Microsoft IIS documentation — this guide teaches the durable architecture, which changes far more slowly than the specific numbers.*
