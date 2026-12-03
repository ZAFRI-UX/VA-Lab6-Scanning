# Lab 6: Scanning — Lab C: Nessus Scan & Packet Capture Review

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

## 1. Objective

This lab reviews a vulnerability scan result (`Network_Scan.nessus`) in Nessus and analyses two packet captures (`packet1.pcap`, `packet2.pcap`) in Wireshark, to practise reading scanner output and raw network traffic and drawing conclusions from both.

## 2. Part 1: Nessus Scan Review

### 2.1 Setup and import

Nessus Essentials was installed on Kali Linux, and the `nessusd` service was confirmed running before accessing the web interface at `https://localhost:8834`. The provided `Network_Scan.nessus` file was then imported directly (via **My Scans → Import**) rather than run as a new live scan, since the scan had already been performed and the result file supplied for review.

### 2.2 Host overview

The imported scan ("My Basic Network Scan") covers a single host, `192.168.232.139`, which is readily identifiable as the well-known **Metasploitable2** intentionally-vulnerable training VM (Linux kernel 2.6, Ubuntu 8.04 "hardy").

![Figure 1: Nessus host overview — 192.168.232.139 with 13 Critical, 7 High, 26 Medium, 7 Low findings](evidence/fig01-nessus-scan-imported-host-overview.png)
*Figure 1: Host overview after import — 192.168.232.139, 13 Critical / 7 High / 26 Medium / 7 Low / Info findings*

The findings were reviewed in order of severity, focusing on the Critical and High findings, since these represent the most significant and most exploitable weaknesses.

### 2.3 Critical findings

**UnrealIRCd Backdoor Detection** (port 6667/tcp, CVSS v2.0 10.0): the IRC server is a tampered version of UnrealIRCd (the 2010 supply-chain compromise, where the official source download was replaced with a backdoored copy). The plugin output shows Nessus connected to the backdoor and confirmed it executes commands directly as **`uid=0(root) gid=0(root)`** — i.e. this backdoor hands over a root shell with no privilege escalation required. A working Metasploit module (`UnrealIRCD 3.2.8.1 Backdoor Command Execution`) exists for this exact vulnerability.

![Figure 2: UnrealIRCd Backdoor Detection, confirmed root-level command execution](evidence/fig02-unrealircd-backdoor-detection.png)
*Figure 2: UnrealIRCd Backdoor Detection — confirmed root-level command execution*

**NFS Exported Share Information Disclosure** (port 2049/udp, CVSS v2.0 10.0): the host's root filesystem (`/`) itself is exported over NFS and could be mounted by the scanning host with no authentication restriction, exposing the entire filesystem (`/bin`, `/boot`, etc.) to read (and possibly write) access from any host on the network.

![Figure 3: NFS Exported Share Information Disclosure — root filesystem mountable](evidence/fig03-nfs-exported-share-disclosure.png)
*Figure 3: NFS Exported Share Information Disclosure — root filesystem mountable*

**rexecd Service Detection** (port 512/tcp, CVSS v2.0 10.0): the `rexecd` remote-execution service is running with no meaningful authentication, allowing arbitrary command execution on the host over the network.

![Figure 4: rexecd Service Detection](evidence/fig04-rexecd-service-detection.png)
*Figure 4: rexecd Service Detection*

**Unix Operating System Unsupported Version Detection** (CVSS v3.0 10.0): the host is running Ubuntu 8.04, whose support ended in 2013. No security patches have been released for it since, so it is likely to contain numerous unpatched vulnerabilities beyond those individually listed.

![Figure 5: Unix Operating System Unsupported Version Detection](evidence/fig05-unix-os-unsupported-version.png)
*Figure 5: Unix Operating System Unsupported Version Detection*

**VNC Server 'password' Password** (port 5900/tcp, CVSS v2.0 10.0): the VNC server accepts the weak, guessable password "password". Nessus didn't just flag this as a risk — it actually logged in using that password and confirmed it worked ("Exploited by Nessus: true"), meaning anyone could remotely take over the desktop session with zero effort.

![Figure 6: VNC Server 'password' Password — Nessus confirmed the login works](evidence/fig06-vnc-password-password.png)
*Figure 6: VNC Server 'password' Password — Nessus confirmed the login works*

Other Critical/High findings also present (not individually screenshotted, but captured in the scan's raw XML and worth noting for completeness): **Bind Shell Backdoor Detection** (port 1524 — an unauthenticated shell listening directly on the network), **rsh**/**rlogin Service Detection** (ports 514/513 — cleartext, poorly-authenticated remote login), **Samba Badlock Vulnerability**, **NFS Shares World Readable**, **ISC BIND Denial of Service**, **Debian OpenSSH/OpenSSL Package Random Number Generator Weakness** (the 2008 Debian OpenSSL entropy bug, CVE-2008-0166 — SSH/SSL keys on this host are from a predictable, guessable pool), and an **Unsupported Web Server Detection** (Apache Tomcat 5.5, end-of-life since 2012, on port 8180) alongside an **Apache Tomcat AJP Connector Request Injection (Ghostcat)** vulnerability enabling file read/possible remote code execution.

### 2.4 Nessus findings summary

| Finding | Port | Severity | Core issue |
|---|---|---|---|
| UnrealIRCd Backdoor | 6667/tcp | Critical | Supply-chain-compromised IRC server grants a direct root shell |
| NFS Exported Share | 2049/udp | Critical | Root filesystem (`/`) mountable by anyone |
| rexecd Service | 512/tcp | Critical | Unauthenticated remote command execution |
| Unsupported OS (Ubuntu 8.04) | — | Critical | No security patches since 2013 |
| VNC weak password | 5900/tcp | Critical | Confirmed working login with password "password" |
| Bind Shell Backdoor | 1524/tcp | Critical | Unauthenticated shell listening on the network |
| Debian OpenSSL entropy bug | 22, 25/tcp | Critical | SSH/SSL keys generated from a predictable pool |
| rsh / rlogin | 514, 513/tcp | High | Cleartext, weakly-authenticated remote login |
| Samba Badlock | — | High | Samba MITM/auth-bypass vulnerability |
| Unsupported web server (Tomcat 5.5) | 8180/tcp | Critical/High | End-of-life web application server |

**Overall interpretation:** This host is deliberately, comprehensively vulnerable — it combines multiple independent routes to a root-equivalent shell (UnrealIRCd backdoor, Bind Shell backdoor, rexecd) with weak/absent authentication on legacy remote-access services (rsh, rlogin, VNC) and an end-of-life OS base that compounds all of it. In a real environment, any single one of the Critical findings here would justify immediate isolation of the host from the network.

## 3. Part 2: Packet Capture Analysis — packet1.pcap

### 3.1 Overview

Opened in Wireshark, `packet1.pcap` contains 41 packets captured over ~19 seconds between two hosts, `172.24.20.31` and `171.64.20.62`.

![Figure 7: packet1.pcap, ICMP Echo Request/Reply pairs, roughly 1 pair per second](evidence/fig07-packet1-icmp-list.png)
*Figure 7: packet1.pcap — ICMP Echo Request/Reply pairs, roughly 1 pair per second*

### 3.2 Findings

Checking **Statistics → Protocol Hierarchy** confirms the capture is 100% ICMP — no other protocol is mixed in.

![Figure 8: Protocol Hierarchy — 100% ICMP, 41 packets, 3990 bytes](evidence/fig08-packet1-protocol-hierarchy.png)
*Figure 8: Protocol Hierarchy — 100% ICMP, 41 packets, 3990 bytes*

**Interpretation:** This capture is a simple bidirectional connectivity/latency test (ping) between the two hosts, with no other traffic. One irregularity was noted while scrolling through the full packet list: packet #37 is a reply of only 70 bytes, compared to the standard 98 bytes seen on every other packet in the capture. This is worth flagging — a shorter-than-expected reply can indicate a truncated or malformed response, a different ICMP implementation replying on one end, or capture-level packet corruption, though a single anomaly in an otherwise consistent 41-packet exchange is not itself conclusive evidence of an attack.

## 4. Part 3: Packet Capture Analysis — packet2.pcap

### 4.1 Overview

`packet2.pcap` contains the same background ICMP ping traffic as packet1, but also two separate TCP sessions embedded within it. Applying a `tcp` display filter isolates them cleanly from the ICMP noise.

![Figure 9: tcp filter applied, isolating two TCP sessions — port 4444 and port 21 (FTP)](evidence/fig09-packet2-tcp-filter.png)
*Figure 9: `tcp` filter applied, isolating two TCP sessions — port 4444 and port 21 (FTP)*

### 4.2 TCP session 1: port 4444

Port 4444 is well known as the classic default Metasploit payload/listener port, so this connection was investigated first as a possible backdoor/shell session. Following the stream (**Follow → TCP Stream**, `tcp.stream eq 0`) revealed the actual content exchanged:

![Figure 10: TCP stream on port 4444 — a plaintext chat, not a shell](evidence/fig10-packet2-tcpstream0-chat.png)
*Figure 10: TCP stream on port 4444 — "Hello" / "How are you?" / "Are you a robot?"*

**Interpretation:** Despite the suggestive port number, this is not an actual exploitation/shell session — it's a short plaintext back-and-forth chat. The real significance for this lab is that the entire conversation is readable in cleartext by anyone capturing the traffic, exactly as was done here. Running any unencrypted service, chat or otherwise, on a network allows trivial eavesdropping; the choice of port 4444 specifically is a reasonable prompt to double-check *any* traffic on that port rather than assume it is always malicious.

### 4.3 TCP session 2: port 21 (FTP)

Following the second stream (`tcp.stream eq 1`) shows a complete, cleartext FTP session:

![Figure 11: Full cleartext FTP session — anonymous login and file download](evidence/fig11-packet2-tcpstream1-ftp-session.png)
*Figure 11: Full cleartext FTP session — anonymous login and file download*

The session shows: `USER anonymous` / `PASS` (blank, sent in cleartext) → `230 Login OK`; `SYST` → `215 UNIX Type: L8` (trivial OS fingerprinting from the banner); `TYPE I` (binary mode); `SIZE global_thermonuclear_war.gamerules.txt` → 29 bytes; `PASV` → `227 Entering Passive Mode (171,64,20,62,147,65)`; `RETR global_thermonuclear_war.gamerules.txt` → `226 Transfer complete`; `QUIT`.

**Interpretation:** Anonymous FTP access was permitted, the entire session (including the "password") travelled in cleartext, and a file was downloaded without any authentication beyond the anonymous login. The filename itself references the 1983 film *WarGames* ("Shall we play a game? ... Global Thermonuclear War") — a playful touch from whoever built this exercise, but the underlying issue is a realistic one: anonymous, unencrypted FTP access lets anyone on the network retrieve (or plant) files undetected.

### 4.4 Recovering the transferred file's content

Since the transfer used Passive Mode, the file's actual bytes travelled over a separate data connection (port 171.64.20.62:37697, computed from `227 Entering Passive Mode (171,64,20,62,147,65)` → 147×256+65 = 37697). Filtering on `tcp.port == 37697` isolates that data channel:

![Figure 12: FTP data channel isolated with a tcp.port filter](evidence/fig12-packet2-ftp-data-channel-filter.png)
*Figure 12: FTP data channel isolated with a `tcp.port == 37697` filter*

Following that stream reveals the actual 29-byte file content — not game rules at all, but a shortened URL:

![Figure 13: The downloaded file's actual content — a shortened tinyurl.com link](evidence/fig13-packet2-ftp-data-tinyurl-content.png)
*Figure 13: The downloaded file's actual content — a shortened tinyurl.com link*

**Interpretation:** This is a useful demonstration of why cleartext protocol analysis matters — the file's *name* suggested harmless content, but its real content was a URL that could lead anywhere. Rather than opening a shortened link directly in a browser (which would both reveal the request to the destination server and risk visiting an unknown/potentially malicious page), the link was resolved safely from the command line with a HEAD-only request:

```
curl -sI https://tinyurl.com/yr5zprz4
```

![Figure 14: curl -I output showing the real destination in the Location header](evidence/fig14-curl-tinyurl-resolution.png)
*Figure 14: `curl -I` output — the `location:` header reveals the real destination without visiting it*

The `location:` header shows the link resolves to a Google Docs document — a recognised, legitimate domain, so it was then safe to open directly. (It turned out to contain an unrelated pigpen-style cipher puzzle from a university tech club, outside the scope of this lab's vulnerability analysis — included here only to show the full trace of the capture, not as a finding in itself.)

## 5. Overall Summary

The Nessus scan confirms the target host (`192.168.232.139`, Metasploitable2) is comprehensively vulnerable, with multiple independent Critical-severity routes to root-equivalent access (UnrealIRCd backdoor, Bind Shell backdoor, rexecd) compounded by an unsupported OS base and weak authentication on several legacy remote-access services. The two packet captures reinforce the same underlying theme from a different angle: `packet1.pcap` shows a clean baseline connectivity test, while `packet2.pcap` demonstrates concretely how cleartext protocols (an unencrypted chat service, and anonymous FTP) allow a passive observer to read entire conversations, recover transferred files, and trace a chain of activity — exactly the kind of visibility a real attacker (or defender doing incident response) would have against this environment. Together, the scan and the captures point to the same practical lesson: encrypt services wherever possible, disable anonymous/weak-authentication access, and keep systems patched and supported.

## 6. Tools Used

Nessus Essentials — Wireshark — `curl` — Kali Linux
