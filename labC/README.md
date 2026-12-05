# Lab 6: Scanning - Lab C: Nessus Scan & Packet Capture Review

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

## 1. Objective

This lab is about reviewing a vulnerability scan result (`Network_Scan.nessus`) in Nessus and analysing two packet captures (`packet1.pcap`, `packet2.pcap`) in Wireshark - practice reading both scanner output and raw network traffic, and drawing real conclusions from each.

## 2. Part 1: Nessus Scan Review

### 2.1 Setup and import

I installed Nessus Essentials on Kali Linux and confirmed the `nessusd` service was running before opening the web interface at `https://localhost:8834`. I imported the provided `Network_Scan.nessus` file directly (via **My Scans -> Import**) instead of running a new live scan, since the scan was already done and the result file was supplied for review.

### 2.2 Host overview

The imported scan ("My Basic Network Scan") covers one host, `192.168.232.139`, which is easy to recognise as the well-known **Metasploitable2** training VM (Linux kernel 2.6, Ubuntu 8.04 "hardy").

![Figure 1: Nessus host overview - 192.168.232.139 with 13 Critical, 7 High, 26 Medium, 7 Low findings](evidence/fig01-nessus-scan-imported-host-overview.png)
*Figure 1: Host overview after import - 192.168.232.139, 13 Critical / 7 High / 26 Medium / 7 Low / Info findings*

I reviewed the findings in order of severity, focusing on Critical and High, since those represent the most serious and most exploitable issues.

### 2.3 Critical findings

**UnrealIRCd Backdoor Detection** (port 6667/tcp, CVSS v2.0 10.0): the IRC server is a tampered version of UnrealIRCd (the 2010 supply-chain compromise, where the official source download was swapped for a backdoored copy). Nessus connected to the backdoor and confirmed it runs commands directly as **`uid=0(root) gid=0(root)`** - so this backdoor hands over a root shell with zero privilege escalation needed. A working Metasploit module (`UnrealIRCD 3.2.8.1 Backdoor Command Execution`) exists for this exact bug.

![Figure 2: UnrealIRCd Backdoor Detection, confirmed root-level command execution](evidence/fig02-unrealircd-backdoor-detection.png)
*Figure 2: UnrealIRCd Backdoor Detection - confirmed root-level command execution*

**NFS Exported Share Information Disclosure** (port 2049/udp, CVSS v2.0 10.0): the host's root filesystem (`/`) itself is exported over NFS and can be mounted by the scanning host with no authentication at all - exposing the whole filesystem (`/bin`, `/boot`, etc.) to read (and possibly write) access from any host on the network.

![Figure 3: NFS Exported Share Information Disclosure - root filesystem mountable](evidence/fig03-nfs-exported-share-disclosure.png)
*Figure 3: NFS Exported Share Information Disclosure - root filesystem mountable*

**rexecd Service Detection** (port 512/tcp, CVSS v2.0 10.0): the `rexecd` remote-execution service runs with basically no authentication, letting anyone run arbitrary commands on the host over the network.

![Figure 4: rexecd Service Detection](evidence/fig04-rexecd-service-detection.png)
*Figure 4: rexecd Service Detection*

**Unix Operating System Unsupported Version Detection** (CVSS v3.0 10.0): the host runs Ubuntu 8.04, which stopped getting support in 2013. No security patches have come out for it since, so it almost certainly has many more unpatched issues beyond what's individually listed here.

![Figure 5: Unix Operating System Unsupported Version Detection](evidence/fig05-unix-os-unsupported-version.png)
*Figure 5: Unix Operating System Unsupported Version Detection*

**VNC Server 'password' Password** (port 5900/tcp, CVSS v2.0 10.0): the VNC server accepts the weak, guessable password "password". Nessus didn't just flag it as risky - it actually logged in with that password and confirmed it worked ("Exploited by Nessus: true"), meaning anyone could remotely take over the desktop with zero effort.

![Figure 6: VNC Server 'password' Password - Nessus confirmed the login works](evidence/fig06-vnc-password-password.png)
*Figure 6: VNC Server 'password' Password - Nessus confirmed the login works*

A few other Critical/High findings also showed up (not individually screenshotted, but captured in the scan's raw XML and worth noting): **Bind Shell Backdoor Detection** (port 1524 - an unauthenticated shell sitting right on the network), **rsh**/**rlogin Service Detection** (ports 514/513 - cleartext, barely-authenticated remote login), **Samba Badlock Vulnerability**, **NFS Shares World Readable**, **ISC BIND Denial of Service**, **Debian OpenSSH/OpenSSL Package Random Number Generator Weakness** (the 2008 Debian OpenSSL entropy bug, CVE-2008-0166 - SSH/SSL keys on this host come from a predictable, guessable pool), and an **Unsupported Web Server Detection** (Apache Tomcat 5.5, end-of-life since 2012, on port 8180) plus an **Apache Tomcat AJP Connector Request Injection (Ghostcat)** vulnerability that can allow file read or remote code execution.

### 2.4 Nessus findings summary

| Finding | Port | Severity | Core issue |
|---|---|---|---|
| UnrealIRCd Backdoor | 6667/tcp | Critical | Supply-chain-compromised IRC server grants a direct root shell |
| NFS Exported Share | 2049/udp | Critical | Root filesystem (`/`) mountable by anyone |
| rexecd Service | 512/tcp | Critical | Unauthenticated remote command execution |
| Unsupported OS (Ubuntu 8.04) | - | Critical | No security patches since 2013 |
| VNC weak password | 5900/tcp | Critical | Confirmed working login with password "password" |
| Bind Shell Backdoor | 1524/tcp | Critical | Unauthenticated shell listening on the network |
| Debian OpenSSL entropy bug | 22, 25/tcp | Critical | SSH/SSL keys generated from a predictable pool |
| rsh / rlogin | 514, 513/tcp | High | Cleartext, weakly-authenticated remote login |
| Samba Badlock | - | High | Samba MITM/auth-bypass vulnerability |
| Unsupported web server (Tomcat 5.5) | 8180/tcp | Critical/High | End-of-life web application server |

**Overall interpretation:** this host is deliberately, thoroughly vulnerable - it combines several independent routes to a root-equivalent shell (UnrealIRCd backdoor, Bind Shell backdoor, rexecd) with weak or missing authentication on legacy remote-access services (rsh, rlogin, VNC), on top of an end-of-life OS that makes everything worse. In a real environment, any single one of these Critical findings would justify pulling the host off the network immediately.

## 3. Part 2: Packet Capture Analysis - packet1.pcap

### 3.1 Overview

Opened in Wireshark, `packet1.pcap` has 41 packets captured over about 19 seconds between two hosts, `172.24.20.31` and `171.64.20.62`.

![Figure 7: packet1.pcap, ICMP Echo Request/Reply pairs, roughly 1 pair per second](evidence/fig07-packet1-icmp-list.png)
*Figure 7: packet1.pcap - ICMP Echo Request/Reply pairs, roughly 1 pair per second*

### 3.2 Findings

Checking **Statistics -> Protocol Hierarchy** confirms the capture is 100% ICMP - no other protocol mixed in.

![Figure 8: Protocol Hierarchy - 100% ICMP, 41 packets, 3990 bytes](evidence/fig08-packet1-protocol-hierarchy.png)
*Figure 8: Protocol Hierarchy - 100% ICMP, 41 packets, 3990 bytes*

**Interpretation:** this is just a simple connectivity/latency test (ping) between the two hosts, nothing else. One thing stood out while scrolling through the packet list: packet #37 is a reply of only 70 bytes, compared to the standard 98 bytes on every other packet. Worth flagging - a shorter-than-expected reply can mean a truncated or malformed response, a different ICMP implementation on one end, or capture-level corruption, though one anomaly in an otherwise consistent 41-packet exchange isn't proof of an attack by itself.

## 4. Part 3: Packet Capture Analysis - packet2.pcap

### 4.1 Overview

`packet2.pcap` has the same background ICMP ping traffic as packet1, but also contains two separate TCP sessions. Applying a `tcp` display filter isolates them cleanly from the ICMP noise.

![Figure 9: tcp filter applied, isolating two TCP sessions - port 4444 and port 21 (FTP)](evidence/fig09-packet2-tcp-filter.png)
*Figure 9: `tcp` filter applied, isolating two TCP sessions - port 4444 and port 21 (FTP)*

### 4.2 TCP session 1: port 4444

Port 4444 is the classic default Metasploit payload/listener port, so I checked this connection first as a possible backdoor/shell session. Following the stream (**Follow -> TCP Stream**, `tcp.stream eq 0`) showed what was actually exchanged:

![Figure 10: TCP stream on port 4444 - a plaintext chat, not a shell](evidence/fig10-packet2-tcpstream0-chat.png)
*Figure 10: TCP stream on port 4444 - "Hello" / "How are you?" / "Are you a robot?"*

**Interpretation:** despite the suggestive port number, this isn't an actual exploit/shell session - it's a short plaintext chat. What matters for this lab is that the whole conversation is readable in cleartext by anyone capturing the traffic, exactly like here. Running any unencrypted service, chat or otherwise, means trivial eavesdropping. Port 4444 specifically is a good reminder to double-check *any* traffic on that port instead of assuming it's always malicious.

### 4.3 TCP session 2: port 21 (FTP)

Following the second stream (`tcp.stream eq 1`) shows a complete, cleartext FTP session:

![Figure 11: Full cleartext FTP session - anonymous login and file download](evidence/fig11-packet2-tcpstream1-ftp-session.png)
*Figure 11: Full cleartext FTP session - anonymous login and file download*

The session shows: `USER anonymous` / `PASS` (blank, sent in cleartext) -> `230 Login OK`; `SYST` -> `215 UNIX Type: L8` (easy OS fingerprinting straight from the banner); `TYPE I` (binary mode); `SIZE global_thermonuclear_war.gamerules.txt` -> 29 bytes; `PASV` -> `227 Entering Passive Mode (171,64,20,62,147,65)`; `RETR global_thermonuclear_war.gamerules.txt` -> `226 Transfer complete`; `QUIT`.

**Interpretation:** anonymous FTP access was allowed, the whole session (including the "password") travelled in cleartext, and a file was downloaded without any real authentication. The filename itself references the 1983 film *WarGames* ("Shall we play a game? ... Global Thermonuclear War") - a fun touch from whoever built this exercise, but the real issue is realistic: anonymous, unencrypted FTP access lets anyone on the network pull (or plant) files undetected.

### 4.4 Recovering the transferred file's content

Since the transfer used Passive Mode, the actual file bytes travelled over a separate data connection (port 171.64.20.62:37697, worked out from `227 Entering Passive Mode (171,64,20,62,147,65)` -> 147x256+65 = 37697). Filtering on `tcp.port == 37697` isolates that data channel:

![Figure 12: FTP data channel isolated with a tcp.port filter](evidence/fig12-packet2-ftp-data-channel-filter.png)
*Figure 12: FTP data channel isolated with a `tcp.port == 37697` filter*

Following that stream reveals the actual 29-byte file content - not game rules at all, but a shortened URL:

![Figure 13: The downloaded file's actual content - a shortened tinyurl.com link](evidence/fig13-packet2-ftp-data-tinyurl-content.png)
*Figure 13: The downloaded file's actual content - a shortened tinyurl.com link*

**Interpretation:** a good example of why cleartext protocol analysis matters - the file's *name* suggested something harmless, but its actual content was a URL that could lead anywhere. Instead of opening a shortened link directly in a browser (which reveals the request to the destination server, and risks visiting something malicious), I resolved it safely from the command line with a HEAD-only request:

```
curl -sI https://tinyurl.com/yr5zprz4
```

![Figure 14: curl -I output showing the real destination in the Location header](evidence/fig14-curl-tinyurl-resolution.png)
*Figure 14: `curl -I` output - the `location:` header reveals the real destination without visiting it*

The `location:` header shows it resolves to a Google Docs document - a recognised, legitimate domain - so it was safe to open directly after that. (It turned out to contain an unrelated pigpen-style cipher puzzle from a university tech club, outside the scope of this lab's vulnerability analysis - mentioned here only to show the full trace of the capture, not as a finding in itself.)

## 5. Overall Summary

The Nessus scan confirms the target host (`192.168.232.139`, Metasploitable2) is thoroughly vulnerable, with several independent Critical-severity routes to root-equivalent access (UnrealIRCd backdoor, Bind Shell backdoor, rexecd), made worse by an unsupported OS and weak authentication on several legacy remote-access services. The two packet captures back up the same point from a different angle: `packet1.pcap` is a clean baseline connectivity test, while `packet2.pcap` shows concretely how cleartext protocols (an unencrypted chat service, and anonymous FTP) let a passive observer read whole conversations, recover transferred files, and trace a chain of activity - exactly the visibility a real attacker (or a defender doing incident response) would have here. Together, the scan and the captures point to the same lesson: encrypt services wherever you can, disable anonymous/weak-auth access, and keep systems patched and supported.

## 6. Tools Used

Nessus Essentials - Wireshark - `curl` - Kali Linux
