# What IIS Actually Is, and Your First Hosted Site

> **Stop treating IIS as magic**: IIS is a process manager and request router that maps incoming network bytes to files or code — and every step of that journey is a named, configurable object you own.

**Tier:** Beginner  ·  **Lesson handle:** Install the IIS role/feature on a Windows machine, create one new site bound to a port, point it at a folder of static files, browse to it from another machine on the network, and explain out loud the path a request took from browser to file.

---

## Intuition

Imagine a hotel. When a guest arrives at the lobby and says "I'd like room 412," a concierge checks a master registry, leads them to the correct floor, unlocks the right door, and hands them whatever is inside the room. The concierge does not live in the room. The concierge does not care what is in the room. The concierge's entire job is: accept an arrival, match it against a registry, route it to the right place.

IIS is that concierge.

Your browser is the guest. The HTTP request is the guest saying "I want this URL." IIS holds the registry of sites, applications, and paths. It inspects the incoming request — the hostname, the port, the URL path — finds the matching entry in its registry, and hands off to whatever is responsible for producing a response: a folder of files, a running application, a .NET handler.

What makes this worth understanding deeply is that every part of the concierge's job is a named, inspectable, configurable object. Once you see those objects — and you will, in inetmgr, in config files, and in event logs — IIS stops being a black box you "publish to" and becomes a system you control.

The three objects you will live in for the rest of this guide are:

- **Site** — the front door. Bound to one or more IP/port/hostname combinations.
- **Application** — a logical unit of code or files within a site, mapped to a URL prefix.
- **Application Pool** — the worker process that actually runs. The application pool is where memory, identity, and isolation decisions live.

Right now, they probably sound abstract. By the end of this lesson they will be concrete: you will have created one of each, you will have browsed a real page through them, and you will be able to point at each one in the GUI and describe its job.

---

## What's Actually Happening

### IIS as a Windows Role

IIS is not a third-party download. It ships as a Windows Feature (on client editions like Windows 10/11) or a Windows Server Role (on Server editions). When you enable it, Windows installs several things:

- **HTTP.sys** — a kernel-mode driver that owns the TCP ports and accepts raw HTTP connections. HTTP.sys is the actual socket listener. It runs at the kernel level, which is part of why IIS can survive application crashes without the port disappearing.
- **WAS (Windows Activation Service)** — a service that reads the IIS configuration and manages the lifecycle of worker processes (w3wp.exe). WAS is what starts a new worker process when a request arrives for a pool that isn't running, and what kills idle processes when they time out.
- **W3SVC (World Wide Web Publishing Service)** — coordinates with HTTP.sys to route requests to the right worker process.
- **w3wp.exe** — the actual worker process. One per application pool (by default). This is where your application code runs.
- **IIS Manager (inetmgr.exe)** — the GUI. A local console application that reads and writes the IIS configuration store.

These are all distinct processes and services with distinct jobs. When someone says "IIS crashed," they usually mean a w3wp.exe crashed — not HTTP.sys, not WAS. HTTP.sys almost never crashes because it does so little. w3wp.exe crashes because application code does things that kill processes: stack overflows, unhandled exceptions, out-of-memory. The layering is intentional: your application dying should not take down the OS's ability to answer HTTP requests.

### The Configuration Store

IIS stores its configuration in XML files. The master file is `applicationHost.config`, located at `%SystemRoot%\System32\inetsrv\config\`. Every site, application, pool, binding, and module registration lives in this file. Child applications can have their own `web.config` files that extend or override selected settings from the parent. This distributed model — with inheritance and lock-down — is a significant topic that Lesson 5 covers in full. For now, just know: the GUI is writing XML. You can read and edit that XML directly.

### What Happens When a Request Arrives

Here is the full path from browser to file for a simple static HTML response:

1. Your browser resolves the hostname to an IP address (DNS or the hosts file).
2. Your browser opens a TCP connection to that IP on the specified port.
3. **HTTP.sys** receives the SYN packet and completes the TCP handshake at the kernel level. No user-mode code has run yet.
4. HTTP.sys reads the request from the socket, parses the HTTP headers, and matches the incoming host header + port against its URL reservation table (populated from `applicationHost.config` by WAS at startup).
5. HTTP.sys queues the request to the appropriate application pool's kernel-mode request queue.
6. The **w3wp.exe** worker process for that pool picks the request off the queue. If no worker process is running, WAS launches one first.
7. The worker process runs the request through the **IIS integrated pipeline** — a sequence of modules (authentication, authorization, URL rewrite, static file handler, etc.). Each module gets a chance to inspect or modify the request and response.
8. The **StaticFileModule** (for a plain HTML file) maps the URL path to a physical file path on disk, reads the file, and writes it into the response buffer.
9. The response travels back through the pipeline and then back through HTTP.sys to your browser.

The critical insight: step 1-3 happen entirely in the kernel. Steps 6-9 happen in a user-mode process that can die without affecting the kernel's ability to accept the next connection. This architecture is why IIS is considered a production-grade web server rather than a development toy.

```mermaid
sequenceDiagram
    participant Browser
    participant HTTPsys as HTTP.sys (kernel)
    participant WAS
    participant w3wp as w3wp.exe (worker)

    Browser->>HTTPsys: TCP SYN, then GET / (Host header)
    Note over HTTPsys: TCP handshake completes in kernel mode<br/>no user-mode code has run yet
    HTTPsys->>HTTPsys: Match host+port against URL reservation table
    HTTPsys->>WAS: Is a worker running for this pool?
    WAS->>w3wp: Spawn worker process if none running
    HTTPsys->>w3wp: Queue request to pool's worker
    w3wp->>w3wp: Run integrated pipeline, StaticFileModule reads file
    w3wp->>HTTPsys: Response bytes
    HTTPsys->>Browser: HTTP response
```
*Steps 1-3 (kernel) can never be taken down by an application crash in steps 6-9 (user mode) — that separation is the architecture.*

### Sites, Applications, and Application Pools as Objects

**A Site** is the unit of binding. A site says: "I listen on port 80, on all IP addresses, for the hostname `myapp.local`. Everything under that namespace belongs to me." A single site can have multiple bindings (HTTP on 80, HTTPS on 443, or multiple hostnames). A site always contains at least one application — the root application, mapped to `/`.

**An Application** is the unit of code boundary. An application says: "I own the URL path `/api` under this site, and I run in application pool `ApiPool`." Applications are how you put multiple codebases under one hostname without them sharing a process or a configuration root. The root application (`/`) is created automatically when you create a site. You add more applications when you need more isolation — more on this in Lesson 2.

**An Application Pool** is the unit of process isolation. A pool says: "I am a worker process (or a set of them) running as a specific Windows identity, with specific memory and time limits, recycled on a specific schedule." When you change an application's pool, you change what process runs it, what account it runs as, and what isolation boundary it sits behind. Multiple applications can share one pool (they run in the same process, less isolation) or each get their own pool (more isolation, more resource overhead).

The crucial realization for beginners: when something goes wrong, the answer is almost always found in one of these three objects. The site has the wrong binding. The application points at the wrong physical path. The pool is running as an identity that can't read the files. Understanding the three objects tells you where to look.

---

## The Workflow (Copy This)

This procedure gets IIS installed, a site created, and a static file served to another machine on your network. Perform every step in order. Each step ends with a verification check — do not skip them.

### Step 1 — Enable the IIS Role/Feature

**On Windows 10 or 11 (desktop):**

1. Open **Turn Windows features on or off** (search for it in Start, or run `OptionalFeatures.exe`).
2. Expand **Internet Information Services**.
3. Check the top-level checkbox. Windows will pre-select the minimum set of features.
4. Also expand **Internet Information Services > World Wide Web Services > Application Development Features** and check **ASP.NET 4.x** (you will not use it today, but having it installed avoids surprises in later lessons).
5. Click **OK** and wait for the installation to finish. Windows may ask you to reboot; do so if prompted.

**On Windows Server:**

1. Open **Server Manager**.
2. Click **Manage > Add Roles and Features**.
3. Choose **Role-based or feature-based installation**, then select your server.
4. On the **Server Roles** page, check **Web Server (IIS)**.
5. Accept the additional features it requires (Management Tools, etc.).
6. On the **Role Services** page, accept the defaults. Check **ASP.NET 4.x** under Application Development as above.
7. Click **Install** and wait.

**Verify:** Open a browser on the same machine and navigate to `http://localhost`. You should see the IIS default welcome page — a blue page that says "Internet Information Services." If you see this, IIS is installed, HTTP.sys is listening on port 80, and the Default Web Site is serving the default content. If you see a connection error, check that **World Wide Web Publishing Service** (W3SVC) is running in `services.msc`.

### Step 2 — Open IIS Manager

1. Press **Win + R**, type `inetmgr`, press Enter.  
   Alternatively: Start > search "IIS" > open **Internet Information Services (IIS) Manager**.
2. The left-hand panel is the **Connections tree**. You will see:
   - Your machine name at the top.
   - **Application Pools** — the list of pools.
   - **Sites** — the list of sites. You should already see **Default Web Site** here.
3. Click on **Default Web Site** in the Connections tree. The center panel changes to show the site's feature tiles. The right-hand **Actions** panel shows things you can do to it.
4. Click on **Application Pools** in the Connections tree. You should see at least **DefaultAppPool** listed. This is the pool the Default Web Site runs in.

Spend a minute just clicking around. Click on **DefaultAppPool** in the Application Pools list — the Actions panel on the right shows **Start**, **Stop**, **Recycle**, **Basic Settings**, and **Advanced Settings**. Every knob you will ever turn on a pool is accessible through **Advanced Settings**. You do not need to know what all of them do today; just notice they exist.

**Verify:** You can see the Connections tree, Application Pools, and Sites. The Default Web Site is in a Started state (a small green arrow or "Started" label in the Sites list).

### Step 3 — Create a Folder of Static Files

On your C: drive (or wherever you prefer), create the following structure:

```
C:\inetpub\firstsite\
    index.html
    about.html
```

Open `index.html` in any text editor and paste:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My First IIS Site</title>
</head>
<body>
  <h1>Hello from IIS</h1>
  <p>If you can read this, IIS found the file and served it.</p>
  <p><a href="/about.html">About page</a></p>
</body>
</html>
```

Open `about.html` and paste:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>About</title>
</head>
<body>
  <h1>About This Site</h1>
  <p>This page is served from C:\inetpub\firstsite\about.html.</p>
  <p>The URL /about.html maps here because IIS's StaticFileModule 
     concatenates the site's physical root path with the URL path.</p>
  <p><a href="/">Back home</a></p>
</body>
</html>
```

Save both files.

**Verify:** In File Explorer, you can see both files at `C:\inetpub\firstsite\`. The files are not empty.

### Step 4 — Create a New Application Pool

You will create a dedicated pool for this site. Giving each site its own pool is the correct habit — it provides process isolation.

1. In IIS Manager, click **Application Pools** in the Connections tree.
2. In the Actions panel on the right, click **Add Application Pool**.
3. Fill in:
   - **Name:** `FirstSitePool`
   - **.NET CLR Version:** `No Managed Code` (you are serving static files; no .NET runtime is needed)
   - **Managed Pipeline Mode:** `Integrated`
4. Click **OK**.

You should see `FirstSitePool` appear in the Application Pools list with status **Started**.

**Verify:** `FirstSitePool` is listed and its status is **Started**. If it shows **Stopped**, right-click it and choose **Start**. If it immediately stops again, check the Windows Event Log under **Windows Logs > Application** for errors.

### Step 5 — Create the New Site

1. In IIS Manager, right-click **Sites** in the Connections tree and choose **Add Website**.
2. Fill in the dialog:
   - **Site name:** `FirstSite`
   - **Application pool:** Click **Select...** and choose `FirstSitePool`. Click **OK**.
   - **Physical path:** `C:\inetpub\firstsite`
   - **Binding Type:** `http`
   - **IP Address:** `All Unassigned`
   - **Port:** `8080`
   - **Host name:** leave blank (for now)
3. Click **OK**.

The site will appear in the Connections tree under **Sites**.

**Why port 8080?** Port 80 is already taken by the Default Web Site. Rather than fight over it today, you are putting your site on a different port. In real deployments you use host headers to share port 80 across many sites — Lesson 4 covers this fully.

**Verify:** In the Sites list, `FirstSite` shows status **Started**. Open a browser on the same machine and navigate to `http://localhost:8080`. You should see the "Hello from IIS" page. If you see a directory listing instead of your page, check that the file is named exactly `index.html` (not `Index.html`, not `index.htm`). If you see a 403 Forbidden error, proceed to the Pitfalls section — this is a permissions issue.

### Step 6 — Browse to It from Another Machine

This step confirms that IIS is serving over the network, not just to localhost.

1. Find your machine's IP address. Open PowerShell and run:
   ```powershell
   (Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -notlike '*Loopback*' }).IPAddress
   ```
   Note the address (something like `192.168.1.105`).

2. Open Windows Firewall. Run `wf.msc` or search for **Windows Defender Firewall with Advanced Security**.
3. In the left panel, click **Inbound Rules**.
4. Click **New Rule** in the right panel.
5. Choose **Port**, click **Next**.
6. Choose **TCP**, enter **8080** in Specific local ports, click **Next**.
7. Choose **Allow the connection**, click **Next** through the remaining pages, and name the rule `IIS FirstSite Port 8080`.
8. Click **Finish**.

Now from another machine on the same network (or from a VM on the same host), open a browser and navigate to `http://<your-ip>:8080`. You should see the "Hello from IIS" page.

**Verify:** The other machine loads the page. Both the `index.html` page and the `/about.html` link work.

### Step 7 — Narrate the Request Path Out Loud

Close the browser. Now do this exercise: open `index.html` in a browser again, and narrate what happened, step by step, in your own words. Use the following prompts:

- "The browser turned the hostname into an IP address by..."
- "The TCP connection arrived at the machine and was accepted by..."
- "HTTP.sys matched the request to `FirstSite` because..."
- "WAS ensured the worker process was running by..."
- "The worker process found the file at..."
- "The StaticFileModule returned the file because..."

If you can narrate this fluently, you have internalized the mental model. If any step feels fuzzy, re-read the "What's Actually Happening" section above.

---

## Produce the Artifact

At the end of this lesson you should have:

1. **A running IIS installation** — verified by `http://localhost` returning the IIS welcome page.
2. **An application pool named `FirstSitePool`** — visible in IIS Manager, status Started.
3. **A site named `FirstSite`** — bound to port 8080, physical path `C:\inetpub\firstsite`, running in `FirstSitePool`.
4. **Two static files** — `index.html` and `about.html` — served correctly from a browser on the same machine and from another machine on the network.
5. **A firewall rule** — allowing inbound TCP on port 8080.

This is the minimum deliverable. If all five are in place and working, you have completed the lesson.

Additionally, in IIS Manager, click on `FirstSite` in the Connections tree and then click **Basic Settings** in the Actions panel. Take note of the dialog: it shows the physical path and the application pool. This dialog is the single most useful sanity check when a site is behaving strangely — it confirms what path IIS is reading files from and what pool is running them.

---

## Pitfalls

### Pitfall 1: 403 Forbidden on a static file you can see in File Explorer

**Symptom:** You browse to `http://localhost:8080` and IIS returns a 403.2 (Directory Listing Denied) or 403.14.

**Cause (most common):** The default document is not configured, or the file is not named what IIS expects. IIS will not return a directory listing by default, and it will not guess your file's name.

**Fix:** In IIS Manager, click `FirstSite`, then double-click **Default Document** in the feature tiles. Verify that `index.html` is in the list (it should be by default). If it is there and you still get a 403, check that the file on disk is actually named `index.html` — Windows is case-insensitive but IIS's default document list is case-sensitive on some configurations.

**Secondary cause:** The application pool identity does not have read access to the physical path. The default pool identity is `ApplicationPoolIdentity`, a virtual account whose effective name is `IIS AppPool\FirstSitePool`. This account must have **Read** permission on `C:\inetpub\firstsite`. If you created the folder somewhere unusual (like `C:\Users\YourName\Desktop\...`), Windows will have restricted NTFS permissions there.

**Fix for permissions:** Right-click the folder in File Explorer > Properties > Security > Edit > Add. Type `IIS AppPool\FirstSitePool`, click **Check Names**, click **OK**. Grant **Read & Execute**. Click **OK**.

### Pitfall 2: Port conflict — site won't start because port 8080 is already in use

**Symptom:** When you create the site or try to start it, IIS Manager shows an error about a binding conflict, or the site immediately shows Stopped status.

**Cause:** Another application (another IIS site, a local development server, a proxy, an app you forgot about) is already listening on port 8080.

**Fix:** Find what is using port 8080:
```powershell
netstat -ano | findstr ":8080"
```
The last column is the PID. Open Task Manager, find that PID, and identify the process. Either stop that process or change your site to a different port (8090, 8100, etc.). Right-click your site in IIS Manager and choose **Edit Bindings** to change the port.

### Pitfall 3: The other machine can't reach the site — firewall

**Symptom:** `http://localhost:8080` works fine but `http://192.168.1.105:8080` times out from another machine.

**Cause:** Windows Defender Firewall is blocking inbound connections on that port, even though IIS is listening.

**Fix:** Follow Step 6 of the workflow to create the inbound firewall rule. If you already created it and it still doesn't work, double-check that the rule is **Enabled** (open `wf.msc`, find the rule in Inbound Rules, confirm the checkbox is checked). Also confirm you are using the correct IP address — if your machine has multiple network interfaces (Ethernet and Wi-Fi, or a VPN adapter), make sure you are browsing to the right one.

### Pitfall 4: IIS Manager shows the site as Started but the browser gets "connection refused"

**Symptom:** The site status in IIS Manager is Started, but the browser returns a connection refused error, not an IIS error page.

**Cause:** Something is wrong below the IIS level — HTTP.sys is not listening on that port. This can happen if WAS failed to register the URL with HTTP.sys, which usually happens when the `applicationHost.config` file is malformed.

**Fix:** Open PowerShell as Administrator and run:
```powershell
netsh http show urlacl
```
Look for an entry for port 8080. If there is none, try stopping and starting the **World Wide Web Publishing Service** (`net stop w3svc && net start w3svc`). If the site still won't listen, check the Windows Event Log under **Windows Logs > System** for errors from HTTP.sys or WAS.

### Pitfall 5: You enabled IIS but the Default Web Site is stopped

**Symptom:** You browse to `http://localhost` after installation and get a connection refused, not the IIS welcome page.

**Cause:** Either W3SVC is not running, or the Default Web Site was manually stopped.

**Fix:** Run `net start w3svc` in an Administrator command prompt. Then in IIS Manager, right-click **Default Web Site** and choose **Start**. If starting it fails, the most likely reason is that something else is already on port 80 (Skype historically squatted on port 80, as does some antivirus software). Use `netstat -ano | findstr ":80 "` to identify the process.

### Pitfall 6: Confusion between "site" physical path and "application" physical path

**Symptom:** You set the physical path on the site and files are not found, or vice versa.

**Cause:** When you create a site, you also create the root application (`/`) simultaneously. The physical path you enter in the **Add Website** dialog is actually the root application's physical path, not a property of the site object itself. This is a subtle but important distinction that Lesson 2 will explain — the site is just a binding container; the applications inside it hold the physical paths.

**Fix for now:** If you need to change the physical path, click on your site in the Connections tree, then click **Basic Settings** in the Actions panel. The path shown there is the root application's path. Change it there.

---

## Terms Used

**HTTP.sys**
A kernel-mode driver built into Windows that listens on TCP ports and accepts HTTP connections. It is the actual socket listener underneath IIS. Because it runs in the kernel, it is isolated from user-mode application crashes.

**WAS (Windows Activation Service)**
A Windows service that reads `applicationHost.config` and manages the lifecycle of IIS worker processes (w3wp.exe). WAS starts worker processes on demand and shuts them down when idle.

**W3SVC (World Wide Web Publishing Service)**
A Windows service that coordinates URL routing between HTTP.sys and the appropriate worker process. It is the user-mode counterpart to the kernel-mode URL queue that HTTP.sys maintains.

**w3wp.exe**
The IIS worker process. One instance runs per application pool (by default). This is where your application code and IIS pipeline modules execute.

**applicationHost.config**
The master IIS configuration file, located at `%SystemRoot%\System32\inetsrv\config\applicationHost.config`. Contains all site, application, pool, binding, and module definitions. The IIS Manager GUI reads and writes this file.

**Site**
An IIS object that owns one or more network bindings (IP + port + optional hostname). A site defines the "front door" of a web presence. Contains one or more applications.

**Application**
An IIS object mapped to a URL path prefix within a site (e.g., `/`, `/api`, `/admin`). Defines the root of a code or content boundary and references an application pool. Has a physical path that the URL prefix maps to.

**Application Pool**
An IIS object that represents a worker process (or set of worker processes). Defines the Windows identity the process runs as, the .NET CLR version loaded (if any), recycling policy, and process limits. Multiple applications can share one pool.

**Root Application**
The application mapped to the `/` path within a site. Always exists — created automatically when you create a site. The physical path you set for a site in the Add Website dialog is actually the root application's physical path.

**Binding**
A combination of protocol (http/https), IP address (or "All Unassigned"), port, and optional hostname that a site listens on. The binding is how IIS knows which incoming requests belong to which site.

**Physical Path**
The folder on disk that an application's URL root maps to. When IIS receives a request for `/about.html`, it appends `about.html` to the physical path and looks for a file there.

**StaticFileModule**
An IIS pipeline module that handles requests for static files (HTML, CSS, JS, images, etc.) by reading the file from disk and writing it into the response. Does not execute code.

**Default Document**
A list of filenames that IIS tries to serve when a request arrives for a directory path with no filename (e.g., `/` or `/subfolder/`). `index.html`, `index.htm`, `default.html`, and `default.asp` are common defaults. If none of the default document filenames exist in the folder, IIS returns a 403 (unless directory browsing is enabled).

**inetmgr**
The command to launch IIS Manager (`inetmgr.exe`). The graphical administration console for IIS.

**ApplicationPoolIdentity**
The default Windows identity that an application pool runs as. It is a virtual account, automatically created per pool, with the effective username `IIS AppPool\<PoolName>`. It has low privilege and no network access by default, which is why it must be explicitly granted NTFS read permissions on the physical path.

---

## Going Deeper

### What to Study Next

**Understand the XML underneath the GUI.** Open `C:\Windows\System32\inetsrv\config\applicationHost.config` in a text editor (run the editor as Administrator, or copy the file out first). Find the `<sites>` section. Read the XML for `FirstSite`. You will see your binding, your physical path, and your pool name expressed as plain XML attributes. Every click in IIS Manager is a write to this file. Knowing the raw format makes troubleshooting dramatically faster — and enables configuration-as-code via PowerShell or IIS CLI tools like `appcmd`.

**Understand NTFS permissions and pool identity in detail.** The single most common IIS beginner mistake is a pool identity that cannot read its own files. Read about `ApplicationPoolIdentity` and the `NETWORK SERVICE` identity. Understand when you would choose one over the other, and how to verify the effective permissions with the `icacls` command.

**Try `appcmd`.** IIS ships with a command-line tool at `%SystemRoot%\System32\inetsrv\appcmd.exe`. Run `appcmd list site` to see your sites, `appcmd list apppool` to see your pools. Everything you did in the GUI today has a one-liner equivalent. Getting comfortable with appcmd will save you when you have to configure IIS on a Server Core machine with no GUI.

### Bridge to Lesson 2

You now have one site with one root application serving one folder. But real deployments are rarely so simple: you have a marketing site at `/`, an API at `/api`, and an admin panel at `/admin` — three codebases, three teams, potentially three separate deployments, all under one hostname. In **Lesson 2 (Sites, Applications, Virtual Directories, and the Containment Tree)**, you will learn exactly how IIS models this with nested applications and virtual directories, what an application boundary actually isolates, and why it matters that an application has its own `web.config` root while a virtual directory does not.
