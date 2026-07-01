# IIS — Internet Information Services: Exhaustive Dictionary

> Terms are alphabetically sorted. Each entry is defined plainly in 1–3 sentences. Where a concrete example aids understanding one is included. Version-specific limits and exact defaults vary by Windows/IIS release — verify current values against Microsoft documentation.

---

## A

**ANCM stdout Log**
The file where ASP.NET Core Module writes the hosted process's standard output stream before the application is fully started. Useful for diagnosing startup crashes that occur before the application's own logging infrastructure is initialized. Enable it via `stdoutLogEnabled="true"` and `stdoutLogFile` in `web.config`; disable in production once the issue is resolved because it can grow without bound.

**Anonymous Authentication**
An IIS authentication provider that allows any client to access a resource without supplying credentials. IIS serves the request under a configured anonymous user account (classically `IUSR`). It is enabled by default and is typically combined with application-level authorization to control access.

**appcmd**
The command-line administration tool shipped with IIS (`%windir%\system32\inetsrv\appcmd.exe`). It can create, query, update, and delete sites, applications, application pools, and configuration sections without opening IIS Manager. Example: `appcmd add site /name:"MySite" /bindings:http/*:80: /physicalPath:C:\inetpub\mysite`.

**Application**
A unit within a Site that maps a URL path prefix to a physical directory and runs inside a designated Application Pool. A site can contain multiple applications; for example, `mysite.com/api` and `mysite.com/admin` can be separate applications with separate pools and separate process identities.

**Application Pool**
An isolated container that groups one or more applications and runs them inside one or more Worker Processes. Pools enforce process boundaries so that a crash or runaway in one pool does not affect applications in another pool. Key settings include the .NET CLR version (or No Managed Code), the identity, and the recycling schedule.

**ApplicationPoolIdentity**
A built-in virtual account automatically created for each application pool, named `IIS AppPool\<PoolName>`. It runs with minimal Windows privileges and requires no password management. Granting file-system permissions to `IIS AppPool\MyPool` is the recommended least-privilege approach for most deployments.

**Application Request Routing (ARR)**
An IIS extension that provides HTTP-level load balancing, health monitoring, and reverse-proxy capabilities across a server farm. ARR inspects requests and forwards them to back-end servers using rules, affinity cookies, or weighted algorithms. It is commonly paired with URL Rewrite to create the proxy forwarding rules.

**applicationHost.config**
The master IIS configuration file, stored at `%windir%\system32\inetsrv\config\applicationHost.config`. It defines the global server defaults, all sites, application pools, and which configuration sections can be delegated to lower-level `web.config` files. Direct edits take effect immediately but bypass the safety checks of IIS Manager; always back up before editing manually.

**Authorization Rules**
IIS-level access-control entries configured in `<authorization>` that allow or deny access to URL paths based on Windows user or role membership, independent of application code. Rules are evaluated top-to-bottom; the first match wins. Example: deny anonymous users and allow only the `Admins` role for `/admin`.

---

## B

**Basic Authentication**
An HTTP authentication scheme where the browser sends credentials as a Base64-encoded `Authorization` header. IIS validates the credentials against Windows accounts. Because Base64 is trivially reversible, Basic Authentication must always be used over HTTPS to be secure.

**Binding**
A combination of protocol, IP address, port, and optional host header that tells IIS which incoming TCP connections a site should answer. A single site can have multiple bindings (e.g., HTTP on port 80 and HTTPS on port 443). Two sites cannot share the same binding tuple unless SNI is used to differentiate by hostname.

---

## C

**Centralized Certificate Store (CCS)**
An IIS feature that lets you store SSL/TLS certificates in a single file-system folder shared across multiple servers, with IIS automatically selecting the correct certificate by matching the hostname to the certificate file name. This simplifies certificate management in web-farm scenarios because certificates do not need to be imported into each server's certificate store individually.

**Certificate Rotation**
The process of replacing an expiring or compromised TLS certificate with a new one without downtime. In IIS this involves importing the new certificate into the Windows Certificate Store (or placing it in the Centralized Certificate Store), then updating the HTTPS binding to reference the new thumbprint. In farm setups, rotation must be coordinated across all nodes.

**Certificate Store**
The Windows system repository (managed by the CryptoAPI / CNG layer) where X.509 certificates and their private keys are stored. IIS HTTPS bindings reference certificates in the `Local Machine\Personal` (My) store by thumbprint. The `Local Machine` store is used rather than the current-user store so that the certificate is accessible to IIS service processes.

**Cipher Suite**
A named algorithm bundle that defines the key-exchange, authentication, encryption, and MAC algorithms used in a TLS handshake (e.g., `TLS_AES_256_GCM_SHA384`). Windows exposes cipher-suite ordering through Group Policy, the registry, or the IIS Crypto tool. Weak cipher suites (RC4, 3DES, export-grade) should be disabled; the preferred set changes as cryptographic research evolves — consult current Microsoft guidance.

**Client Certificate Mapping**
An IIS authentication mode where the client presents an X.509 certificate during the TLS handshake and IIS maps that certificate to a Windows account or an arbitrary identity. IIS supports both Active Directory Certificate Mapping (one-to-one and many-to-one via AD) and IIS Certificate Mapping (rules stored in `applicationHost.config`).

**Configuration Inheritance**
The mechanism by which IIS merges configuration from multiple levels — `applicationHost.config` → optional `web.config` files at the site root → `web.config` files in sub-directories — with lower-level files overriding or extending higher-level settings. This lets individual applications customize behavior without touching the global config, as long as the relevant sections are unlocked for delegation.

---

## D

**Dynamic Compression**
An IIS feature that compresses HTTP response bodies on the fly using gzip or Brotli for content that cannot be pre-compressed (e.g., dynamically generated HTML or API responses). It trades CPU cycles for reduced bandwidth. Static file compression caches the compressed output; dynamic compression does not.

**Dynamic IP Restriction**
An IIS security feature that automatically blocks or challenges IP addresses that exceed a configurable threshold for concurrent requests or request rate. It defends against basic denial-of-service and credential-stuffing attacks without requiring a separate WAF.

---

## F

**Failed Request Tracing (FRT / FREB)**
An IIS diagnostic feature that records a detailed event trace for any request that matches configured criteria (status code, time taken, event severity). The trace is written as an XML file that can be opened in a browser as a formatted waterfall view showing every IIS pipeline event, its duration, and any error details. It is invaluable for diagnosing 500 errors, slow requests, and authentication failures.

**Feature Delegation**
The IIS configuration system's mechanism for deciding which `web.config` settings site owners or application developers are permitted to override. Each `<section>` in `applicationHost.config` carries a delegation state: `Locked` (cannot be overridden), `Read Only`, or `Read/Write` (child can override). Administrators control delegation globally or per-site.

**Forwarded Headers**
HTTP headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`) that a reverse proxy (ARR, nginx, Azure Front Door) injects to carry the original client IP, scheme, and host to the back-end server. ASP.NET Core's `UseForwardedHeaders` middleware reads these headers and updates `HttpContext` so that the application sees the real client context rather than the proxy's address.

---

## H

**Handler Mapping**
A rule that maps a URL pattern or file extension to a specific handler — either a managed HttpHandler, a FastCGI program, a CGI script, or the static file handler. Example: `*.php` mapped to the FastCGI handler pointing at `php-cgi.exe`. Handlers are evaluated after modules run; the first matching handler wins.

**Host Header**
The `Host:` HTTP/1.1 request header that contains the domain name the client intended to reach. IIS uses the host header to route a request to the correct site when multiple sites share the same IP address and port. A binding with a blank host-header value acts as a wildcard, catching requests that match no other binding.

**Hosting Bundle**
The Windows installer package published by Microsoft that installs both the .NET Runtime and the ASP.NET Core Module (ANCM) in a single step. It is the correct installer to run on an IIS server that will host ASP.NET Core applications. Installing only the .NET SDK or Runtime without the hosting bundle will not register ANCM.

**HSTS (HTTP Strict Transport Security)**
A browser security policy, declared via the `Strict-Transport-Security` response header, that instructs browsers to connect only over HTTPS for a specified duration (`max-age`). IIS can add this header via the HTTP Response Headers feature or URL Rewrite. Including `includeSubDomains` and submitting to the HSTS preload list provides the strongest protection.

**HTTP.sys**
The Windows kernel-mode HTTP listener (`http.sys` driver) that sits below IIS and handles raw TCP connections, TLS offload, HTTP parsing, and kernel-mode output caching. All HTTP traffic destined for IIS passes through HTTP.sys, which is why URL registrations for non-IIS listeners (e.g., WCF self-hosted services or Kestrel with direct port binding) also require HTTP.sys URL ACLs via `netsh http`.

**HTTP Status and Substatus Codes**
IIS extends standard HTTP status codes with a second numeric field (substatus) that narrows the cause of an error. For example, `404.0` is "File not found," while `404.7` is "File extension denied" by request filtering. The full table of IIS status/substatus codes is in Microsoft documentation and is essential reading for diagnosing issues from logs.

---

## I

**IIS (Internet Information Services)**
Microsoft's web server platform built into Windows Server (and optionally Windows client editions). IIS hosts websites, web applications, and web services, providing HTTP/HTTPS termination, authentication, authorization, static file serving, and a pipeline for managed (.NET) and native request-processing modules. It is configured primarily through `applicationHost.config` and per-application `web.config` files.

**IIS Manager (inetmgr)**
The graphical MMC snap-in for administering IIS, launched by running `inetmgr` or searching "Internet Information Services (IIS) Manager." It provides a tree view of the server, sites, and applications, and exposes all major configuration features as icon-driven panels. Changes made in IIS Manager are written to `applicationHost.config` or the relevant `web.config`.

**Idle Timeout**
An Application Pool setting that shuts down the worker process after it has had no requests for a configured period (default is typically 20 minutes, but verify current defaults). When the next request arrives, IIS spins up a new worker process, causing a "cold start" delay. Setting idle timeout to `0` disables shutdown; setting it alongside an `AlwaysRunning` start mode keeps the process alive permanently.

**In-Process Hosting**
An ASP.NET Core hosting model where the application runs inside the IIS worker process (`w3wp.exe`) via the ASP.NET Core Module. The module calls into the CoreCLR hosted in the same process, eliminating the loopback network hop to Kestrel. This is the default and higher-throughput model for ASP.NET Core on IIS.

**Inbound Rule (URL Rewrite)**
A URL Rewrite rule that inspects the incoming request URL (and optionally headers or server variables) and can rewrite, redirect, or stop the request before it reaches the application. Inbound rules are the most common type, used for canonical redirects, path normalization, and reverse-proxy forwarding.

**Integrated Pipeline**
The IIS 7+ architecture that merges the IIS native request pipeline with the ASP.NET managed pipeline into a single unified pipeline. All requests — including static files — pass through all registered managed modules. This contrasts with the legacy "Classic" pipeline mode (IIS 6 compatibility), where managed code only processed requests explicitly mapped to ASP.NET.

---

## K

**Kerberos / NTLM / Negotiate**
Windows Authentication challenge-response protocols used when the IIS Windows Authentication provider is enabled. `Negotiate` is the IIS default provider and tries Kerberos first, falling back to NTLM if Kerberos is unavailable. Kerberos requires a properly configured Service Principal Name (SPN) and is preferred because it supports mutual authentication and delegation. NTLM is a challenge-response scheme that works without a domain controller on the request path but does not support true delegation.

**Kerberos Double-Hop**
The situation where a client authenticates to IIS with Kerberos and the IIS application then needs to make an authenticated call to a second back-end service (e.g., SQL Server) using the client's identity. A second "hop" of Kerberos delegation requires either Unconstrained Delegation (broad and risky) or Constrained Delegation (resource-based or service-based, configured in Active Directory). Without proper delegation, the back-end service sees the IIS machine account, not the original user.

**Kernel-Mode Caching**
An HTTP.sys feature that stores responses for cacheable URLs directly in kernel memory, allowing subsequent identical requests to be served without ever entering user-mode IIS or application code. This provides the highest possible throughput for static or output-cached content. Responses that set cookies, require authentication, or vary by query string may be ineligible.

**Kestrel**
The cross-platform, in-process HTTP server built into ASP.NET Core. When hosting ASP.NET Core on IIS in Out-of-Process mode, Kestrel listens on a localhost port and IIS acts as a reverse proxy in front of it. Kestrel is not a full-featured edge server; it relies on IIS (or another reverse proxy) for TLS termination, request filtering, and process lifecycle management in production.

---

## L

**Least-Privilege Hardening**
The practice of running IIS components with the minimum Windows permissions required and nothing more. Concrete steps include: using `ApplicationPoolIdentity` instead of `NetworkService` or `LocalSystem`; granting read-only NTFS permissions on content directories; disabling directory browsing; removing unused modules; enabling request filtering to block dangerous extensions; and using a dedicated low-privilege service account when the pool needs network access.

---

## M

**Managed Module**
An IIS pipeline module written in .NET (implementing `IHttpModule`) that runs in the Integrated Pipeline. Managed modules have access to the full ASP.NET request lifecycle events and can read and modify requests and responses. Examples include FormsAuthentication, OutputCache, and custom logging modules.

**Module**
A pluggable component registered in the IIS pipeline that handles a specific cross-cutting concern — authentication, compression, URL rewriting, logging, etc. Modules are invoked at designated pipeline events for every request. IIS ships with a large set of built-in modules; third parties and developers can add custom ones.

---

## N

**Native Module**
An IIS pipeline module implemented as an unmanaged C/C++ DLL that registers with IIS through the native (`IHttpModule`) C++ API. Native modules run with higher performance than managed modules because there is no CLR overhead. Examples include `StaticFileModule`, `HttpCacheModule`, and `UrlRewriteModule`.

**No Managed Code**
An Application Pool CLR version setting that tells IIS not to load the CLR into the worker process at all. Use this for application pools that host only native-module content, PHP applications, or ASP.NET Core (which manages its own runtime). Loading an unnecessary CLR wastes memory and startup time.

---

## O

**Out-of-Process Hosting**
An ASP.NET Core hosting model where the application runs in a separate `dotnet.exe` process alongside but outside `w3wp.exe`. The ASP.NET Core Module acts as a process manager and reverse proxy, forwarding HTTP requests over a loopback connection to Kestrel. This model is more isolated (a crash does not bring down the IIS worker process) but has slightly higher latency due to the loopback hop.

**Outbound Rule (URL Rewrite)**
A URL Rewrite rule that inspects and optionally modifies the HTTP response — typically the response body or `Location` header — before IIS sends it to the client. Outbound rules are less common and more expensive (they may require response buffering) but are useful for link fixup behind a reverse proxy or for injecting response headers.

**Output Caching**
An IIS feature that stores the full HTTP response for a URL in memory (user-mode) or kernel memory so that subsequent requests for the same URL are served from cache without invoking application code. Cache entries can be keyed by URL, query string, headers, or other variables, and can be configured with expiry times or cache-control dependencies.

**Overlapped Recycle**
An Application Pool recycling mode where IIS starts a new worker process and waits for it to begin accepting requests before sending the termination signal to the old one. This provides near-zero-downtime recycling. Without overlapped recycle, there is a brief gap where no worker process is running.

---

## P

**Pool Recycling**
The periodic or event-triggered replacement of an Application Pool's worker process with a fresh instance. Recycling clears in-process state, releases memory leaks, and resets handles. Triggers include a schedule (time of day or elapsed time), memory threshold (private bytes or virtual memory), request count, or specific failure conditions. Overlapped Recycle minimizes downtime during scheduled recycles.

---

## R

**Redirect vs Rewrite**
Two distinct URL Rewrite actions. A **redirect** sends an HTTP 301/302/307/308 response to the client, causing the browser to issue a new request to the target URL — the client sees the new URL in the address bar. A **rewrite** silently changes the URL that IIS uses internally to process the request — the client never knows the original URL changed. Redirects are for canonical URL enforcement; rewrites are for path mapping and reverse-proxy forwarding.

**Request Filtering**
An IIS security module that blocks requests based on configurable rules before they reach application code: maximum URL length, maximum query-string length, disallowed file extensions, disallowed HTTP verbs, disallowed URL sequences (e.g., `..`), and maximum request entity size. It is IIS's first line of defense against malformed or malicious HTTP requests and replaces the legacy URLScan ISAPI filter.

**Reverse Proxy**
A server that accepts client requests and forwards them to one or more back-end servers, then returns the back-end response to the client. IIS acts as a reverse proxy using ARR and URL Rewrite, commonly to front ASP.NET Core (Kestrel), Node.js, or other HTTP servers running on localhost. The reverse proxy terminates TLS, enforces request filtering, and can load-balance across multiple back-end instances.

---

## S

**Schannel**
The Windows Security Support Provider (SSP) that implements TLS/SSL. IIS relies on Schannel for all HTTPS handshakes, certificate management, and cipher negotiation — IIS itself does not implement TLS. Cipher suite and protocol (TLS 1.2, TLS 1.3) configuration is done at the Schannel layer via registry keys or Group Policy, and applies to all Windows processes using Schannel, not just IIS.

**Section Locking**
A configuration system enforcement mechanism that prevents child `web.config` files from overriding a particular configuration section. Sections can be locked globally (`allowOverride="false"`) or per-location block. Locking is used by server administrators to enforce security policies (e.g., preventing applications from disabling authentication) that application developers cannot circumvent.

**Server Certificate**
The X.509 certificate bound to an HTTPS site binding that IIS presents to clients during the TLS handshake to prove the server's identity. The certificate must be trusted by the client (directly or via a chain to a trusted root CA), must match the hostname being requested, and must not be expired. IIS stores a reference to the certificate by thumbprint in the HTTPS binding configuration.

**Server Name Indication (SNI)**
A TLS extension that allows the client to send the requested hostname during the TLS handshake, before the server selects a certificate. This allows a single IP address and port to serve HTTPS for many different hostnames, each with its own certificate. IIS supports SNI on supported Windows Server versions — consult current docs for the minimum version.

**Site**
The top-level IIS container that groups one or more Applications and is associated with one or more Bindings. A site represents a logical website (e.g., `www.example.com`). IIS can host many sites on the same server, differentiated by their bindings.

**system.webServer**
The XML configuration section group in both `applicationHost.config` and `web.config` that contains all IIS-specific settings — modules, handlers, URL rewrite rules, request filtering, security, compression, etc. It is distinct from the `system.web` section group, which contains legacy ASP.NET Classic settings.

---

## T

**TLS / HTTPS Binding**
An IIS site binding that uses the `https` protocol, associating an IP address (or wildcard), port 443 (or a custom port), an optional hostname (for SNI), and a certificate thumbprint. IIS registers this binding with HTTP.sys, which handles the TLS handshake using Schannel. The certificate referenced must exist in the Local Machine certificate store at the time of binding creation.

---

## U

**URL Rewrite**
An IIS extension module (downloadable from Microsoft) that evaluates incoming request URLs and server variables against regex or wildcard patterns and can rewrite the URL, issue redirects, set response headers, or abort the request. It is a prerequisite for ARR-based reverse proxying and is the primary tool for implementing canonical redirects, trailing-slash rules, and extensionless URL routing in IIS.

---

## V

**Virtual Directory**
A named alias within an Application that maps a URL path segment to a physical directory on disk (or a UNC path on a file server). Unlike an Application, a Virtual Directory does not have its own Application Pool — it shares the pool of its parent Application. Example: `/images` aliased to `D:\media\images` within the root application.

---

## W

**W3C Logging**
The default IIS logging format (named after the W3C Extended Log File Format) that writes one text line per HTTP request to a log file. Each line records fields such as date, time, client IP, method, URI stem, URI query, status code, substatus, bytes sent/received, and time taken. Log files rotate daily by default and are stored under `%SystemDrive%\inetpub\logs\LogFiles`. These logs are the primary source for traffic analysis, forensics, and billing.

**Web Farm / Shared Configuration**
A deployment topology where multiple IIS servers serve the same site behind a load balancer. Shared Configuration is an IIS feature that points all servers at a single `applicationHost.config` stored on a file share, ensuring configuration is identical across nodes. Certificates, machine keys, and ASP.NET Data Protection keys must also be shared or synchronized for sessions and auth tokens to work across nodes.

**Web Garden**
An Application Pool configuration where multiple worker processes (`w3wp.exe` instances) handle requests for the same pool simultaneously. The Maximum Worker Processes setting (default 1) controls this. Web gardens increase CPU utilization on multi-core machines but complicate in-memory state (sessions, caches) because requests may land on different processes; avoid in-memory session state and prefer distributed caches in web-garden deployments.

**web.config**
An XML configuration file placed in an application's physical directory that can override or extend IIS and ASP.NET settings for that application and its subdirectories. For ASP.NET Core, `web.config` is the minimal file that configures ANCM (the `aspNetCore` handler) and stdout logging. For classic ASP.NET, it also configures `system.web` settings such as authentication mode, session state, and compilation options.

**Windows Authentication**
An IIS authentication provider that uses Kerberos or NTLM to authenticate Windows domain or local machine accounts without requiring the user to enter credentials (in Intranet browser scenarios the browser passes credentials automatically). It is suited for internal corporate applications where all users have Windows identities. It does not work across the internet without VPN because NTLM requires network access to a domain controller, and Kerberos requires proper SPN and delegation setup.

**Worker Process (w3wp.exe)**
The user-mode executable (`w3wp.exe`) that hosts one or more IIS applications and executes the IIS request pipeline. Each Application Pool has at least one worker process. The process runs under the pool's configured identity and is restarted by IIS's Windows Process Activation Service (WAS) upon crash or scheduled recycle. In In-Process ASP.NET Core hosting, the .NET runtime and application code run directly inside `w3wp.exe`.

---

*Last updated: 2026-06-13. Verify version-specific limits, defaults, and registry paths against the current Microsoft IIS documentation at learn.microsoft.com/iis.*
