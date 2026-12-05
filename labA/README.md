# Lab 6: Scanning - Lab A: Nmap Scanning Report

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

## 1. Objective

This lab is practice using Nmap to find open ports, identify running services and their versions, compare scan types, and read the results - on both a local test server and an authorised external target (`scanme.nmap.org`).

## 2. Environment Setup

I started a local HTTP server inside Kali Linux to act as a controlled target before moving on to an external one.

```
sudo apt update
mkdir lab && cd lab && mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![Figure 1: Terminal showing the server running on port 8000](evidence/fig01-local-server-setup.png)
*Figure 1: Terminal showing the local HTTP server running on port 8000*

## 3. Scanning the Local Server (Port 8000)

### Step 1: Basic Nmap scan

```
nmap -p 8000 localhost
```

![Figure 2: Port 8000 reported as open](evidence/fig02-nmap-port8000-open.png)
*Figure 2: Port 8000 reported as open*

**Findings:** Nmap confirms port 8000/tcp is open on localhost, labelled with the generic service name "http-alt" (an alternate HTTP port). This matches the Python `http.server` I started earlier, so the local test setup is working.

### Step 2: Service/version detection (-sV)

```
nmap -sV -p 8000 localhost
```

![Figure 3: Detected service/version banner](evidence/fig03-nmap-sV-version-detection.png)
*Figure 3: Detected service/version banner*

**Findings:** With `-sV`, nmap goes further than just "open" - it identifies the exact service and version: "SimpleHTTPServer 0.6 (Python 3.14.8)". That's what `-sV` adds - it fingerprints the actual software running behind the port, which is what lets an attacker (or a defender) map a service to known CVEs.

### Step 3: Verbose scan (-v)

```
nmap -v -p 8000 localhost
```

![Figure 4: Extra verbose progress output](evidence/fig04-nmap-verbose-scan.png)
*Figure 4: Extra verbose progress output*

**Findings:** The verbose (`-v`) scan shows the same open-port result as Step 1, but also shows the scan's internal process - DNS resolution, the SYN Stealth Scan starting, and timing/packet stats (1 packet sent, 2 received, 88 bytes). Useful for troubleshooting a scan, but it doesn't change the actual result.

### Step 4: TCP Connect scan (-sT)

```
nmap -sT -p 8000 localhost
```

![Figure 5: Full TCP connect scan result](evidence/fig05-nmap-sT-connect-scan.png)
*Figure 5: Full TCP connect scan result*

**Findings:** The TCP Connect (`-sT`) scan reaches the same conclusion as the default (`-sS`) scan - port 8000/tcp open, http-alt - but it completes the full TCP handshake instead of a half-open SYN probe. On a local target the speed difference was tiny (0.02s), but on a real network a full-connect scan is slower and easier for the target to log, since it finishes the connection rather than dropping it mid-handshake.

## 4. Scanning an External Target (scanme.nmap.org)

`scanme.nmap.org` is a server run by the Nmap project that openly allows scanning for learning purposes, so I used it as the external/public-facing target.

### Step 5: Top 100 ports scan

```
nmap --top-ports 100 scanme.nmap.org
```

![Figure 6: Top-100-ports scan result](evidence/fig06-nmap-top100-scanme.png)
*Figure 6: Top-100-ports scan result*

**Findings:** The top-100 scan found only two open ports on `scanme.nmap.org`: 22/tcp (ssh) and 80/tcp (http). The rest were either closed (73 ports, reset response) or filtered (something is dropping the probes with no response, so nmap can't confirm open or closed). The scan took 436.8 seconds, mostly because of all the filtered ports needing repeated retransmissions before nmap gives up on them.

### Step 6: Full range scan (ports 1-1000)

```
nmap -p 1-1000 -T4 scanme.nmap.org
```

![Figure 7: 1-1000 port range scan result](evidence/fig07-nmap-1-1000-scanme.png)
*Figure 7: 1-1000 port range scan result*

**Findings:** Scanning the full 1-1000 range returned the same two open ports as the top-100 scan (22/tcp ssh, 80/tcp http), confirming nothing extra was hiding outside nmap's top-100 list. This scan also finished much faster (99.5 seconds vs 436.8 seconds), thanks to the `-T4` timing template, which cuts down retransmission waiting. The closed/filtered counts were just proportionally higher because 1000 ports were checked instead of 100.

### Step 7: OS fingerprinting

```
sudo nmap -O -T4 --max-retries 1 --host-timeout 1m scanme.nmap.org
```

![Figure 8: OS detection attempt/output](evidence/fig08-nmap-O-osdetection-scanme.png)
*Figure 8: OS detection attempt/output, alongside an earlier ping test showing 50% packet loss and a duplicate reply*

**Findings:** OS fingerprinting didn't produce a confident match. Nmap reported "No exact OS matches for host" and only gave a low-confidence guess (Device type: VoIP adapter; Running (JUST GUESSING): AT&T embedded, 85%), flagging that conditions weren't ideal. This lines up with an earlier connectivity test (`ping -c 4 scanme.nmap.org`) that showed 50% packet loss and a duplicate reply - a sign of an unstable network path. Unstable or filtered paths distort the TTL and timing signatures nmap relies on for OS fingerprinting, which is realistic when scanning across the open internet instead of a controlled LAN.

## 5. Summary of Observations

Across the local-server tests, the default/-sT scans confirmed which ports were reachable. `-sV` added detail about the exact service and version running (SimpleHTTPServer 0.6 on Python 3.14.8), while `-v` showed the scan's internal steps without changing the result. Against `scanme.nmap.org`, expanding from the top 100 ports to the full 1-1000 range found no extra open ports, meaning its exposed services (SSH and HTTP) are already in nmap's common-ports list. OS fingerprinting (`-O`) was inconclusive on this target, only giving a low-confidence guess because of network instability or filtering along the path, not a reliable ID. Overall, the lab showed that how reliable a scan is, and how much detail it returns, depends a lot on network conditions and target filtering - not just which nmap flags you use.

## 6. Tools Used

Nmap (network scanner) - Kali Linux - Python3 `http.server` (local test target) - `scanme.nmap.org` (authorized external target)
