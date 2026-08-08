# Application Pools: Worker Processes, Identity, and Recycling
> **The production pain layer**: Pools are the process, security principal, and lifecycle policy that make or break a real deployment.

**Tier:** Novice  ·  **Lesson handle:** Create a dedicated pool for an app, set its identity to a custom account, grant that account NTFS rights to the content folder, then configure idle timeout and a recycle condition; observe w3wp start, stop on idle, and recycle, and articulate what each event does to running requests and cached state.

---

## Intuition

Imagine a restaurant kitchen. The dining room (IIS) takes orders from customers (HTTP requests) and routes them to whichever kitchen station handles that dish. Each kitchen station is staffed by a cook who has their own key ring — access only to the walk-in coolers and equipment they need, nothing more. If the station for station B catches fire, it doesn't burn down station A. The head chef can also decide: if no orders come in for forty minutes, send the cook home for the night (idle timeout). At midnight, even if the kitchen is busy, rotate the staff so nobody works a double — bring in a fresh crew while the old crew finishes their last ticket (overlapped recycle).

That kitchen station is an **application pool**. The cook is **w3wp.exe**. The key ring is the **pool identity**. The end-of-shift rotation is a **recycle**.

When you click "Publish" from Visual Studio and IIS just magically works, it is usually because the Default Application Pool is doing all of this invisibly. Understanding pools explicitly means you can:

- Run a high-value app as a locked-down account that cannot touch anything outside its own folder.
- Crash one app without bringing down the whole server.
- Tune recycle windows so they happen at 3 AM instead of during the CEO's demo.
- Diagnose why cached data vanishes every twenty minutes.

That last one is the most common "IIS mystery" on production servers. You will never be confused by it again after this lesson.

---

## What's Actually Happening

### The worker process: w3wp.exe

When the first request arrives for a site, IIS (specifically the Windows Process Activation Service, WAS) spawns a worker process: `w3wp.exe`. This is a normal Win32 process — you can see it in Task Manager. The process hosts the CLR (for .NET apps), loads IIS modules, reads configuration, and then handles requests in a managed thread pool.

Each application pool maps to exactly one w3wp.exe at steady state (unless you deliberately configure a web garden with multiple workers, which is uncommon and largely a relic of pre-.NET-async days). If you have four application pools, you have up to four w3wp processes, each fully isolated from the others at the OS level: separate memory space, separate handles, separate token.

**Why this matters:** a memory leak in App A's pool does not consume memory in App B's pool. An unhandled exception that crashes w3wp for App A does not affect App B at all. IIS simply respawns the crashed worker. App isolation at the process level is the strongest isolation model short of running on separate machines.

### The pool identity: what token w3wp runs under

Every process on Windows runs under a security principal — an account that determines what the process is allowed to read, write, execute, and connect to. w3wp is no different. The account it runs under is called the **pool identity**, and it controls:

- Which files and folders on disk the app can read or write (via NTFS permissions).
- Whether the app can open named pipes, registry keys, or network resources.
- Whether the app can authenticate to SQL Server with Windows authentication.
- Whether the app can delegate credentials further (Kerberos delegation — a topic for rung 8).

IIS ships with four identity options:

| Identity | What it is | When to use it |
|---|---|---|
| **ApplicationPoolIdentity** | A synthetic, auto-created local account named `IIS AppPool\<PoolName>`. It exists only in the SAM token; you cannot log in as it. | Default and recommended for most sites. Least privilege, zero admin overhead. |
| **NetworkService** | A well-known built-in account with limited local rights but the ability to authenticate to network resources as the machine account. | Rare today; mostly a legacy option. |
| **LocalService** | A well-known built-in account with fewer network rights than NetworkService. | Almost never the right choice. |
| **LocalSystem** | Full administrative power over the local machine. | Almost never appropriate; use only for legacy apps that genuinely require it. |
| **Custom account** | An Active Directory or local account you provision yourself. | When you need Windows auth to SQL Server, or when the app must read a network share under a specific identity. |

**ApplicationPoolIdentity** is the correct default. When IIS creates a pool named `MyApp`, it creates a virtual account whose SID you can grant NTFS rights to as `IIS AppPool\MyApp` — even though no such account appears in Local Users and Groups. This is elegant: no password to rotate, no account to manage, least privilege by construction.

A **custom domain account** becomes necessary when your app needs to authenticate to a remote resource — a SQL Server instance on another box using Windows auth, a file share on a NAS, an SMTP relay that requires Kerberos. In that case you create a service account in Active Directory, give it only the permissions it needs (principle of least privilege), set a strong password, configure the pool to run as that account, and grant the account rights to the content directory.

Every setting described above is just an attribute on an `<add>` element in `applicationHost.config`. A pool named `MyApp` with a custom identity and a 3 AM recycle looks like this on disk:

```xml
<applicationPools>
  <add name="MyApp" managedRuntimeVersion="" managedPipelineMode="Integrated">
    <processModel identityType="SpecificUser"
                   userName="DOMAIN\svc-myapp"
                   password="[enc:...]"
                   idleTimeout="00:20:00" />
    <recycling>
      <periodicRestart time="00:00:00">
        <schedule>
          <add value="03:00:00" />
        </schedule>
      </periodicRestart>
    </recycling>
  </add>
</applicationPools>
```

### NTFS permissions and the content folder

The pool identity needs at minimum **Read & Execute** on the content folder so IIS can read your deployed files. If your app writes to disk — logs, temp files, uploaded content — it needs **Write** (or **Modify**) on those specific subdirectories, not on the entire site root.

A common mistake is granting the `IUSR` account (the anonymous authentication identity) instead of the pool identity. `IUSR` handles the inbound request's anonymous user context; the pool identity handles the process that runs your code. They are different things. Grant NTFS rights to `IIS AppPool\YourPoolName` (for ApplicationPoolIdentity) or to your custom account.

### Idle timeout: the cook going home

If no requests arrive for a pool within the idle timeout window (default: 20 minutes), WAS shuts down the w3wp process. This saves RAM on servers hosting many low-traffic sites.

When the next request arrives after shutdown, WAS spawns a new w3wp. That startup takes time — loading the CLR, running application startup code, warming caches, opening database connection pools. The first request after a cold start is noticeably slow. For a low-traffic internal tool this is fine. For a user-facing site where you care about first-request latency, you either:

- Set idle timeout to 0 (never shut down on idle).
- Enable **Always Running** mode (the pool starts proactively at IIS startup, before any request arrives).
- Configure application initialization (a separate feature that pre-warms the app after any start or recycle).

### Recycling: the shift rotation

A **recycle** terminates the current w3wp process and starts a fresh one. This is IIS's built-in answer to gradual memory leaks, handle leaks, and accumulating state corruption. It is a pragmatic escape hatch: instead of requiring every app to be perfectly leak-free, IIS periodically replaces the process.

Recycles can be triggered by:

- **Regular time interval**: every N minutes (default: 1740 minutes — about 29 hours).
- **Specific times of day**: e.g., 3:00 AM and 3:00 PM. More predictable than interval-based.
- **Virtual memory limit**: if the process's virtual memory exceeds a threshold, recycle.
- **Private memory limit**: if the process's private (committed) bytes exceed a threshold, recycle.
- **Request count**: after N requests, recycle. Rarely used in modern apps.
- **Configuration change**: IIS automatically recycles the pool when its configuration changes.

**Overlapped recycling** (enabled by default) is the key behavior to understand. When a recycle is triggered, IIS does *not* kill w3wp immediately. Instead it:

1. Starts a new w3wp process.
2. Waits for it to initialize and signal readiness.
3. Routes new incoming requests to the new process.
4. Lets the old process drain — it finishes any in-flight requests.
5. Shuts down the old process once it is drained (or after a configurable overlap timeout).

From the outside, a properly configured overlapped recycle is nearly invisible. No requests are dropped; there is just a brief period where two worker processes are alive simultaneously. The overlap timeout is the window the old process has to finish draining; if it does not drain in time, IIS terminates it.

**What a recycle does to in-memory state** is the lesson most developers learn the hard way:

- **In-process session state** is lost. Any `HttpSessionState` or ASP.NET session stored in-process is gone.
- **In-process cache** (MemoryCache, static dictionaries, etc.) is lost. Your cache is cold after a recycle.
- **Background threads** are killed. Any `IHostedService` or background worker is stopped and restarted.
- **Open connections** drain; the new process opens fresh ones.
- **Static fields** are re-initialized. Any state your app keeps in static variables starts over.

If your app has a warm-up cost — loading a machine learning model, pre-populating a cache, compiling Razor views — that cost is paid again after every recycle. This is why teams move expensive startup work to distributed caches (Redis) or out-of-process session stores that survive process restarts.

### The full lifecycle in sequence

```
Server starts
    → WAS reads configuration
    → Pool is created (no w3wp yet if Start Mode = OnDemand)

First request arrives
    → WAS spawns w3wp.exe with pool identity token
    → w3wp loads modules, reads web.config, runs app startup
    → Request is handled

Idle timeout fires (no requests for N minutes)
    → WAS sends shutdown signal
    → w3wp drains gracefully, exits
    → Memory is freed

Next request arrives
    → WAS spawns fresh w3wp (cold start latency)

Recycle trigger fires (time, memory, or manual)
    → WAS spawns replacement w3wp (overlapped)
    → New w3wp initializes
    → New requests route to new w3wp
    → Old w3wp drains and exits
```

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Starting: first request arrives (OnDemand)<br/>or IIS starts (AlwaysRunning)
    Starting --> Running: w3wp loads modules,<br/>reads web.config, runs app startup
    Running --> Idle: no requests for idleTimeout minutes
    Idle --> Stopped: WAS shuts down w3wp,<br/>memory freed
    Running --> Recycling: schedule, memory limit,<br/>request count, or manual trigger
    Recycling --> Running: new w3wp initialized and<br/>draining old w3wp (overlapped)
```
*Every arrow into or out of Running discards in-process state — sessions, caches, and static fields all restart cold.*

---

## The Workflow (copy this)

This workflow assumes you are on a Windows Server machine with IIS installed and have administrator rights. You completed rung 1 (you have at least one site) and rung 2 (you understand what an application is).

### Step 1 — Create a dedicated application pool

1. Open **IIS Manager** (`inetmgr`).
2. In the Connections pane, click the server node (top level).
3. Double-click **Application Pools** in the center pane.
4. In the Actions pane on the right, click **Add Application Pool…**
5. Fill in:
   - **Name:** `MyApp` (use the app's real name, no spaces recommended)
   - **.NET CLR Version:** `No Managed Code` if hosting ASP.NET Core (the Core Module manages the CLR); `v4.0` for classic ASP.NET.
   - **Managed Pipeline Mode:** `Integrated` (leave this unless a legacy app requires Classic).
6. Click **OK**.

You now have an empty pool. No w3wp is running yet.

### Step 2 — Assign the pool to your application

1. In the Connections pane, expand **Sites**, find your site, and click the application you want to assign (e.g., the root `/` application or a sub-app).
2. In the Actions pane, click **Basic Settings…**
3. In the **Application Pool** field, click **Select…**, choose `MyApp`, click **OK**, then **OK** again.

### Step 3 — Configure the pool identity

**Option A: Keep ApplicationPoolIdentity (recommended default)**

No action needed. Skip to step 4. The identity is `IIS AppPool\MyApp`.

**Option B: Use a custom account**

1. In **Application Pools**, click `MyApp`, then click **Advanced Settings…** in the Actions pane.
2. Scroll to **Process Model > Identity**.
3. Click the `…` button next to `ApplicationPoolIdentity`.
4. Select **Custom account**, click **Set…**
5. Enter the username (e.g., `DOMAIN\svc-myapp`) and password. Click **OK** twice.

### Step 4 — Grant the identity NTFS rights to the content folder

1. Open **File Explorer** and navigate to your site's root folder (e.g., `C:\inetpub\wwwroot\MyApp`).
2. Right-click the folder → **Properties** → **Security** tab → **Edit…** → **Add…**
3. In the object picker, enter:
   - For ApplicationPoolIdentity: `IIS AppPool\MyApp` (exactly this; it will resolve even though it looks synthetic)
   - For a custom account: `DOMAIN\svc-myapp`
4. Click **Check Names** to verify, then **OK**.
5. Grant at minimum **Read & Execute**. If the app writes to this folder, also grant **Write** (or **Modify**).
6. Click **OK** to apply.

**Verify from PowerShell** (optional sanity check):
```powershell
Get-Acl "C:\inetpub\wwwroot\MyApp" | Format-List
```
You should see the pool identity in the access list.

### Step 5 — Configure idle timeout

1. In **Application Pools**, click `MyApp` → **Advanced Settings…**
2. Under **Process Model**, find **Idle Time-out (minutes)**.
3. Set it to:
   - `0` to disable (pool never shuts down on idle).
   - `20` (default) for low-traffic or memory-sensitive servers.
   - A higher value if you want longer idle tolerance but can accept some cold-start latency.
4. Click **OK**.

### Step 6 — Configure a recycle condition

1. In **Advanced Settings…**, scroll to **Recycling**.
2. Under **Regular Time Interval (minutes)**, set to `0` to disable interval-based recycling (you'll replace it with a time-of-day schedule).
3. Click the `…` button next to **Specific Times**.
4. Click **Add**, enter `03:00:00` (3 AM), click **OK**.
5. Optionally set a **Private Memory Limit (KB)** — a reasonable starting point is several hundred MB expressed in KB; verify a sensible value for your app's memory profile against current docs.
6. Click **OK**.

### Step 7 — Observe the worker process

1. Make a request to your site (load it in a browser).
2. Open Task Manager → **Details** tab. Sort by **Image Name** and look for `w3wp.exe`. Right-click it → **Properties** to see the account it runs under.
3. Alternatively, from an elevated PowerShell prompt:
   ```powershell
   Get-Process w3wp | Select-Object Id, CPU, WorkingSet, StartTime
   ```
4. Let the site go idle for the duration of your idle timeout. Refresh Task Manager — `w3wp.exe` should disappear.
5. Make another request. Watch `w3wp.exe` reappear. Note the startup latency on that first request.

### Step 8 — Trigger a manual recycle and observe it

1. In **Application Pools**, right-click `MyApp` → **Recycle…**
2. IIS will spin up a replacement w3wp, drain the old one, and terminate it. This is nearly instant if no requests are in flight.
3. In Task Manager, if you watch quickly enough during a recycle under load, you may briefly see two `w3wp.exe` processes — that is the overlapped recycle window.
4. Notice that any in-memory state your app held (cached data, background worker state) is now gone.

---

## Produce the Artifact

Below is a reference checklist and configuration summary. Fill in the bracketed values for your actual deployment, then keep it as a runbook entry.

```
APPLICATION POOL CONFIGURATION RECORD
======================================

Pool Name:          [MyApp]
.NET CLR Version:   [No Managed Code | v4.0]
Pipeline Mode:      [Integrated]

IDENTITY
--------
Type:               [ApplicationPoolIdentity | Custom Account]
Account (if custom): [DOMAIN\svc-myapp]
NTFS path granted:  [C:\inetpub\wwwroot\MyApp]
NTFS rights:        [Read & Execute | Modify]

PROCESS MODEL
-------------
Idle Timeout:       [0 = disabled | 20 = default | __ minutes]
Start Mode:         [OnDemand | AlwaysRunning]

RECYCLING
---------
Regular Interval:   [0 = disabled | __ minutes]
Specific Times:     [03:00:00]
Private Memory Cap: [__ KB | disabled]
Overlapped Recycle: [Enabled (default)]

NOTES
-----
In-memory state lost on recycle:
  - Session (if stored in-process):    YES
  - In-process cache:                  YES
  - Static field values:               YES
  - Distributed cache (Redis, etc.):   NO — survives recycle
  - Database records:                  NO — survives recycle

Warm-up cost after cold start or recycle:
  [Describe your app's startup time and what it pre-loads]
```

---

## Pitfalls

### Pitfall 1: Granting permissions to IUSR instead of the pool identity

**Symptom:** 401 Unauthorized or 500 errors when the app tries to read its own files, even though the site looks configured correctly.

**Cause:** The developer opened the NTFS permissions dialog and added `IUSR` (the anonymous request identity) rather than `IIS AppPool\MyApp` (the process identity). These are different accounts. IUSR controls who the anonymous HTTP request is authenticated as; the pool identity controls what the worker process can touch at the OS level.

**Fix:** Add `IIS AppPool\YourPoolName` to the NTFS ACL with Read & Execute. Remove IUSR unless you actually need it for something specific (you usually don't need to grant IUSR NTFS rights separately — IIS handles the request-level token separately from the process token).

---

### Pitfall 2: Mystery cache invalidation every 20 minutes (or 29 hours)

**Symptom:** In-process cache is populated on first use, but the app behaves as if the cache is cold periodically. The interval matches the idle timeout or the recycle interval.

**Cause:** Either the idle timeout is firing and killing w3wp (which empties all in-process state), or the recycle timer is firing. The default recycle interval is about 29 hours, so this may not be obvious on a busy server, but idle timeout at 20 minutes is a very common culprit for low-traffic sites.

**Fix:** 
- Set idle timeout to `0` if the app must stay warm.
- Move caches that must survive process restarts to a distributed cache (Redis, SQL Server cache, etc.).
- Accept the behavior and document it: cold-start is fine if first-request latency is tolerable.

---

### Pitfall 3: Running everything under DefaultAppPool or LocalSystem

**Symptom:** No immediate errors, but the app runs as a highly privileged account — LocalSystem has full local admin rights. If the app is ever compromised, the attacker owns the server.

**Cause:** Developer accepted the default pool assignment without thinking about identity, or deliberately elevated to LocalSystem to resolve an access error without investigating the root cause.

**Fix:** 
- Use ApplicationPoolIdentity (the default) for most apps.
- Grant only the NTFS rights that app actually needs.
- Use a least-privilege domain service account only when you genuinely need network resource access.
- If you are elevating to LocalSystem to fix an error, that is a signal the NTFS permissions are wrong — fix those instead.

---

### Pitfall 4: Recycle fires during peak traffic

**Symptom:** Users report occasional slow responses or brief errors at the same time every day (or after every 29 hours of uptime). Application logs show startup activity mid-day.

**Cause:** The default recycle interval fires unpredictably relative to your traffic pattern. If the interval was set when the server started at 9 AM, the recycle fires 29 hours later at around 2 PM — peak traffic.

**Fix:** 
- Disable the regular interval recycle (`0`).
- Set a specific time recycle at your lowest-traffic window (e.g., 3 AM).
- Enable application initialization so the new w3wp pre-warms before taking traffic.
- Use overlapped recycling (enabled by default) to avoid dropped requests during the transition.

---

### Pitfall 5: Forgetting to set `.NET CLR Version` to "No Managed Code" for ASP.NET Core

**Symptom:** ASP.NET Core app deployed; IIS serves a 500 error. The pool is configured with CLR v4.0.

**Cause:** For in-process hosting, ASP.NET Core uses the ASP.NET Core Module (ANCM) to host its own CLR. If the pool loads the classic .NET CLR (v4.0), there can be conflicts. The recommended configuration for ASP.NET Core pools is `No Managed Code` — ANCM loads the .NET runtime itself.

**Fix:** In Advanced Settings for the pool, set `.NET CLR Version` to `No Managed Code`. (Rung 6 covers ANCM in depth; this is the preview of that connection.)

---

### Pitfall 6: The ApplicationPoolIdentity account doesn't appear in the object picker

**Symptom:** You type `IIS AppPool\MyApp` in the NTFS permissions dialog and click Check Names; it says the name cannot be found.

**Cause:** The pool identity is a virtual account managed by the kernel; it does not appear in AD or Local Users and Groups. The object picker defaults to searching remote directories and may not find it.

**Fix:** In the object picker dialog, click **Locations…** and select the local machine (not the domain). Then type `IIS AppPool\MyApp` and click Check Names again. It will resolve this time. Alternatively, use `icacls` from an elevated command prompt:
```cmd
icacls "C:\inetpub\wwwroot\MyApp" /grant "IIS AppPool\MyApp:(RX)"
```
This bypasses the picker entirely and works reliably.

---

### Pitfall 7: Web garden misconfiguration

**Symptom:** You enabled multiple worker processes per pool (Maximum Worker Processes > 1) to increase throughput, but now session state is broken and request affinity is inconsistent.

**Cause:** A web garden runs multiple w3wp processes for the same pool. Requests are load-balanced across them. Any in-process state (session, cache) is per-process, so two consecutive requests from the same user may hit different processes with different state.

**Fix:** Web gardens are a niche pattern that rarely improves modern apps (async .NET handles concurrency within a single process effectively). Set Maximum Worker Processes back to `1`. If you genuinely need horizontal scale, put a proper load balancer in front of multiple servers, not multiple workers in a single pool — and use out-of-process session and cache stores.

---

## Terms Used

**w3wp.exe**
The IIS worker process executable. One instance runs per application pool (in the default single-worker configuration). It hosts the CLR, loads IIS modules, and handles HTTP requests on behalf of the pool.

**WAS (Windows Process Activation Service)**
The Windows service responsible for managing the lifecycle of worker processes — spawning them on demand, shutting them down on idle timeout, and replacing them during recycles.

**Application Pool**
A configuration object in IIS that defines an isolated execution environment: which worker process to use, what identity to run under, and what lifecycle policies to apply. One or more applications are assigned to a pool.

**Pool Identity**
The Windows security principal (account) under which w3wp.exe runs. Controls file system, registry, and network access available to the worker process.

**ApplicationPoolIdentity**
A synthetic virtual account automatically created by IIS for each pool, named `IIS AppPool\<PoolName>`. It is the recommended default: least privilege, no password to manage, scoped to the pool.

**NTFS ACL**
Access Control List on an NTFS file system object. Grants or denies specific rights (Read, Write, Execute, etc.) to specific security principals. The pool identity must appear here with at least Read & Execute for IIS to serve files.

**Idle Timeout**
The duration (in minutes) of request inactivity after which WAS shuts down w3wp to free resources. Default is 20 minutes. Set to 0 to disable.

**Recycle**
The replacement of the current w3wp process with a fresh one. Flushes all in-process memory, cache, sessions, and background threads. Can be triggered by time, memory usage, request count, or manually.

**Overlapped Recycle**
The default recycle behavior: the replacement w3wp starts and initializes before the old w3wp is shut down, so no requests are dropped during the transition. Both processes exist briefly in parallel.

**Start Mode**
Pool setting controlling whether w3wp starts proactively at IIS startup (AlwaysRunning) or only when the first request arrives (OnDemand, the default).

**Web Garden**
A pool configuration with Maximum Worker Processes greater than 1, running multiple w3wp instances for the same pool. Uncommon in modern deployments; breaks in-process state assumptions.

**IUSR**
The built-in anonymous authentication account. Controls the identity of the inbound HTTP request when anonymous authentication is enabled — distinct from the pool identity, which controls the process itself.

**Private Memory Limit**
A recycle trigger: if w3wp's private (committed) memory exceeds a threshold, IIS recycles the process. A safety valve against memory leaks.

---

## Going Deeper

**Experiment with Process Monitor (Sysinternals):** Filter on `w3wp.exe` during a startup or recycle. You will see every file opened, every registry key read, and every network connection attempted — under the exact security token of the pool identity. This is the fastest way to diagnose "access denied" errors in production.

**Study application initialization:** The `applicationInitialization` feature in IIS lets you define warm-up URLs that IIS pre-fetches against a newly started w3wp before routing real traffic to it. This turns the cold-start problem from a user-visible latency spike into an invisible background event. Combine this with `startMode=AlwaysRunning` and `preloadEnabled=true` on the application.

**Read about Windows service accounts and Managed Service Accounts (MSAs):** For domain-joined servers where you need a custom pool identity, Group Managed Service Accounts (gMSAs) are the modern best practice. They have auto-rotating passwords managed by Active Directory — no password to store in IIS, no rotation toil, no expired credentials causing 3 AM outages. Worth knowing before you set up a plain service account.

**Bridge to rung 4:** Now that you understand what a pool is and what process backs it, the next question is: how does a request find its pool in the first place? The answer is bindings and host headers — the routing table that lives in `http.sys`, below IIS itself. Rung 4 takes you from the network card to the handler, explaining exactly how HTTP.sys matches an incoming TCP connection to a site, and how that site maps to a pool.
