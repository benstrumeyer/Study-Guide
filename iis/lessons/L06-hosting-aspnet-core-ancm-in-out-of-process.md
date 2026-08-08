# Hosting ASP.NET Core: the ASP.NET Core Module, In-Process vs Out-of-Process

> **The shim that changed everything**: ANCM bridges the native IIS pipeline to modern .NET's self-hosted web server — understand it and you control how your app lives inside Windows.

**Tier:** Intermediate  ·  **Lesson handle:** Publish one ASP.NET Core app and host it both in-process and out-of-process, confirm which process is actually serving requests in each mode, set the pool to No Managed Code, and explain the tradeoffs you would weigh when choosing between them.

---

## Intuition

Before ASP.NET Core, hosting a .NET web app on IIS was conceptually simple: IIS loaded the CLR directly into its own worker process (`w3wp.exe`), handed the request to managed code, and got a response back — all inside one process. The pipeline was monolithic by design. You configured it in IIS Manager, and the framework lived inside IIS.

ASP.NET Core broke that contract on purpose. The framework is deliberately host-agnostic: it runs on Kestrel (its own built-in cross-platform web server), and Kestrel can run anywhere — inside a Docker container, as a Linux systemd service, or as a plain console app. IIS is just one possible deployment surface, and a special one at that.

The problem is that IIS and Kestrel speak different protocols at their boundary. IIS is a native Win32 server; Kestrel is a managed .NET process. Connecting them required a native shim. That shim is the **ASP.NET Core Module** (ANCM).

Think of ANCM like an electrical adapter. Your app is a European plug (Kestrel, self-contained, cross-platform). The wall socket is IIS (native, Win32, its own pipeline). ANCM is the adapter in between. Depending on which hosting model you choose, that adapter works in two different ways:

- **In-process**: The adapter is so tight that the European device and the wall socket are effectively fused together. Kestrel runs *inside* `w3wp.exe`. IIS *is* the request handler. One process, maximum efficiency.
- **Out-of-process**: The adapter is a cable. IIS stays fully itself (native), and Kestrel runs in a separate process. IIS receives the request, forwards it over a loopback connection to Kestrel, and relays the response back. Two processes, more isolation.

The rest of this lesson unpacks exactly how that adapter is installed, configured, and verified — and when you would pick one mode over the other.

---

## What's actually happening

### The classic managed pipeline (what ANCM replaced)

In classic ASP.NET, IIS loaded `aspnet_isapi.dll` as a native ISAPI filter, which bootstrapped the CLR into `w3wp.exe`. Managed HttpModules and HttpHandlers ran inside that same process. The integration was deep: `System.Web` had direct hooks into IIS internals, which is exactly why it could never be made cross-platform.

ASP.NET Core deliberately severed that coupling. There is no `System.Web`. The framework speaks HTTP at the Kestrel layer, not at an IIS-internal layer.

### What ANCM is

ANCM is a **native IIS module** — a Win32 DLL (`aspnetcorev2.dll`) registered in IIS's global module list. It is installed by the **.NET Hosting Bundle**, a combined installer that puts both the .NET runtime and ANCM onto the server machine.

ANCM is activated per-application via `web.config`. When IIS processes a request destined for a site that has ANCM configured, this module intercepts the request before any other managed handling can occur.

### In-process hosting (the default since .NET Core 3.x)

In in-process mode, ANCM acts as the **request handler** for IIS. It:

1. Starts the .NET runtime inside `w3wp.exe` (the IIS worker process).
2. Bootstraps your application — effectively calling your `Program.cs` entry point — but instructs the application to use the **IIS HTTP Server** (`IISHttpServer`) instead of Kestrel as its transport.
3. Routes every incoming IIS request directly to that in-process server.
4. Sends the response back through IIS's native response pipeline.

The result: only one process exists. `w3wp.exe` is simultaneously the IIS worker and the .NET host. There is no network hop between IIS and your app. Throughput is measurably higher than out-of-process because requests never leave the process boundary.

The Application Pool for an in-process app must be set to **No Managed Code**. This sounds paradoxical — you are running managed code — but it means IIS itself should not try to load the .NET Framework CLR (the old, v4 CLR). ANCM loads the modern .NET runtime on its own. Letting IIS also try to load a CLR would cause conflicts.

### Out-of-process hosting

In out-of-process mode, ANCM acts as a **reverse proxy shim** inside IIS. It:

1. Launches a separate `dotnet.exe` process (or a framework-dependent executable) that bootstraps your application with Kestrel listening on a loopback address and a randomly assigned port.
2. Forwards every incoming IIS request to that Kestrel process over HTTP (loopback, not external).
3. Relays Kestrel's response back through IIS to the client.

The result: two processes. `w3wp.exe` is a thin forwarding shell; your actual app runs in a separate `dotnet.exe` process. IIS's process management (recycling, identity, etc.) controls `w3wp.exe`, but your app process has its own lifetime, managed by ANCM.

The Application Pool is still set to **No Managed Code** for the same reason: you do not want IIS loading the old CLR.

```mermaid
sequenceDiagram
    participant Browser
    participant w3wp as w3wp.exe (ANCM)
    participant Kestrel as dotnet.exe (Kestrel)

    Note over Browser,w3wp: In-process — one process, no hop
    Browser->>w3wp: HTTP request
    w3wp->>w3wp: ANCM routes directly to IISHttpServer<br/>inside the same process
    w3wp->>Browser: HTTP response

    Note over Browser,Kestrel: Out-of-process — ANCM forwards over loopback
    Browser->>w3wp: HTTP request
    w3wp->>Kestrel: Forward over loopback (127.0.0.1:randomPort)
    Kestrel->>w3wp: Response
    w3wp->>Browser: HTTP response
```
*Same public request in both cases; the loopback hop only exists out-of-process.*

### The Hosting Bundle

ANCM is not installed by the .NET SDK. It is installed by the **.NET Hosting Bundle**, which you download separately from the .NET downloads page. The bundle installs:

- The .NET Runtime (the shared framework needed to run apps).
- The ASP.NET Core Runtime.
- ANCM itself, registered as a global native module in IIS.

If you install the SDK on a developer machine and try to host in IIS without the Hosting Bundle, IIS will not know ANCM exists. The `web.config` will reference a module that doesn't exist, and you will get a 500.0 error. On production servers, always install the Hosting Bundle, not just the runtime.

After installing the Hosting Bundle, you must restart IIS (`iisreset`) or at minimum recycle the affected Application Pools, because ANCM is loaded at pool startup.

### How `web.config` wires ANCM

When you publish an ASP.NET Core app (`dotnet publish`), the SDK generates a `web.config` in the output folder. This file is not the same as a classic ASP.NET `web.config` full of `<system.web>` configuration. It has one job: tell IIS which module handles the app, and in which mode.

A typical generated `web.config` looks like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <handlers>
        <add name="aspNetCore"
             path="*"
             verb="*"
             modules="AspNetCoreModuleV2"
             resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet"
                  arguments=".\MyApp.dll"
                  stdoutLogEnabled="false"
                  stdoutLogFile=".\logs\stdout"
                  hostingModel="inprocess" />
    </system.webServer>
  </location>
</configuration>
```

Key attributes:

- `modules="AspNetCoreModuleV2"` — references ANCM by its registered name. V2 is the current version that supports both hosting models.
- `processPath` — for framework-dependent deployments, this is `dotnet`. For self-contained deployments, this is the `.exe` of your published app.
- `arguments` — the DLL passed to `dotnet`, or left empty for a self-contained exe.
- `hostingModel` — `"inprocess"` or `"outofprocess"`. This single attribute is the switch between the two modes.
- `stdoutLogEnabled` — set to `true` only for diagnostics; leave `false` in production. When enabled, stdout/stderr from your app is written to the file at `stdoutLogFile`.
- `inheritInChildApplications="false"` — prevents the ANCM handler from leaking into child applications nested under this one. Almost always correct to include this.

### Forwarded headers and the reverse-proxy concern

In out-of-process mode (and in some in-process reverse-proxy topologies), IIS sits in front of Kestrel. The request Kestrel sees has IIS's loopback address as the client IP, not the original caller's IP. The original scheme (`https`), host header, and client IP are carried in `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` headers that IIS adds.

For your application to see the real client IP and know it was reached over HTTPS, you must call `UseForwardedHeaders()` in your middleware pipeline:

```csharp
app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```

Call this **before** authentication middleware and before anything that inspects `HttpContext.Connection.RemoteIpAddress` or `HttpContext.Request.Scheme`.

In in-process mode this is less critical because IIS IS the server — `HttpContext` is populated directly from IIS's native request data. But it is still worth configuring if your app sits behind any further layer.

The ASP.NET Core IIS integration middleware (added via `CreateDefaultBuilder` or the explicit `UseIIS()` / `UseIISIntegration()` call) handles some of this automatically. Understanding the mechanism is still important so you know what to do when it goes wrong.

### The No Managed Code pool setting

When you create an Application Pool for an ASP.NET Core site in IIS Manager, you will see a **.NET CLR Version** dropdown. Set it to **No Managed Code**.

This setting controls whether IIS's own CLR hosting (the old v2/v4 CLR loader built into IIS) attempts to initialize. For ASP.NET Core apps, you always want `No Managed Code` because:

1. ANCM manages its own runtime initialization independently.
2. If IIS also tries to load a CLR, you get process initialization conflicts.
3. It is a signal to anyone reading the config that this pool is not a classic .NET Framework pool.

Do not confuse this with the Managed Pipeline Mode (Integrated vs Classic). For ASP.NET Core, Integrated pipeline mode is correct. The "No Managed Code" is specifically the CLR version, not the pipeline mode.

### Publish output structure

When you run `dotnet publish -c Release -o ./publish`, the output directory contains:

- Your app's DLL (`MyApp.dll`) and its dependencies.
- `web.config` — ANCM wiring (generated by the SDK; do not hand-edit unless necessary).
- `MyApp.exe` (for self-contained or Windows-targeted framework-dependent publishes) — the host process.
- `appsettings.json` and any static content.
- A `wwwroot` folder if your app has one.

You deploy this entire folder to the IIS site's physical path. You do not need to copy the .NET runtime to the site folder if you used a framework-dependent publish (the runtime is already on the machine via the Hosting Bundle). For a self-contained publish, the runtime is in the publish folder itself.

---

## The workflow (copy this)

### Prerequisites

- IIS is installed and running (covered in L01).
- You have a site and Application Pool created (covered in L01–L03).
- The **.NET Hosting Bundle** is installed on the server machine. Download it from the official .NET downloads page. Run `iisreset` after installing.
- You have a .NET SDK installed on your development machine.

---

### Step 1 — Create a minimal ASP.NET Core app

On your development machine, open a terminal:

```powershell
dotnet new web -n IisDemo -o C:\dev\IisDemo
cd C:\dev\IisDemo
```

Open `Program.cs`. The minimal template gives you something like:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => $"Hello from process {System.Diagnostics.Process.GetCurrentProcess().Id} " +
                      $"({System.Diagnostics.Process.GetCurrentProcess().ProcessName})");

app.Run();
```

The process name and ID in the response is your proof of which mode is running — this is the diagnostic you'll use in steps 4 and 6.

---

### Step 2 — Publish the app

```powershell
dotnet publish -c Release -o C:\publish\IisDemo
```

Inspect the output:

```powershell
dir C:\publish\IisDemo
```

You should see `IisDemo.dll`, `IisDemo.exe`, `web.config`, `appsettings.json`, and dependency files.

Open `web.config` and confirm `hostingModel="inprocess"` is the default (it is, since .NET Core 3.x).

---

### Step 3 — Create the IIS site and Application Pool

In IIS Manager:

1. **Application Pools** → **Add Application Pool**
   - Name: `IisDemoPool`
   - .NET CLR Version: **No Managed Code**
   - Managed Pipeline Mode: **Integrated**
   - Click OK.

2. **Sites** → **Add Website**
   - Site name: `IisDemo`
   - Application pool: `IisDemoPool`
   - Physical path: `C:\publish\IisDemo`
   - Binding: HTTP, port `8080` (or any free port), host name blank
   - Click OK.

3. Grant the pool identity read/execute access to `C:\publish\IisDemo`. In PowerShell:

```powershell
icacls "C:\publish\IisDemo" /grant "IIS AppPool\IisDemoPool:(OI)(CI)RX" /T
```

---

### Step 4 — Verify in-process mode

Open a browser and navigate to `http://localhost:8080/`. You should see output like:

```
Hello from process 12345 (w3wp)
```

The process name is `w3wp` — the IIS worker process. That is your confirmation: in in-process mode, your application's code is running directly inside `w3wp.exe`. There is no separate `dotnet` process.

In Task Manager or Process Explorer, find `w3wp.exe`. You will NOT see a separate `dotnet.exe` for this app.

---

### Step 5 — Switch to out-of-process mode

Edit `C:\publish\IisDemo\web.config`. Change one attribute:

```xml
<aspNetCore processPath="dotnet"
            arguments=".\IisDemo.dll"
            stdoutLogEnabled="false"
            stdoutLogFile=".\logs\stdout"
            hostingModel="outofprocess" />
```

Save the file. IIS detects changes to `web.config` automatically and recycles the application. No manual restart needed.

---

### Step 6 — Verify out-of-process mode

Refresh `http://localhost:8080/`. You should now see:

```
Hello from process 67890 (dotnet)
```

The process name is now `dotnet` — a separate process. In Task Manager, you will see both `w3wp.exe` (the IIS worker pool, thin forwarding shell) and a separate `dotnet.exe` (your actual app).

The port that `dotnet.exe` listens on internally is a loopback port chosen by ANCM — you do not configure it and it is not externally accessible.

---

### Step 7 — Enable stdout logging temporarily (for diagnostics)

If the app fails to start, enable stdout logging to see what went wrong. Edit `web.config`:

```xml
<aspNetCore processPath="dotnet"
            arguments=".\IisDemo.dll"
            stdoutLogEnabled="true"
            stdoutLogFile=".\logs\stdout"
            hostingModel="inprocess" />
```

Create the logs folder first:

```powershell
mkdir C:\publish\IisDemo\logs
icacls "C:\publish\IisDemo\logs" /grant "IIS AppPool\IisDemoPool:(OI)(CI)F" /T
```

The pool identity needs write access to the logs folder. Stdout logs are named with a timestamp and PID — look for the newest file. **Disable stdout logging** once you have captured what you need. Leaving it enabled in production causes log files to grow without bound.

---

### Step 8 — Switch back to in-process and confirm pool setting

Set `hostingModel` back to `inprocess` in `web.config`. In IIS Manager, double-check:

- `IisDemoPool` → **Basic Settings** → .NET CLR Version is **No Managed Code**.
- Managed Pipeline Mode is **Integrated**.

Refresh the browser. Process name should be `w3wp` again.

---

## Produce the artifact

Below is the complete `web.config` you will end up with for each mode. Keep both versions and the switching instruction as your operational reference.

### In-process `web.config`

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <handlers>
        <add name="aspNetCore"
             path="*"
             verb="*"
             modules="AspNetCoreModuleV2"
             resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet"
                  arguments=".\IisDemo.dll"
                  stdoutLogEnabled="false"
                  stdoutLogFile=".\logs\stdout"
                  hostingModel="inprocess" />
    </system.webServer>
  </location>
</configuration>
```

### Out-of-process `web.config`

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <handlers>
        <add name="aspNetCore"
             path="*"
             verb="*"
             modules="AspNetCoreModuleV2"
             resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet"
                  arguments=".\IisDemo.dll"
                  stdoutLogEnabled="false"
                  stdoutLogFile=".\logs\stdout"
                  hostingModel="outofprocess" />
    </system.webServer>
  </location>
</configuration>
```

### Process identity decision table

| Factor | Lean In-Process | Lean Out-of-Process |
|---|---|---|
| Throughput priority | Yes — no loopback hop | No |
| Need process isolation per app | No | Yes — separate crash domain |
| App uses a lot of native memory / unmanaged code | Caution — crash takes w3wp | Better — crash only kills dotnet.exe |
| Sharing one pool across multiple apps | Usually not applicable | Works naturally |
| Debugging / attaching profiler | Attach to w3wp | Attach to dotnet.exe |
| Port management | Automatic (no port assigned) | ANCM assigns loopback port automatically |
| App targets older .NET Core (< 2.2) | Not available | Only option |

### Forwarded headers middleware snippet

```csharp
// Place this early in the middleware pipeline, before auth and routing
app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```

Add `using Microsoft.AspNetCore.HttpOverrides;` at the top of `Program.cs`.

---

## Pitfalls

### 1. Installing the Runtime without the Hosting Bundle

**Symptom:** HTTP 500.0 — ANCM In-Process Handler Load Failure, or IIS returns a blank page / generic server error.

**Cause:** The runtime alone does not install ANCM. You installed the `.NET Runtime` or the `ASP.NET Core Runtime`, but not the **Hosting Bundle**.

**Fix:** Download and install the .NET Hosting Bundle from the .NET downloads page. Run `iisreset` after installation. Verify ANCM is registered by opening IIS Manager → server node → **Modules** and searching for `AspNetCoreModuleV2`.

---

### 2. Application Pool CLR version set to v4.0 instead of No Managed Code

**Symptom:** App starts but behaves oddly, or you see CLR initialization errors in Event Viewer.

**Cause:** The pool has `.NET CLR Version: v4.0` selected, so IIS tries to load the legacy CLR. ANCM also tries to load the modern runtime. They conflict.

**Fix:** In IIS Manager, open the pool's Basic Settings. Set **.NET CLR Version** to **No Managed Code**. Restart the pool.

---

### 3. Forgetting `inheritInChildApplications="false"` in `web.config`

**Symptom:** A child application nested under this site (e.g., `http://mysite/api`) stops working, returning 500 errors even though the child app has nothing to do with ASP.NET Core.

**Cause:** IIS configuration inheritance means the `<handlers>` and `<aspNetCore>` elements cascade down into child applications. ANCM then intercepts requests meant for a completely different handler.

**Fix:** Always include `<location path="." inheritInChildApplications="false">` wrapping your `<system.webServer>` section. The dotnet publish SDK generates this by default; check that you have not stripped it when hand-editing.

---

### 4. Physical path permissions insufficient

**Symptom:** HTTP 500.19 — Configuration error, or HTTP 403.14 — Forbidden.

**Cause:** The Application Pool identity (`IIS AppPool\<PoolName>`) does not have read access to the publish folder, or does not have execute access on the DLL.

**Fix:** Grant `RX` (read, execute) to the pool identity on the publish folder. If you are writing stdout logs, grant `F` (full control) or at minimum `W` (write) on the `logs` subfolder only. Use `icacls` as shown in Step 3.

---

### 5. Leaving stdoutLogEnabled="true" in production

**Symptom:** Disk fills up over days/weeks. Performance degrades.

**Cause:** Every request causes stdout flush operations. Log files accumulate under `stdoutLogFile` path with no rotation.

**Fix:** `stdoutLogEnabled="false"` in `web.config` after you finish diagnostics. Use structured logging to a proper sink (Application Insights, Seq, Windows Event Log) for production observability.

---

### 6. Out-of-process: app doesn't restart after a crash

**Symptom:** App returns 502.3 or 503 after the dotnet.exe process crashes. Stays down.

**Cause:** ANCM has a startup retry limit and a rapid-fail protection timer. If the child process crashes too many times in a short window, ANCM stops trying to restart it.

**Fix:** In `web.config`, you can adjust `rapidFailsPerMinute` on the `<aspNetCore>` element. Check the Application Event Log for ANCM 1005/1006 events that explain why the process is not being restarted. Fix the underlying crash first.

---

### 7. In-process: `UseForwardedHeaders` not called, real client IP missing

**Symptom:** Logs show `127.0.0.1` as client IP for all requests. HTTPS redirect loops or mixed-content errors because `Request.Scheme` returns `http` inside the app.

**Cause (out-of-process):** IIS is a reverse proxy; Kestrel sees the loopback connection.

**Cause (in-process through another upstream proxy):** If IIS itself is behind a load balancer or ARR, the forwarded headers still need to be consumed.

**Fix:** Add `UseForwardedHeaders()` as shown in the artifact section. Also verify that `KnownProxies` or `KnownNetworks` is configured if your proxy is not `127.0.0.1`.

---

### 8. Deploying a self-contained app but using `processPath="dotnet"`

**Symptom:** 502.5 — Process Failure. ANCM cannot find `dotnet` on `PATH`, or finds the wrong version.

**Cause:** Self-contained publish embeds the runtime; you do not need (or want) to invoke the system `dotnet` host. The published folder contains `IisDemo.exe`, which should be invoked directly.

**Fix:** For self-contained publishes, change `processPath` to the exe name:

```xml
<aspNetCore processPath=".\IisDemo.exe"
            arguments=""
            stdoutLogEnabled="false"
            stdoutLogFile=".\logs\stdout"
            hostingModel="inprocess" />
```

`dotnet publish` generates the correct `web.config` automatically — this problem only surfaces when you hand-edit `web.config` or copy config from a framework-dependent deployment.

---

## Terms used

**ANCM (ASP.NET Core Module)**
A native IIS module (`aspnetcorev2.dll`) that bridges IIS's Win32 request pipeline to an ASP.NET Core application. Installed via the .NET Hosting Bundle.

**In-process hosting**
A hosting model where ANCM starts the .NET runtime and your app inside `w3wp.exe`. The IIS HTTP Server (`IISHttpServer`) replaces Kestrel as the transport. Highest performance; one process.

**Out-of-process hosting**
A hosting model where ANCM starts a separate `dotnet.exe` process running Kestrel, and IIS forwards requests to it over a loopback connection. More process isolation; two processes; slight additional latency.

**Hosting Bundle**
A combined installer that places the .NET Runtime, the ASP.NET Core Runtime, and ANCM onto a Windows server. Distinct from the .NET SDK. Required on every IIS host machine.

**No Managed Code**
The Application Pool .NET CLR Version setting that tells IIS not to initialize the legacy v2/v4 CLR. Always used for ASP.NET Core pools because ANCM manages its own modern runtime initialization.

**Kestrel**
The cross-platform, managed HTTP server built into ASP.NET Core. In in-process hosting it is replaced by IISHttpServer. In out-of-process hosting it runs in the child process and is the actual HTTP listener.

**IISHttpServer**
The in-process IIS transport adapter for ASP.NET Core. It implements the same `IServer` interface Kestrel does but routes requests directly through the IIS native pipeline without a loopback hop.

**`web.config` (ANCM context)**
In ASP.NET Core deployments, `web.config` has a narrow role: it configures the ANCM handler and the `<aspNetCore>` element. It is generated by `dotnet publish`. It is not a general .NET configuration file; `appsettings.json` holds application settings.

**`processPath`**
The `<aspNetCore>` attribute that specifies what executable ANCM should launch. `dotnet` for framework-dependent; the app's `.exe` for self-contained.

**`hostingModel`**
The `<aspNetCore>` attribute that switches between `inprocess` and `outofprocess`. The single knob you flip to change the entire architectural model.

**`stdoutLogEnabled`**
An `<aspNetCore>` attribute that captures stdout/stderr from the app process to a file. Invaluable for startup failures; leave `false` in normal operation.

**Forwarded Headers**
HTTP headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`) that IIS (as a reverse proxy in out-of-process mode) adds to carry the original client IP and scheme to the downstream Kestrel process. Consumed via `UseForwardedHeaders()` middleware.

**`inheritInChildApplications="false"`**
A `<location>` attribute in `web.config` that prevents ANCM handler configuration from cascading into nested IIS child applications. Standard boilerplate in published `web.config` files.

**Rapid-fail protection**
An ANCM out-of-process feature that stops restarting the child process if it crashes repeatedly within a time window. Prevents runaway restart loops; visible in the Event Log.

---

## Going deeper

You now have a working mental model of what ANCM does and how `web.config` exercises it. The logical next investments:

**Understand `CreateDefaultBuilder` and the IIS integration call.** When you call `WebApplication.CreateBuilder(args)`, the builder automatically calls `UseIIS()` when it detects an in-process IIS environment, and `UseIISIntegration()` when it detects out-of-process. These methods set up the correct transport and configure forwarded header consumption automatically. Reading the ASP.NET Core source for these methods cements your model of what the Hosting Bundle + ANCM wire up vs. what the framework configures itself.

**Explore environment variables passed by ANCM.** In out-of-process mode, ANCM sets `ASPNETCORE_PORT` and `ASPNETCORE_APPL_PATH` in the child process's environment. These let Kestrel know where to listen and what base path it's mounted at. Understanding this is useful when you see port conflicts or base-path routing bugs. Concretely, the `dotnet.exe` child process ANCM launches sees an environment shaped like:

```
ASPNETCORE_PORT=51422
ASPNETCORE_APPL_PATH=/
ASPNETCORE_IIS_HTTPAUTH=NTLM,Negotiate
ASPNETCORE_TOKEN=8f14e45f-ceea-4...
```

`ASPNETCORE_PORT` is the loopback port ANCM picked and is expecting Kestrel to bind to; if your app's `Program.cs` hardcodes a different port with `UseUrls`, the two disagree and requests never arrive.

**Read the ANCM event log entries.** When ANCM fails to start your app, it writes structured events to the Windows Application Event Log with source `IIS AspNetCore Module V2`. These events are the fastest path to diagnosis. Knowing codes like 1000 (startup failure), 1005 (process failure), and 1006 (rapid-fail triggered) will save hours of guesswork.

**Study self-contained vs. framework-dependent deployments** and their security/patching implications. A framework-dependent deploy means a single Hosting Bundle update on the server patches all apps. A self-contained deploy means patching the runtime requires redeploying each app. Both are valid; the choice depends on your operational model.

**Next rung — L07: TLS, Certificates, SNI, and HTTPS the Right Way.** Now that you can host ASP.NET Core correctly on IIS, the next question is: how do you terminate TLS at IIS and serve your app over trustworthy HTTPS — including across multiple sites sharing a single IP? L07 covers certificate binding, SNI, HTTP Strict Transport Security, and the OS-level SChannel knobs that govern which TLS versions and ciphers are negotiated.
