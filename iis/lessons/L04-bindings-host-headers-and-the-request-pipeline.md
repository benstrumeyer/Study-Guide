# Bindings, Host Headers, and How a Request Is Routed
> **The request's journey**: From the moment a browser sends a TCP packet to the moment your code runs, IIS makes a series of precise routing decisions — understanding them lets you host many sites on shared infrastructure and diagnose failures from first principles.

**Tier:** Novice  ·  **Lesson handle:** Host two distinct sites on the same IP and port distinguished only by host header, verify each resolves correctly, then list the pipeline events a request passes through and name which module/handler is responsible for serving a static file versus a managed request.

---

## Intuition

Picture a physical mail sorting facility. Every piece of mail that arrives gets inspected against three pieces of information: the building address (IP), the dock number (port), and the company name on the label (host header). The dock workers — HTTP.sys — receive every parcel that arrives at the building. They read the label and sort each parcel into the correct internal mailbox. Your IIS sites are those mailboxes. The parcels never reach the wrong one, even though they all arrive at the same physical building.

Now, inside each mailbox, there is a processing line — the **request pipeline**. The parcel is handed off from station to station: first a security checkpoint, then a caching check, then a dispatcher who decides whether the parcel needs a machine handler (static file) or a human handler (your application code). Each station is a **module** or a **handler**. The order is fixed and predictable. Knowing the line lets you intercept at exactly the right point.

This model — kernel-level sorting followed by an ordered pipeline of modules — is the backbone of every IIS feature you will configure from here on: authentication, URL rewrite, and custom middleware all plug into exactly this pipeline.

---

## What's Actually Happening

### The Binding Tuple

Every IIS site has one or more **bindings**. A binding is a four-part tuple:

```
(protocol, IP address, port, host header)
```

Example:

```
http  *  80  api.example.com
http  *  80  admin.example.com
https  *  443  api.example.com
```

- **Protocol** is almost always `http` or `https`, though IIS also supports `net.tcp`, `net.pipe`, and other bindings for WCF scenarios.
- **IP address** is either a specific IPv4/IPv6 address or `*` (all unassigned). Most production servers use `*` unless a site needs to be pinned to one NIC.
- **Port** is the TCP port; 80 for HTTP and 443 for HTTPS are standard. Nothing stops you from using 8080, 4433, or any other port.
- **Host header** (sometimes called the "host name" in IIS Manager) is optional but critical for name-based virtual hosting. When supplied, IIS only routes requests to this site when the HTTP `Host:` header in the incoming request matches this value. When omitted, this binding acts as a wildcard and catches any host header that does not match a more specific binding.

No two active sites can share an identical four-part tuple. That is the only uniqueness constraint. Two sites can share the same IP and port as long as their host headers differ — that is the entire basis of name-based virtual hosting.

### HTTP.sys: The Kernel-Mode Listener

When IIS starts, it does not open TCP sockets itself. Instead, it registers each binding with **HTTP.sys**, a kernel-mode driver that ships with Windows. HTTP.sys owns the TCP port and performs the first layer of routing.

What HTTP.sys does, precisely:

1. Accepts TCP connections at registered IP:port pairs.
2. Reads and parses the HTTP/1.1 request line and headers (including the `Host:` header).
3. Matches the parsed host against its routing table (called the **URL namespace**). Each registered binding corresponds to a namespace entry.
4. Queues the request into the correct kernel-mode request queue associated with the target site's application pool worker process.
5. The worker process (w3wp.exe) dequeues the request and hands it into the managed pipeline.

Because HTTP.sys operates in kernel mode, it can serve hundreds of thousands of simultaneous connections without a user-mode context switch per packet. It also handles connection keep-alive, request buffering, and kernel-mode response caching — things that benefit every site without any per-site configuration.

The practical consequence: if HTTP.sys has not registered a binding for a given IP:port combination, no connection will ever reach IIS. This is why "you must run IIS or use `netsh http add urlacl` to register the prefix" is a common stumbling block for developers running self-hosted Kestrel on port 80.

### Name-Based Virtual Hosting: How Two Sites Share One IP

The `Host:` HTTP header was introduced in HTTP/1.1 and is now universally sent by every client. Its value is the hostname the client intended to reach — the thing the user typed or clicked. HTTP.sys reads this header and uses it to discriminate between sites that share the same IP:port.

Routing priority order when HTTP.sys matches a binding:

1. Exact IP + exact port + exact host header (most specific)
2. `*` (all IPs) + exact port + exact host header
3. Exact IP + exact port + no host header (wildcard catch-all for that IP)
4. `*` + exact port + no host header (catch-all for anything on that port)

If no binding matches, HTTP.sys returns a 400 Bad Request before the request ever enters IIS. The site is never aware the request existed.

This means you can confidently host `api.example.com` and `admin.example.com` on the same server, same IP, same port — as long as DNS resolves both names to that IP and each site has the appropriate host header in its binding.

### The IIS Integrated Request Pipeline

Once HTTP.sys has queued a request and the worker process (w3wp.exe) picks it up, the request enters the **integrated pipeline** — IIS's ordered series of event stages. "Integrated" refers to the fact that both native IIS modules and managed ASP.NET modules participate in the same unified pipeline rather than running in separate phases (the old "classic mode" kept them separate; you will essentially never encounter classic mode on a modern stack).

The pipeline stages, in order:

| Stage | Name | What typically happens here |
|---|---|---|
| 1 | BeginRequest | Logging setup, custom first-touch modules |
| 2 | AuthenticateRequest | Windows auth, basic auth, anonymous auth modules run |
| 3 | PostAuthenticateRequest | Auth token established, identity available |
| 4 | AuthorizeRequest | Authorization rules checked (URL auth, IP restrictions) |
| 5 | PostAuthorizeRequest | Authorization confirmed |
| 6 | ResolveRequestCache | Output cache checked; if hit, response served and pipeline short-circuits |
| 7 | PostResolveRequestCache | URL Rewrite module runs here — URL is locked in |
| 8 | MapRequestHandler | IIS matches the URL extension/path to a handler |
| 9 | PostMapRequestHandler | Handler selected, modules may inspect it |
| 10 | AcquireRequestState | Session state loaded |
| 11 | PostAcquireRequestState | — |
| 12 | PreExecuteRequestHandler | Last chance for modules before handler runs |
| 13 | ExecuteRequestHandler | **The handler runs** — this is where your code or static file serving happens |
| 14 | ReleaseRequestState | Session state written back |
| 15 | UpdateRequestCache | Output cache updated if applicable |
| 16 | LogRequest | W3C/ETW logging |
| 17 | EndRequest | Response finalized, connection management |

Each stage fires in sequence. A module can handle a stage and optionally short-circuit the remaining stages (for example, the output cache short-circuits at stage 6 if a cached response exists, jumping straight to EndRequest). Nothing in stages 14–17 is skipped even when short-circuiting — IIS guarantees cleanup.

### Modules vs. Handlers: The Distinction That Matters

These two terms are often confused. The distinction is precise:

- A **module** subscribes to one or more pipeline events and does cross-cutting work: authentication, logging, compression, URL rewriting. A module almost never writes the response body. There can be many modules active in a single pipeline pass.
- A **handler** is selected once, at stage 8 (MapRequestHandler), and is responsible for producing the actual response body. Only one handler runs per request.

**Static file handler** (`StaticFileModule` / `StaticFile`): When the URL maps to a file on disk with a recognized extension (or no extension that triggers anything else), the Static File Handler opens the file and streams it into the response. It sets `Content-Type` based on the MIME type table. No managed code involved. Fast path.

**ASP.NET Core Module (ANCM)**: When the URL matches an ASP.NET Core application, the ANCM handler takes over. In in-process mode it calls directly into the .NET runtime hosted inside w3wp.exe. In out-of-process mode it proxies to a separate Kestrel process. This is covered in depth in L06.

**Default Document Module**: Not a handler. A module that runs early and rewrites the URL from `/` to `/index.html` (or your configured default document) before the handler is selected. This is why `StaticFileHandler` ends up serving the default document — it never sees a bare `/`.

**Directory Browsing Handler**: If enabled, serves an HTML directory listing for requests to a directory path with no matching default document. Disabled by default for security.

A common troubleshooting mistake is trying to diagnose handler behavior by looking at module configuration and vice versa. Keeping the module/handler distinction crisp saves real time.

---

## The Workflow (Copy This)

**Goal:** Host two sites — `site-alpha.local` and `site-bravo.local` — on the same machine, same IP, same port (80), distinguished only by host header. Verify each serves its own content.

**Prerequisites:** IIS installed with the Management Console, two content directories ready, local administrator rights.

---

**Step 1 — Create content directories**

Create two folders with distinct placeholder pages:

```
C:\inetpub\site-alpha\   →  index.html containing "Hello from Alpha"
C:\inetpub\site-bravo\   →  index.html containing "Hello from Bravo"
```

Each directory needs an `index.html` so IIS's Default Document module has something to serve.

---

**Step 2 — Create the first site in IIS Manager**

1. Open IIS Manager (`inetmgr`).
2. In the Connections pane, right-click **Sites** → **Add Website**.
3. Fill in:
   - **Site name:** `site-alpha`
   - **Physical path:** `C:\inetpub\site-alpha`
   - **Binding type:** `http`
   - **IP address:** `All Unassigned` (the `*` wildcard)
   - **Port:** `80`
   - **Host name:** `site-alpha.local`
4. Click **OK**.

IIS creates the site, creates a new application pool named `site-alpha` by default, and registers the binding `http * 80 site-alpha.local` with HTTP.sys.

---

**Step 3 — Create the second site**

Repeat the process:

1. Right-click **Sites** → **Add Website**.
2. Fill in:
   - **Site name:** `site-bravo`
   - **Physical path:** `C:\inetpub\site-bravo`
   - **Binding type:** `http`
   - **IP address:** `All Unassigned`
   - **Port:** `80`
   - **Host name:** `site-bravo.local`
3. Click **OK**.

At this point you have two sites, both listening on `* 80`, distinguished only by host header. Neither conflicts with the other because the host header differs.

---

**Step 4 — Add hosts file entries (local dev only)**

Since `site-alpha.local` and `site-bravo.local` are not real DNS names, tell your machine to resolve them to localhost. Open `C:\Windows\System32\drivers\etc\hosts` as administrator and add:

```
127.0.0.1   site-alpha.local
127.0.0.1   site-bravo.local
```

Save the file. On a real server with real DNS, you would skip this step — DNS would already point both names to your server's IP.

---

**Step 5 — Verify in a browser**

Navigate to:
- `http://site-alpha.local/` — you should see "Hello from Alpha"
- `http://site-bravo.local/` — you should see "Hello from Bravo"

If both resolve correctly, HTTP.sys is routing by host header exactly as expected.

---

**Step 6 — Verify with curl (optional but illuminating)**

```powershell
# Correct host header → Alpha's content
curl -H "Host: site-alpha.local" http://127.0.0.1/

# Correct host header → Bravo's content
curl -H "Host: site-bravo.local" http://127.0.0.1/

# Wrong or missing host header → IIS returns 400 Bad Request
# (because no binding matches a missing host header when all sites specify one)
curl http://127.0.0.1/
```

The `curl` test makes the mechanism concrete: the same IP:port returns completely different content based solely on what you put in the `Host:` header. This is name-based virtual hosting in its clearest form.

---

**Step 7 — Inspect the pipeline via Failed Request Tracing (optional preview)**

You will cover FREB in depth in L09, but a quick preview reinforces the pipeline:

1. In IIS Manager, select `site-alpha` → **Failed Request Tracing Rules** → **Add**.
2. Trace all requests with status 200, verbosity **Verbose**.
3. Make a request to `http://site-alpha.local/`.
4. Open the resulting XML log in the browser (it has an XSLT stylesheet).
5. Observe the pipeline events listed in order: `AUTH_START`, `AUTHORIZE_START`, `RESOLVE_REQUEST_CACHE`, `MAP_REQUEST_HANDLER`, `EXECUTE_REQUEST_HANDLER` (where `StaticFileModule` runs), and so on.

The trace makes abstract pipeline stages concrete and timestamped. Remember to disable the tracing rule after this exercise — verbose tracing on every request is expensive.

---

## Produce the Artifact

Below is the binding configuration expressed as the relevant `applicationHost.config` XML fragment and a matching hosts file. Use this as your reference template.

**`applicationHost.config` — sites section (excerpt)**

```xml
<sites>
  <site name="site-alpha" id="2">
    <application path="/">
      <virtualDirectory path="/" physicalPath="C:\inetpub\site-alpha" />
    </application>
    <bindings>
      <binding protocol="http"
               bindingInformation="*:80:site-alpha.local" />
    </bindings>
  </site>

  <site name="site-bravo" id="3">
    <application path="/">
      <virtualDirectory path="/" physicalPath="C:\inetpub\site-bravo" />
    </application>
    <bindings>
      <binding protocol="http"
               bindingInformation="*:80:site-bravo.local" />
    </bindings>
  </site>
</sites>
```

The `bindingInformation` attribute encodes the binding tuple as `IP:port:hostHeader`. The `*` means all unassigned IPs.

**`hosts` file entries (dev machine)**

```
127.0.0.1   site-alpha.local
127.0.0.1   site-bravo.local
```

**Pipeline stage map (fill in for your own reference)**

| Stage | Module/Handler responsible | What it does for a static `.html` request |
|---|---|---|
| BeginRequest | — (no module for basic requests) | — |
| AuthenticateRequest | `AnonymousAuthenticationModule` | Sets identity to IUSR (anonymous) |
| AuthorizeRequest | `UrlAuthorizationModule` | Checks `<authorization>` rules |
| ResolveRequestCache | `OutputCacheModule` | Checks if response is cached |
| PostResolveRequestCache | `UrlRewriteModule` (if installed) | Rewrites URL if rules match |
| MapRequestHandler | IIS handler mapping | Selects `StaticFileHandler` for `.html` |
| ExecuteRequestHandler | `StaticFileModule` | Reads file from disk, streams to client |
| LogRequest | `HttpLoggingModule` | Writes W3C log entry |

For a managed ASP.NET Core request, `MapRequestHandler` selects the **ASP.NET Core Module** handler instead, and `ExecuteRequestHandler` invokes ANCM rather than the static file module.

---

## Pitfalls

**Pitfall 1 — Omitting the host header creates a wildcard that swallows everything**

If you create a binding with no host header on port 80, that binding catches every request on port 80 whose `Host:` header does not match a more specific binding. If your "Default Web Site" has a blank host header, it will intercept requests that should go to your named sites. Always specify a host header on every site in a multi-site configuration, and remove or disable the Default Web Site if you are not using it.

Fix: In IIS Manager, edit each binding and confirm the Host name field is populated. Or in config, confirm `bindingInformation` ends with a non-empty hostname.

---

**Pitfall 2 — Hosts file changes not taking effect**

The hosts file is read and cached. On Windows, `ipconfig /flushdns` clears the DNS resolver cache. If you still see stale resolution, confirm the file was saved by the correct user (requires administrator) and that the path is exactly `C:\Windows\System32\drivers\etc\hosts` — editors sometimes silently save to `hosts.txt`.

Fix: Open PowerShell as administrator → `ipconfig /flushdns` → retry.

---

**Pitfall 3 — Port 80 already in use by another process**

If another process (Skype, a Node server, another web server, IIS Express) is already bound to port 80, HTTP.sys will refuse to register your binding and the site will fail to start. IIS Manager shows the site state as "Stopped" with an event log error.

Fix:
```powershell
# Find what is using port 80
netstat -ano | findstr ":80 "
# Get the process name for the PID shown
Get-Process -Id <PID>
```
Stop the conflicting process or move it to a different port.

---

**Pitfall 4 — HTTPS bindings require a certificate before the site starts**

An HTTPS binding without an associated certificate in the machine certificate store will fail. HTTP.sys cannot establish TLS without a certificate. The site will refuse to start, and the error is easy to misread as a firewall issue.

Fix: Install a certificate first (self-signed is fine for dev; see L07 for production). Then assign it to the binding via IIS Manager → Bindings → Edit → SSL certificate dropdown.

---

**Pitfall 5 — Assuming the pipeline order is configurable per-module**

Modules fire in a defined order. You can remove a module, but you cannot arbitrarily change when in the pipeline it fires relative to the fixed stage events. If you want authentication to fire before URL rewrite, you cannot change that — rewrite already runs at PostResolveRequestCache (stage 7), after authentication (stage 2). Design around the fixed stage order rather than trying to fight it.

Fix: Know the stage map. Before adding a module, find out which stage it subscribes to. This is documented in the module's reference page in the IIS docs.

---

**Pitfall 6 — The Default Web Site binding conflicts with your named sites**

Out of the box, the Default Web Site has a binding of `http * 80` with an empty host header. This is a catch-all. In a single-site setup it works fine. In a multi-site setup it intercepts any request that does not match a more specific binding — which might include requests to your named sites if there is a timing or precedence issue.

Fix: Either delete the Default Web Site, stop it, or give it an explicit host header if you want to use it.

---

**Pitfall 7 — Expecting 404 when you should be expecting 400**

When a request arrives with a `Host:` header that matches no binding at all, HTTP.sys returns `400 Bad Request` — not `404 Not Found`. A 404 means the site was found but the resource was not. A 400 at this stage means the binding table had no match. This is a quick diagnostic: 400 on arrival → check bindings and DNS; 404 on arrival → binding matched, check file system and handler mapping.

---

## Terms Used

**Binding**
A four-part tuple `(protocol, IP, port, host header)` that tells HTTP.sys which incoming connections to route to a given site. A site may have multiple bindings.

**Binding tuple**
Shorthand for the four fields that compose a binding: protocol, IP address, port number, and host header. No two active sites may share an identical tuple.

**Host header**
The `Host:` HTTP request header sent by every HTTP/1.1 and later client. Its value is the hostname the client intended to reach. HTTP.sys uses this header to disambiguate between sites sharing the same IP and port.

**HTTP.sys**
The Windows kernel-mode HTTP listener and router. It owns TCP ports registered by IIS, accepts connections, parses request headers, and routes each request into the correct worker process queue based on the URL namespace.

**URL namespace**
HTTP.sys's internal routing table. Each registered binding corresponds to a namespace entry (a URL prefix). HTTP.sys matches incoming requests against this table to determine which worker process queue receives the request.

**Name-based virtual hosting**
Hosting multiple websites on a single IP address and port, differentiated by the `Host:` header. The mechanism that makes shared hosting economically viable.

**Integrated pipeline**
The unified, ordered sequence of request-processing stages that IIS uses in modern mode. Both native IIS modules and managed .NET modules participate in the same pipeline.

**Pipeline stage / event**
A named point in the integrated pipeline where modules may register to do work. Examples: `AuthenticateRequest`, `MapRequestHandler`, `ExecuteRequestHandler`. Stages fire in a fixed, non-configurable order.

**Module**
A pipeline participant that subscribes to one or more stages and performs cross-cutting work (authentication, compression, logging, URL rewrite). Many modules may participate in a single request. A module does not normally write the response body.

**Handler**
The single pipeline participant selected at the `MapRequestHandler` stage that is responsible for generating the response body. Only one handler executes per request. Examples: Static File Handler, ASP.NET Core Module.

**Static File Handler** (`StaticFileModule`)
The IIS handler that serves files directly from the file system for requests that map to a physical file. It does not involve managed code.

**Handler mapping**
The IIS configuration that associates URL patterns (by extension, path, or wildcard) with specific handlers. Configured under each site or globally in `applicationHost.config`.

**MapRequestHandler**
Pipeline stage 8; the point where IIS evaluates handler mappings and selects the handler that will run. Everything before this stage is pre-handler processing.

**w3wp.exe**
The IIS worker process. One instance runs per application pool (by default). It dequeues requests from HTTP.sys, runs the integrated pipeline, and sends responses back through HTTP.sys.

**FREB (Failed Request Event Buffering / Failed Request Tracing)**
An IIS diagnostic feature that captures the full pipeline event trace for a request. Useful for observing exactly which stages fired, in which order, and how long each took.

---

## Going Deeper

With bindings and the pipeline internalized, you have the conceptual backbone for every IIS feature that follows. The next two rungs build directly on it:

**L05 — Modules, Handlers, and the Distributed Configuration Model**
You now know the pipeline stages; L05 teaches you how to add, remove, and lock modules and handlers, and how that configuration is inherited (or blocked) from server level down to application level. The question "why can't my app override this setting?" becomes answerable.

**L06 — Hosting ASP.NET Core: ANCM, In-Process vs Out-of-Process**
The handler slot at `ExecuteRequestHandler` is the only thing that changes when you move from static file serving to a .NET application. L06 shows you exactly what ANCM puts into that slot, how the two hosting models differ at the process level, and what deployment artifacts are required.

**Topics worth reading on your own now:**

- The `netsh http show urlacl` command — lists all URL namespace registrations, useful for diagnosing port conflicts and understanding what HTTP.sys actually sees.
- `applicationHost.config` — the master IIS configuration file at `%SystemRoot%\System32\inetsrv\config\applicationHost.config`. Read through the `<sites>` and `<system.webServer>` sections; you will recognize everything from the last three lessons.
- IIS Architecture documentation on Microsoft Learn — the "IIS 10.0 Architecture" article has a good diagram of the HTTP.sys → worker process → pipeline flow that reinforces everything in this lesson.
- HTTP/1.1 RFC section on the `Host` header — understanding that the spec *requires* the `Host` header on all HTTP/1.1 requests explains why name-based virtual hosting is universally reliable today (and why HTTP/1.0, which did not require it, could not support it).
